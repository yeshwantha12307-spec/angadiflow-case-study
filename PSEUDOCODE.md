# AngadiFlow — Core System Pseudocode

> Plain-language algorithmic blueprints derived directly from the production modules in `AngadiFlow`.

---

## 1. 3-Tier RBAC Guard & View-Only Team Boundary

**Source Anchors:** `lib/auth/requireAuthorizedShop.ts`, `middleware.ts`, `lib/hooks/useCurrentShop.ts`

```text
FUNCTION authorizeRequest(request, options):
    // 1. Authenticate caller from Bearer token or @supabase/ssr cookies ONLY
    token <- extractBearerToken(request.headers)
    IF token == SERVICE_ROLE_KEY:
        authUser <- fetchMasterFounderProfile()
    ELSE IF token exists:
        authUser <- verifySupabaseJwt(token)
    ELSE:
        authUser <- verifySupabaseSessionCookie(request.cookies)

    IF authUser is missing:
        RETURN 401 Unauthorized

    // 2. Resolve authoritative role & permissions from database profile
    dbProfile <- fetchProfileByIdOrEmail(authUser.id, authUser.email)
    isFounder <- (dbProfile.role IN ["FOUNDER", "SUPER_ADMIN"]) OR (authUser.role IN ["FOUNDER", "SUPER_ADMIN"])
    isTeamMember <- NOT isFounder AND dbProfile.role == "TEAM_MEMBER"

    IF NOT isFounder AND dbProfile.is_active == false:
        RETURN 403 Forbidden ("Account deactivated by Founder")

    // 3. Enforce strict Founder-only & View-Only Team Member boundaries
    IF options.requireFounderOnly AND NOT isFounder:
        RETURN 403 Forbidden

    IF options.requiresPlatformAdmin AND NOT (isFounder OR isTeamMember):
        RETURN 403 Forbidden

    IF isTeamMember AND request.method NOT IN ["GET", "HEAD", "OPTIONS"] AND options.requiresPlatformAdmin:
        RETURN 403 Forbidden ("Team Members have View-Only platform access")

    IF options.requiredPermission is set:
        IF NOT hasPermission(role, dbProfile.permissions, options.requiredPermission):
            RETURN 403 Forbidden

    // 4. Verify tenant shop ownership & subscription feature entitlement
    IF options.restaurantId is set AND NOT isFounder:
        membership <- queryRestaurantMembers(options.restaurantId, authUser.id)
        IF membership is missing:
            INSERT INTO audit_logs ("UNAUTHORIZED_SHOP_ACCESS_ATTEMPT")
            RETURN 403 Forbidden

        IF options.requiredFeature is set:
            sub <- fetchSubscription(options.restaurantId)
            activePlan <- resolveActivePlanKey(sub)
            IF NOT hasFeatureAccess(activePlan, options.requiredFeature):
                RETURN 403 Forbidden (code = "FEATURE_LOCKED")

    RETURN AuthorizedContext(user, role, permissions, restaurantId)
```

---

## 2. Server-Authoritative Order Pricing & Idempotency Pipeline

**Source Anchors:** `app/api/orders/route.ts`, `components/customer/CartDrawer.tsx`

```text
FUNCTION createOrderEndpoint(request):
    body <- parseJSON(request)
    VALIDATE body.restaurant_id exists AND body.items is non-empty
    orderType <- validateOneOf(body.order_type, ["TABLE", "DELIVERY", "BULK"], default="TABLE")

    restaurant <- fetchRestaurant(body.restaurant_id)
    IF restaurant is null OR restaurant.status != "ACTIVE" OR restaurant.is_active == false:
        RETURN 404 "Restaurant outlet is not active"

    // 1. Validate channel & table/QR token cryptographic binding
    IF orderType == "TABLE":
        ASSERT restaurant.is_table_order_enabled AND activeTableBelongsTo(body.table_id, restaurant.id)
        IF body.table_token is provided:
            qr <- fetchQRCode(body.table_token)
            ASSERT qr.is_active AND qr.table_id == body.table_id AND qr.restaurant_id == restaurant.id
    ELSE IF orderType == "DELIVERY":
        ASSERT restaurant.is_delivery_enabled AND length(body.delivery_address) >= 5
    ELSE IF orderType == "BULK":
        ASSERT restaurant.is_bulk_order_enabled

    // 2. Recompute every line item from authoritative database catalog (ignore client prices)
    menuMap <- indexById(fetchMenuItems(restaurant.id))
    subtotal <- 0
    FOR each item IN body.items:
        dbItem <- menuMap.get(item.menu_item_id)
        IF dbItem is missing OR dbItem.is_available == false:
            RETURN 400 "Menu item invalid or out of stock"
        ASSERT isIntegerBetween(item.quantity, 1, 1000)

        lineSubtotal <- roundTo2Decimals(dbItem.price * item.quantity)
        subtotal += lineSubtotal
        appendValidatedItem(dbItem, item.quantity, lineSubtotal)

    // 3. Apply authoritative shop tax & channel surcharges
    taxAmount <- roundTo2Decimals(subtotal * (max(0, restaurant.tax_rate) / 100))
    deliveryCharge <- (orderType == "DELIVERY") ? max(0, restaurant.delivery_charge) : 0
    parcelCharge <- (orderType IN ["DELIVERY", "BULK"]) ? max(0, restaurant.parcel_charge) : 0
    finalTotal <- roundTo2Decimals(subtotal + taxAmount + deliveryCharge + parcelCharge)

    // 4. Deduplicate concurrent taps using in-flight promise map + DB idempotency tag
    inFlightKey <- restaurant.id + ":" + body.idempotency_key
    IF inFlightOrderCreations.has(inFlightKey):
        RETURN AWAIT inFlightOrderCreations.get(inFlightKey)

    existingOrder <- findOrderWithNoteTag(restaurant.id, "[IDEMPOTENCY:" + body.idempotency_key + "]")
    IF existingOrder exists:
        RETURN 200 { order: existingOrder, idempotent: true }

    order <- insertPendingOrder(subtotal, taxAmount, deliveryCharge, parcelCharge, finalTotal)
    IF body.payment_method == "CASH" AND orderType == "TABLE":
        createServiceRequest(restaurant.id, body.table_id, "CASH_COLLECTION", order.id, finalTotal)

    RETURN 200 { order }
```

---

## 3. Dual Payment Gateway Isolation & Cashfree HMAC Confirmation

**Source Anchors:** `lib/cashfree/index.ts`, `app/api/payments/cashfree/webhook/route.ts`, `app/api/webhooks/razorpay/route.ts`

```text
FUNCTION handleCashfreeWebhook(request):
    rawBody <- readRawText(request)
    timestamp <- header("x-webhook-timestamp")
    signature <- header("x-webhook-signature")

    // 1. Constant-time HMAC-SHA256 verification
    expectedSig <- base64(HMAC_SHA256(CASHFREE_SECRET_KEY, timestamp + rawBody))
    IF NOT timingSafeEqual(signature, expectedSig):
        RETURN 401 "Invalid webhook signature"

    payload <- parseJSON(rawBody)
    IF isSuccessEvent(payload):
        order <- fetchOrder(payload.order_id)
        IF order.payment_status == "PAID":
            RETURN 200 { idempotent: true }

        // 2. Verify paid amount within 5 paise rounding tolerance
        IF abs(payload.payment_amount - order.total_amount) > 0.05:
            RETURN 400 "Amount mismatch"

        // 3. Preserve active Kitchen Display progression (never regress kitchen ticket)
        activeKitchenStates <- ["CONFIRMED", "TAKEN", "PREPARING", "READY", "COMPLETED"]
        targetStatus <- (order.status IN activeKitchenStates) ? order.status : "CONFIRMED"

        updateOrder(order.id, { status: targetStatus, payment_status: "PAID" })
        insertPaymentIfNotExists(order.id, payment_type="FOOD_ORDER")
        updateDailyRevenueMetrics(order.restaurant_id, order.total_amount)

FUNCTION handleRazorpayWebhook(request):
    VERIFY signature with RAZORPAY_WEBHOOK_SECRET
    notes <- extractNotes(payload)
    // Strict architectural boundary: Razorpay handles SaaS plans ONLY
    IF notes.payment_type == "FOOD_ORDER" OR notes.order_id exists:
        RETURN 200 "Food order ignored (exclusively processed via Cashfree)"
    PROCESS subscription.activated / subscription.charged / subscription.cancelled / subscription.halted
```

---

## 4. Three.js 6-Stage Interactive Bistro Scene & Physics Loop

**Source Anchors:** `components/public/Hero3DScene.tsx`

```text
FUNCTION initHero3DScene(container):
    IF prefersReducedMotion() OR webGLUnsupported():
        RENDER static 2D fallback ecosystem card
        RETURN

    // 1. Initialize ACES Filmic WebGL Renderer capped at 2x DPR
    renderer <- WebGLRenderer(antialias=true, alpha=true)
    renderer.setPixelRatio(min(window.devicePixelRatio, 2))
    renderer.toneMapping <- ACESFilmicToneMapping

    // 2. Build 3D Bistro Assembly inside masterGroup
    CREATE BistroTable (terrazzo cylinder + metallic pedestal)
    CREATE PhoneMesh with 512x1024 dynamic CanvasTexture
    CREATE AcrylicQRStandee (Table 04 QR card texture)
    CREATE KitchenTicketMesh (#ORD-204 prep stopwatch texture)
    CREATE RevenueChipMesh (today's revenue trend texture)
    CREATE BrassWaiterBell (metallic sphere dome + base)

    // 3. Auto-advance storytelling stages every 5.5s unless user drags/hovers
    ON stageIntervalTick:
        IF NOT isUserInteracting:
            activeStage <- (activeStage + 1) MOD 6

    // 4. 60fps animation frame loop
    ON animationFrame(elapsedTime):
        IF lastRenderedStage != activeStage:
            redrawPhoneCanvasTexture(activeStage) // Redraw only on stage transitions
            phoneTexture.needsUpdate <- true
            lastRenderedStage <- activeStage

        // Smooth camera/mouse parallax + gentle drag spring decay
        mouseX += (targetX - mouseX) * 0.05
        mouseY += (targetY - mouseY) * 0.05
        masterGroup.rotation <- combineParallaxAndDrag(mouseX, mouseY, dragRotation)
        IF NOT isDragging:
            dragRotation *= 0.95

        // Harmonic floating offsets across tabletop objects
        phoneGroup.position.y <- 0.15 + sin(elapsedTime * 1.4) * 0.035
        ticketGroup.position.y <- 0.55 + cos(elapsedTime * 1.6 + 1) * 0.03
        standeeGroup.position.y <- -0.4 + sin(elapsedTime * 1.5 + 3) * 0.02
        bellGroup.position.y <- -0.65 + sin(elapsedTime * 1.7 + 0.5) * 0.015

        renderer.render(scene, camera)
```

---

## 5. Real-Time Kitchen Display (KDS), Audio Chime & Optimistic Kanban

**Source Anchors:** `app/admin/orders/page.tsx`

```text
FUNCTION subscribeToKitchenStream(shopId):
    // 1. Hydrate immediately from client cache, then sync fresh orders
    orders <- getCachedLiveOrders(shopId) OR []
    fetchLiveOrders(background = hasCache)

    // 2. Subscribe to Supabase Realtime + 14s fallback timer
    channel <- supabase.channel("kds_orders_" + shopId)
        .on("postgres_changes", table="orders", filter="restaurant_id=eq." + shopId, (payload) => {
            IF payload.eventType == "INSERT" AND payload.new.status IN ["CONFIRMED", "TAKEN", "PREPARING", "READY"]:
                IF soundEnabled:
                    playSynthesizedWebAudioChime(587.33Hz -> 880Hz) // D5 -> A5 sine wave
                fetchLiveOrders(background = true)
            ELSE IF payload.eventType == "UPDATE":
                IF payload.new.status IN ["COMPLETED", "CANCELLED"]:
                    removeOrderLocally(payload.new.id)
                ELSE:
                    fetchLiveOrders(background = true)
            ELSE IF payload.eventType == "DELETE":
                removeOrderLocally(payload.old.id)
        })

    startFallbackInterval(14_000ms, () => fetchLiveOrders(background = true))

FUNCTION advanceKitchenTicket(orderId, nextStatus):
    // Optimistic card move across CONFIRMED -> TAKEN -> PREPARING -> READY -> COMPLETED
    updateOrderInState(orderId, nextStatus)
    IF nextStatus == "COMPLETED":
        removeOrderFromActiveBoard(orderId)
    AWAIT patchOrderStatusOnServer(orderId, nextStatus, shopId)
```

---

## 6. Strict SaaS Plan Resolution & Feature Entitlement Gate

**Source Anchors:** `lib/subscriptions/config.ts`, `app/api/subscriptions/verify/route.ts`

```text
CONST CANONICAL_PLANS = {
    STARTER:          { price: ₹49,  maxTables: 3,  platformFee: ₹49, diningHistory: false, multiKDS: false },
    GROWTH:           { price: ₹499, maxTables: 15, platformFee: ₹0,  diningHistory: true,  multiKDS: false },
    GROWTH_PRO:       { price: ₹599, maxTables: 20, platformFee: ₹0,  diningHistory: true,  multiKDS: false },
    SCALE_ENTERPRISE: { price: ₹699, maxTables: 30, platformFee: ₹0,  diningHistory: true,  multiKDS: true  }
}

FUNCTION resolveActivePlanKey(subscriptionRow):
    IF subscriptionRow is null:
        RETURN null
    rawKey <- uppercaseTrim(subscriptionRow.plan_key)
    IF rawKey NOT IN ["STARTER", "GROWTH", "GROWTH_PRO", "SCALE_ENTERPRISE"]:
        RETURN null // Legacy keys never qualify as active
    IF uppercase(subscriptionRow.status) != "ACTIVE":
        RETURN null
    IF subscriptionRow.current_period_end <= now():
        RETURN null
    RETURN rawKey

FUNCTION verifyAndActivateRazorpayPlan(restaurantId, planKey, rzpResponse):
    canonicalPlan <- CANONICAL_PLANS[normalizePlanKey(planKey)]
    ASSERT verifyHMACSignature(rzpResponse.orderOrSubId, rzpResponse.paymentId, rzpResponse.signature)
    IF liveCredentialsConfigured:
        rzpPayment <- fetchRazorpayPayment(rzpResponse.paymentId)
        ASSERT rzpPayment.status == "captured"

    deduplicateInFlight(restaurantId + ":" + rzpResponse.paymentId)
    recordIdempotentSubscriptionPayment(restaurantId, canonicalPlan.price)
    upsertSubscription(restaurantId, canonicalPlan.key, status="ACTIVE", maxTables=canonicalPlan.maxTables, period=30days)
```

---

## 7. Timezone-Aware Revenue Engine & Checkout Scroll-Lock Recovery

**Source Anchors:** `lib/analytics/revenue.ts`, `lib/razorpay/checkout-lifecycle.ts`

```text
FUNCTION calculateComprehensiveAnalytics(orders, restaurantId, mode, timeZone="Asia/Kolkata"):
    tenantOrders <- filter(orders, o => o.restaurant_id == restaurantId)
    dateRange, trendBuckets <- buildBucketsForMode(mode, timeZone) // 24h for DAILY, 7d WEEKLY, 28-31d MONTHLY, 12m YEARLY

    FOR each bucket IN trendBuckets:
        bucketOrders <- filter(tenantOrders, o => getLocalDateOrHour(o.created_at, timeZone) matches bucket)
        paidOrders <- filter(bucketOrders, o => o.payment_status == "PAID" AND o.status != "CANCELLED" AND o.total_amount > 0)
        bucket.grossRevenue <- sum(paidOrders, o => o.total_amount)
        bucket.cashRevenue <- sum(paidOrders where payment_method startsWith "CASH")
        bucket.onlineRevenue <- bucket.grossRevenue - bucket.cashRevenue
        bucket.platformFee <- roundTo2Decimals(bucket.grossRevenue * 0.025)

    RETURN { summary, paymentBreakdown, orderStatusBreakdown, timeTrend, topSellingItems, tablePerformance }

FUNCTION forceUnlockDocumentScroll(removeDomElements=true):
    // Invoked on payment checkout handler, ondismiss, payment.failed, and React unmount
    FOR target IN [document.body, document.documentElement]:
        clearInlineStyles(target, ["overflow", "position", "top", "touch-action", "pointer-events", "padding-right"])
        removeAttribute(target, "data-scroll-locked")
        removeClasses(target, ["overflow-hidden", "pointer-events-none"])

    IF removeDomElements:
        removeAllMatchingDOM(".razorpay-container, .razorpay-backdrop, iframe[name^='razorpay']")
    dispatchWindowEvents(["resize", "scroll"])
```
