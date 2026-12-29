আপনার সব ফিক্স ও আপডেট অনুযায়ী সম্পূর্ণ আপডেটেড README.md নিচে দেওয়া হলো। এটি কপি করে আপনার রিপোজিটরির README.md-তে পেস্ট করুন। এতে সব ফিক্স, পরিবর্তন ও বর্তমান অবস্থা প্রতিফলিত হয়েছে।

---

```markdown
# 🛵 Hyperlocal Delivery & Marketplace System (v3)

এটি একটি সম্পূর্ণ **ফ্রি (Free) ওয়েব-বেজড মাল্টি-ভেন্ডর, মাল্টি-টেন্যান্ট হাইপারলোকাল ডেলিভারি ও মার্কেটপ্লেস প্ল্যাটফর্ম**। কোনো পেইড সার্ভার, পেইড গেটওয়ে বা ডেডিকেটেড ব্যাকএন্ড ছাড়াই এটি **GitHub Pages** এবং **Firebase Free Plan**-এ চলার জন্য ডিজাইন করা হয়েছে। মোবাইল ও ডেস্কটপ—দুই জায়গাতেই রেসপন্সিভ। মূল অ্যাপ একটি Single Page Application (`delivery-v2.html`), সাথে আলাদা ওয়্যারহাউজ প্যানেল (`warehouse.html`)।

---

## 🛠️ টেক স্ট্যাক (Tech Stack)

| উপাদান | প্রযুক্তি |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript (ES Modules) |
| Hosting | GitHub Pages |
| Database & Auth | Firebase Firestore (Free Plan) + Firebase Auth |
| Firebase SDK | Modular v10.7.1 (`delivery-v2.html`), Compat v10.7.1 (`warehouse.html`) — মিশ্রিত করা যাবে না |
| Image Hosting | ImgBB API (Free) |
| Map | Leaflet.js 1.9.4 + OpenStreetMap + ArcGIS World Imagery (Satellite) |
| Route Planning | OSRM (`router.project-osrm.org`) |
| Reverse Geocode | Nominatim (`nominatim.openstreetmap.org`) |
| Image Cropper | Cropper.js 1.6.1 |
| Barcode Generator | JsBarcode 3.11.5 (CODE128) |
| Barcode/QR Scanner | html5-qrcode 2.3.8 |
| QR Generator | qrcodejs 1.0.0 |
| Fuzzy Search | Fuse.js 7.0.0 |
| AI Image Search | @xenova/transformers 2.17.2 (CLIP Vision, 512-dim) |
| Perceptual Hash | নিজস্ব aHash (8×8 গ্রেস্কেল, 64-bit) |
| Multi-language | Custom `delivery-i18n.js` (১২ ভাষা, ৬টি কী — অসম্পূর্ণ) |

---

## 📂 ফাইল স্ট্রাকচার

| ফাইল | লাইন (আনুমানিক) | কাজ | Firebase SDK |
|---|---|---|---|
| `delivery-v2.html` | ~৯৯০০ | ⭐ মূল অ্যাপ — সব UI + সব লজিক (৬ রোলের ড্যাশবোর্ড, সব মডাল) | Modular v10.7.1 |
| `warehouse.html` | ~৭০০ | 🏢 ওয়্যারহাউজ প্যানেল (স্টক, GST, ডেসপ্যাচ, বাল্ক প্রোডাক্ট) | Compat v10.7.1 |
| `delivery-firebase-config.js` | ~২০ | শুধু Firebase কনফিগ এক্সপোর্ট (modular) — `delivery-v2.html` এ import হয় না | Modular |
| `delivery-i18n.js` | ~২৫ | ১২ ভাষার ৬টি কী | — |
| `README.md` | — | এই ফাইল | — |

> ⚠️ `delivery-v2.html` ও `warehouse.html` দুটি ভিন্ন Firebase SDK স্টাইল ব্যবহার করে (modular vs compat)। একই Firestore ডেটাবেস শেয়ার করে, কিন্তু API ভিন্ন — মিশ্রিত করা যাবে না।

---

## 🔐 অথেনটিকেশন, রোল ও নিরাপত্তা

### রোল হায়ারার্কি

| ভূমিকা | অ্যাক্সেস | ডেটা স্কোপ | লগইন |
|---|---|---|---|
| **Admin** | সব কিছু | সব | Email + Password |
| **Manager** | নিজের পিনকোড এলাকা | `managerPins`-এর মধ্যে | Phone-as-Email |
| **Shopkeeper** | নিজের দোকান, প্রোডাক্ট, অর্ডার, খাতা, POS, বারকোড | নিজের `shopId` | Phone-as-Email |
| **Wholesaler** | নিজের পাইকারি প্রোডাক্ট (B2B) | নিজের `shopId` | Phone-as-Email |
| **Delivery Boy** | বিডিং অর্ডার, চলমান ডেলিভারি, ট্র্যাকিং, আয় | নিজের `deliveryBoyId` | Phone-as-Email |
| **Customer** | ব্রাউজ, কার্ট, অর্ডার, ওয়ালেট, খাতা, ট্র্যাকিং | নিজের `customerId` | Phone-as-Email |

### ফোন-as-ইমেইল কৌশল
- ফোন → `{phone}@delivery.com`
- ফিক্সড পাসওয়ার্ড: `DUMMY_PASSWORD = "Delivery@123"`
- `handleLogin()` → `signInWithEmailAndPassword`
- লগইন সফল হলে `masterCategory` আপডেট (customer/shopkeeper)
- `onAuthStateChanged` → `setupUIForRole()` → ড্যাশবোর্ড

### অ্যাডমিন লগইন
- `toggleAdminLoginMode()` — ফর্ম টগল
- `handleAdminLogin()` — `signInWithEmailAndPassword(auth, email, password)`
- `handleForgotPassword()` — ✅ ফিক্স করা হয়েছে (`sendPasswordResetEmail` import যোগ করা হয়েছে)

### রেজিস্ট্রেশন (`handleRegister`)
1. নাম + ১০-ডিজিট ফোন ভ্যালিডেশন
2. `shopkeeper` হলে ম্যাপ লোকেশন বাধ্যতামূলক
3. প্রোফাইল ছবি ImgBB-তে আপলোড (✅ ডুপ্লিকেট আপলোড ফিক্স করা হয়েছে — একবারই আপলোড হয়)
4. `createUserWithEmailAndPassword`
5. Nominatim reverse geocode → `pinCode` (ফলব্যাক `"000000"`)
6. `users/{uid}`-এ ডকুমেন্ট সেভ

### URL রোল ও রেফারেল
- `?role=shopkeeper` → `registerRole` সেট → UI আপডেট
- `?ref={uid}` → `localStorage.setItem('dlv_referrer_id', refId)`

### রেফারেল সিস্টেম
- `shareApp()` — `?ref=${uid}` লিংক
- `processReferralReward(orderData)` — শর্ত: `price >= 500`, `referredBy` আছে, `hasGivenReferralReward === false` → referrer admin না হলে ₹২০ বোনাস
- ✅ ফিক্স: স্বাভাবিক OTP ডেলিভারিতেও `processReferralReward` কল হয় (Force Delivery-র মতোই)

### নিরাপত্তা
- কোনো ডিভাইস বাইন্ডিং/Passkey নেই
- ⚠️ `DUMMY_PASSWORD` ও `IMGBB_API_KEY` হার্ডকোডেড — সিকিউরিটি সেকশন দেখুন

---

## 🗄️ Firestore ডেটা মডেল (Collections)

### `users`
```js
{
  name, phone, email, role: "admin|manager|shopkeeper|wholesaler|delivery|customer",
  masterCategory, walletBalance: 0, isManager: false, managerPins: [],
  pinCode, lat, lng, profilePic,
  addresses: [{type, text, landmark, lat, lng}],
  isPremium, isVerified, isBarcodeActive, barcodePlanExpiry, isStandalone,
  freeDelivery, selfDeliveryOnly, isBulkDiscountActive, autoDispatch,
  isOfflineMode, offlineSpeed, offlineReason,
  referredBy, hasGivenReferralReward, khataDue,
  isOnline, lastOnlineAt, lastLocationUpdate, createdAt,premiumExpiry,verifiedExpiry
}
```

master_products

```js
{ name, category, image, imageVector, pHash, createdAt }
```

products

```js
{
  shopId, shopName, masterProductId, name, category, image,
  price, baseWeight, baseUnit, packagingCharge, stock, stockUnit, grade,
  isSmartPricing, discountTiers: [{qty, pct}], extraChargeTiers: [{qty, pct}],
  variants: [{brand, size, unit, price}], tags: [], giftSlabs: [{slab, name, val}],
  freeDelivery, shopLat, shopLng, shopPinCode,
  productType: "wholesale" | undefined, minOrderQty,
  isPremium, isVerified, isStandalone, imageVector, pHash,
  adminMarkup, hsn, createdAt, updatedAt
}
```

orders

```js
{
  masterOrderId, customerId, customerName, customerPhone,
  customerAddress, landmark, lat, lng,
  shopId, shopName, shopLat, shopLng, shopPinCode,
  items: [{prodId, name, qty, price, selectedBrand, selectedSize, selectedUnit, basePrice, shopId, shopName, image}],
  price, deliveryCharge, totalPaidByCustomer,
  otp, pickupOtp,
  status: "pending_shop_accept|preparing|ready|bidding|assigned|picked_up|delivered|rejected_by_shop|cancelled",
  deliveryMode: "urgent|sameday|nextday",
  paymentMethod: "wallet|cod|credit", paymentStatus: "pending|paid|due|cod_pending",
  bidEndTime, lowestBid, lowestBidderId, lowestBidderName,
  deliveryBoyId, deliveryBoyName,
  boyLat, boyLng, isOfflineTracking, fakeSpeed, trackingUpdatedAt,
  delayReason, delayTime, delayUpdatedAt, rating, ratedAt,
  createdAt, acceptedAt, readyAt, assignedAt, pickedUpAt, deliveredAt, prepTimeMinutes
}
```

অন্যান্য কালেকশন

· parties: { name, phone, address, gst, createdAt }
· inventory_stock: { productName, warehouse, rack, distance, side, quantity, partyId, updatedAt }
· dispatch_requests: { stockId, productName, pickedQty, requestedBy, requestedByName, status, createdAt }
· categories: { name, createdAt, addedBy }
· category_requests: { categoryName, shopId, shopName, status, createdAt }
· product_requests: { name, category, image, shopId, shopName, status, createdAt }
· gifts: { name, image, createdAt }
· ads: { type, url, text, targetRole, targetPincode, targetPhone, createdAt }
· pos_sales: { shopId, shopName, items, totalAmount, paymentMethod, customerName, customerPhone, customerAddress, saleDate }
· system_settings/global_config: { commission, khataFee, premiumFee, verifiedFee, standaloneFee, delivery: { baseCharge, perKmCharge, perKgCharge, urgentCharge, isGlobalFree }, updatedAt }

---

⚙️ মূল ফিচারসমূহ

১. Multi-Role Dashboard (৬টি ভিউ)

সব ভিউ #dlv-view-{role}, mp-hidden ক্লাস দিয়ে লুকানো/দেখানো। setupUIForRole(role, userData) সব হাইড করে সক্রিয় ভিউ দেখায় ও ডেটা লোড করে।

২. Smart Open Market + Distance Filter

· renderCustomerProducts() — products onSnapshot, stock > 0 (✅ লিসেনার unsubscribe ফিক্স)
· filterCustomerProducts() — সার্চ + ক্যাটাগরি + Haversine দূরত্ব + নাম+ইউনিট গ্রুপিং
· দূরত্ব স্লাইডার ১–১৫ কিমি (ডিফল্ট ৫)
· প্রতিটি গ্রুপের সস্তা দোকান প্রথমে

৩. Smart Cart (মাল্টি-ভেন্ডর)

· smartCart[], addToSmartCart(prodId), updateSmartCartUI()
· ব্র্যান্ড/সাইজ ড্রপডাউন, ভ্যারিয়েন্ট দাম, Extra Charge, Bulk Discount, ওজন, দূরত্ব, ডেলিভারি চার্জ
· changeCartQty(), removeFromSmartCart(), changeCartVariant()

৪. ডেলিভারি চার্জ

```js
normalCharge = baseCharge + (distance - 2) * perKmCharge + (weight/1000) * perKgCharge
urgent  → normalCharge + urgentCharge
sameday → isFree ? normalCharge / 2 : normalCharge
nextday → isFree ? 0 : normalCharge / 2
final   = Math.ceil(finalDeliveryCharge)
```

isFree = isGlobalFree || isAnyShopFree

৫. Checkout Flow (৩ ধাপ)

1. Smart Cart Modal → 2. Order Confirm Modal → 3. Payment Modal (ওয়ালেট/COD/বাকি)
   proceedToCartCheckout() → updateConfirmBill() → finalizeOrderAndPay() → finalizeSmartCartOrder()

৬. অর্ডার প্লেসমেন্ট (Smart Split + Merge)

finalizeSmartCartOrder(paymentMethod):

· ওয়ালেট ব্যালেন্স চেক
· shopId অনুযায়ী গ্রুপিং
· প্রতি দোকানে pending অর্ডার (pending_shop_accept) থাকলে MERGE, নাহলে NEW
· ৪-ডিজিট otp + pickupOtp
· ওয়ালেট হলে ব্যালেন্স কাটা

৭. Shopkeeper Order Management

· loadShopNewOrders() — ৩টি onSnapshot (নতুন/চলমান/হিস্ট্রি) — ✅ তিনটি লিসেনার unsubscribe ফিক্স
· setPrepTime(minutes) — preparing, prepTimeMinutes, acceptedAt
· markOrderReady(orderId) — ✅ অটো-ডিসপ্যাচ অন থাকলে status: "ready", নাহলে bidding (bidEndTime: now + 120000)
· verifyPickupCode(orderId) — pickupOtp মিললে picked_up
· rejectShopOrder(orderId) — rejected_by_shop
· ✅ টাইমার ভেরিয়েবল ফিক্স (window.shopTimerInterval সর্বত্র ব্যবহৃত)

৮. Reverse Auction (Bidding) + Anti-Sniping

· toggleDeliveryStatus() — অনলাইনে bidding/assigned/picked_up onSnapshot — ✅ users/{uid}.isOnline Firestore-এ সেভ হয় (ম্যানেজার ফ্লিট ও অটো-ডিসপ্যাচ সঠিকভাবে কাজ করে)
· placeBid(orderId, bidAmount) — শেষ ১০ সেকেন্ডে হলে bidEndTime = now + 15000
· autoAssignOrderToWinner(orderId, finalBid) — assigned, deliveryCharge: finalBid — ✅ রেস কন্ডিশন ফিক্স: বিজয়ী অফলাইন থাকলেও অন্য কেউ assignOrderToWinnerById দিয়ে অ্যাসাইন করতে পারে
· ✅ deliveryMode ফলব্যাক: (order.deliveryMode || 'sameday').toUpperCase() — সিঙ্গেল অর্ডারে ক্র্যাশ হয় না

৯. Two-Step OTP

· Pickup OTP — verifyPickupCode()
· Delivery OTP — promptOTP() — ✅ স্বাভাবিক OTP ও Force Delivery উভয় ক্ষেত্রেই processReferralReward() কল হয়
· Force Delivery: OTP ভুলে গেলে Cancel → confirm → delivered

১০. AI Image Search (CLIP + pHash)

· handleSearchImage() → Cropper → saveCroppedImageForSearch()
· CLIP (Xenova/clip-vit-base-patch32) → 512-dim vector
· generatePerceptualHash → 64-bit pHash
· ম্যাচ: pHash diff <= 30 বা CLIP similarity > 0.65
· ✅ ফিক্স: renderFilteredProducts অ্যালিয়াস যোগ করা হয়েছে → AI সার্চের ফলাফল Smart Cart-এর সাথে সামঞ্জস্যপূর্ণ (addToSmartCart)
· ✅ দোকানদারের saveCustomProduct থেকে ভেক্টর জেনারেশন সরানো হয়েছে — ভেক্টর তৈরি হয় শুধু অ্যাডমিন অ্যাপ্রুভের সময় (approveProductRequest)

১১. Live Tracking (Online + Offline AI)

· openTrackModal(orderId) — ম্যাপ + ৩ সেকেন্ড ইন্টারভাল
· Online: Haversine → ETA (distance / 20 km/h × 60)
· Offline: OSRM রুট → coveredDistance = speed × time / 3600 → ইন্টারপোলেশন → bearing → SVG বাইক
· closeTrackModal()

১২. Multi-Route Planner

· openMultiRoutePlanner() — assigned/picked_up অর্ডার → OSRM → পলিলাইন + মার্কার (🛵🏪🏠)
· সামারি: দূরত্ব, সময়, বাকি দোকান

১৩. POS System

· openPOS() — Html5Qrcode, fps 15
· loadPOSManualProducts(), onBarcodeScanned(), addToPOSCart()
· finalizePOSBill(paymentMethod) — pos_sales + WhatsApp বিল (৯১ প্রিফিক্স) — ✅ প্রতিটি আইটেমের stock কমে
· ⚠️ POS-এ স্টক কমানো এখন যোগ করা হয়েছে

১৪. Barcode Generator

· loadBarcodeProducts(), generateBarcodesToPrint() — JsBarcode CODE128 — ✅ পুরনো বারকোড ক্লিয়ার করে (grid.innerHTML = '')
· buyBarcodePlan() — ₹১০০ → isBarcodeActive: true
· ✅ loadBarcodePlanStatus() setupUIForRole-এ কল হয়

১৫. Bulk Editor

· openBulkEditor(), handleBulkImagesAI(), parseExcelPaste(), handleCSVUpload()
· saveBulkData() — ImgBB + CLIP + pHash — ✅ event.target-এর বদলে সরাসরি বাটন রেফারেন্স (async-সেফ)
· ✅ appendBulkRow ফাংশন যোগ করা হয়েছে → Excel/CSV ইমপোর্ট কাজ করে

১৬. Warehouse (warehouse.html)

· স্টক, পার্টি, GST (⚠️ API কাজ করে না), ডেসপ্যাচ অ্যাপ্রুভাল, বাল্ক প্রোডাক্ট
· ⚠️ CSS ক্লাস ডিফাইন নেই → ভিজ্যুয়ালি ব্রoken

১৭. Category Management

· loadCategoriesForDropdowns(), quickAddCategory(), sendCategorySuggestion()
· addNewCategoryAdmin(), deleteCategoryAdmin(), editCategoryAdmin()
· ✅ loadAdminCategoryRequests এখন category_requests লোড করে (product_requests নয়) — approveCategoryRequest() যোগ করা হয়েছে
· ✅ loadAdminProductRequests product_requests লোড করে

১৮. Targeted Ads

· saveAd() — ads কালেকশন
· loadTopAds() — ✅ টার্গেটিং ফিল্টার যোগ করা হয়েছে (targetRole, targetPincode, targetPhone অনুযায়ী)

১৯. Premium/Verified Badges

· handleBadgeToggle(), confirmBadgePurchase(), deactivateBadge()
· ওয়ালেট কাটা → প্রথম admin-এ যোগ → সব প্রোডাক্টে ব্যাজ
· ✅ ব্যালেন্স চেকের সময় Firestore থেকে ফ্রেশ walletBalance নেওয়া হয় (বাসি globalUserData নয়)

২০. System Settings

· loadSystemSettings(), saveSystemSettings()
· ⚠️ commission কোথাও কাটা হয় না

২১. Wallet & Khata

· processRecharge() — ✅ ডুপ্লিকেট ফিক্স (একটি ভার্সন, ইউজার-ইনপুট)
· openKhataModal(), openShopKhataModal(), receivePayment()

২২. Manager Dashboard

· loadManagerDashboard() — ম্যাপ, ফ্লিট, লাইভ অর্ডার, নোটিফিকেশন
· highlightManagerTerritories() — Nominatim Polygon/Circle
· toggleAutoDispatch(), assignClosestDeliveryBoy() — ✅ সিস্টেম সেটিংসের baseCharge/perKmCharge ব্যবহার
· ✅ initAutoDispatch() setupUIForRole-এর manager ব্লকে কল হয়
· ✅ boy.isOnline Firestore-এ সেভ হয় → ফ্লিট লিস্ট ও অটো-ডিসপ্যাচ সঠিক
· ✅ status == "ready" সেট হয় → অটো-ডিসপ্যাচ ট্রিগার হয়

২৩. Admin Dashboard

· loadAdminDashboardUI(), loadMasterProducts(), saveMasterProduct()
· searchPinUsers(), assignPinManager(), changeUserRole()
· রেভিনিউ ডিসপ্লে (price × 0.01)

২৪. Gift / Scratch Card

· addGiftRow(), saveNewGift()
· ✅ gift-image-input আইডি HTML-এ যোগ করা হয়েছে → গিফট ছবি আপলোড কাজ করে

২৫. Offline Mode

· toggleDeliveryLocation(), confirmOfflineMode() (✅ ডুপ্লিকেট ফিক্স — একটি ভার্সন), submitDelayReport(), submitOfflineSpeed()

২৬. Rating

· openRatingModal(), setRating(), submitRating()
· ✅ ডাবল ওয়ালেট পেমেন্ট ফিক্স: submitRating থেকে ডেলিভারি বয়ের ওয়ালেট আপডেট সরানো হয়েছে (ইতিমধ্যে promptOTP → updateWalletsOnDelivery-তে হয়ে গেছে)

২৭. B2B / Wholesaler

· saveWholesaleProduct(), openB2BMarket(), addWholesaleToCart()
· ✅ loadWholesalerProducts ও openB2BMarket — লিসেনার unsubscribe ফিক্স

২৮. Multi-language

· delivery-i18n.js — ১২ ভাষা, ৬টি কী
· ⚠️ delivery-v2.html-এ t() ব্যবহার হয়নি

---

🐞 জানা বাগ (গুরুত্ব অনুযায়ী)

✅ ফিক্স করা হয়েছে (উচ্চ ও মাঝারি গুরুত্ব)

1. ✅ sendPasswordResetEmail import যোগ — Forgot Password কাজ করে
2. ✅ renderFilteredProducts অ্যালিয়াস যোগ — AI সার্চ কাজ করে (Smart Cart-এ যোগ হয়)
3. ✅ appendBulkRow ফাংশন যোগ — Excel/CSV ইমপোর্ট কাজ করে
4. ✅ gift-image-input আইডি HTML-এ যোগ — গিফট ছবি আপলোড কাজ করে
5. ✅ ডাবল ওয়ালেট পেমেন্ট ফিক্স — submitRating থেকে ওয়ালেট আপডেট সরানো
6. ✅ processRecharge ডুপ্লিকেট ফিক্স — একটি ভার্সন, ইউজার-ইনপুট
7. ✅ Auto Dispatch ফিক্স — markOrderReady অটো-ডিসপ্যাচ চেক করে ready/bidding সেট করে
8. ✅ boy.isOnline Firestore-এ সেভ — ম্যানেজার ফ্লিট ও অটো-ডিসপ্যাচ সঠিক
9. ✅ loadTopAds টার্গেটিং ফিল্টার যোগ
10. ✅ saveCustomProduct থেকে AI ভেক্টর সরানো — ভেক্টর শুধু অ্যাডমিন অ্যাপ্রুভে
11. ✅ initAutoDispatch() কল — manager ব্লকে
12. ✅ loadBarcodePlanStatus() কল — shopkeeper ব্লকে
13. ✅ #shop-new-orders-list ডুপ্লিকেট সরানো
14. ✅ ডুপ্লিকেট ছবি আপলোড ফিক্স — একবারই আপলোড
15. ✅ loadAdminCategoryRequests এখন category_requests লোড করে + approveCategoryRequest() যোগ
16. ✅ POS-এ স্টক কমানো যোগ
17. ✅ বারকোড গ্রিড ক্লিয়ার (grid.innerHTML = '')
18. ✅ onSnapshot লিসেনার unsubscribe — renderCustomerProducts, renderShopProducts, loadShopNewOrders (৩টি), loadWholesalerProducts, openB2BMarket, openAddProductModal (২টি)
19. ✅ shopTimerInterval ভেরিয়েবল ফিক্স — window.shopTimerInterval সর্বত্র
20. ✅ saveBulkData-এ event.target → সরাসরি বাটন রেফারেন্স
21. ✅ confirmOfflineMode ডুপ্লিকেট ফিক্স — একটি ভার্সন
22. ✅ autoAssignOrderToWinner রেস কন্ডিশন ফিক্স — assignOrderToWinnerById হেল্পার
23. ✅ deliveryMode ফলব্যাক — (order.deliveryMode || 'sameday').toUpperCase()
24. ✅ assignClosestDeliveryBoy — সিস্টেম সেটিংসের চার্জ ব্যবহার
25. ✅ processReferralReward — স্বাভাবিক OTP ডেলিভারিতেও কল হয়

🟡 নিম্ন / ডিজাইন (এখনো বাকি)

26. ⚠️ commission কোথাও কাটা হয় না (শুধু ডিসপ্লে)
27. ⚠️ মাস্টার প্রোডাক্টে দাম/স্টক অসামঞ্জস্য
28. ⚠️ pHash শুধু master_products-এ (shopkeeper-এর products-এ নয়)
29. ⚠️ CSV split(',') — URL-এ কমা থাকলে ভাঙে
30. ⚠️ addWholesaleToCart-এ shopLat: 0, shopLng: 0
31. ⚠️ Nominatim রেট লিমিট
32. ⚠️ অ্যাডমিন কমিশন ওয়ালেটে যোগ হয় না
33. ⚠️ প্রথম admin-ই টাকা পায় (একাধিক admin থাকলে)
34. ⚠️ lat/lng 0 হলে Google Maps ভুল
35. ⚠️ ep-category একক অপশন
36. ⚠️ barcodePlanExpiry অটো-চেক নেই
37. ⚠️ freeDelivery সিঙ্ক (দোকানদার টগল ↔ প্রোডাক্ট)
38. ⚠️ i18n অসম্পূর্ণ (শুধু ৬টি কী, t() ব্যবহৃত হয়নি)
39. ⚠️ warehouse.html CSS ক্লাস অনুপস্থিত
40. ⚠️ GST API (api.gstin.in) কাজ করে না

---

🔥 Firebase Composite Indexes (আবশ্যক)

Collection Fields
orders customerId ↑, createdAt ↓
orders shopId ↑, status ↑
orders shopPinCode ↑, status ↑
orders deliveryBoyId ↑, status ↑
orders status ↑, createdAt ↓
orders customerId ↑, paymentStatus ↑
orders shopId ↑, paymentStatus ↑
products shopId ↑, productType ↑
products productType ↑
products category ↑
ads createdAt ↓
product_requests createdAt ↓
product_requests status ↑
category_requests status ↑
users role ↑
users role ↑, pinCode ↑
users role ↑, autoDispatch ↑
users role ↑, managerPins (array-contains)

---

🔐 Firestore Security Rules (প্রস্তাবিত)

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function isSignedIn() { return request.auth != null; }
    function userDoc() { return get(/databases/$(database)/documents/users/$(request.auth.uid)).data; }
    function role() { return userDoc().role; }
    function uid() { return request.auth.uid; }

    match /users/{userId} {
      allow read: if isSignedIn();
      allow write: if isSignedIn() && (uid() == userId || role() == 'admin');
    }
    match /master_products/{id} {
      allow read: if isSignedIn();
      allow write: if isSignedIn() && role() == 'admin';
    }
    match /products/{id} {
      allow read: if isSignedIn();
      allow create: if isSignedIn() && (role() in ['shopkeeper','wholesaler','admin']);
      allow update, delete: if isSignedIn() && (resource.data.shopId == uid() || role() == 'admin');
    }
    match /orders/{id} {
      allow read: if isSignedIn() && (
        resource.data.customerId == uid() ||
        resource.data.shopId == uid() ||
        resource.data.deliveryBoyId == uid() ||
        role() in ['admin','manager']
      );
      allow create: if isSignedIn() && role() == 'customer';
      allow update: if isSignedIn() && (
        resource.data.customerId == uid() ||
        resource.data.shopId == uid() ||
        resource.data.deliveryBoyId == uid() ||
        role() in ['admin','manager']
      );
    }
    match /categories/{id} { allow read: if isSignedIn(); allow write: if isSignedIn() && role() == 'admin'; }
    match /gifts/{id} { allow read: if isSignedIn(); allow write: if isSignedIn() && role() == 'admin'; }
    match /ads/{id} { allow read: if isSignedIn(); allow write: if isSignedIn() && role() == 'admin'; }
    match /system_settings/{id} {
      allow read: if isSignedIn();
      allow write: if isSignedIn() && role() == 'admin';
    }
    match /{document=**} { allow read, write: if isSignedIn(); }
  }
}
```

---

🚀 নতুন ডেভেলপারের ধাপে ধাপে গাইড

1. GitHub Pages চালু করুন (Settings → Pages → main)
2. Firebase Project → Web App → config কপি
3. Firebase Auth → Email/Password চালু
4. Firestore Database তৈরি
5. উপরের Indexes তৈরি
6. delivery-v2.html ও warehouse.html-এ firebaseConfig + IMGBB_API_KEY বসান
7. Firebase Auth-এ অ্যাডমিন অ্যাকাউন্ট তৈরি → users/{uid}-এ role: "admin" ডকুমেন্ট
8. delivery-v2.html → 🔑 Admin Login
9. সিস্টেম সেটিংস → কমিশন, ফি, ডেলিভারি চার্জ সেভ
10. ক্যাটাগরি যোগ
11. মাস্টার প্রোডাক্ট যোগ (AI ভেক্টর অটো)
12. ম্যানেজার অ্যাসাইন (পিনকোড)
13. ইনভাইট লিংক শেয়ার (?role=...)
14. দোকানদার প্রোডাক্ট যোগ
15. ওয়্যারহাউজ (warehouse.html)
16. কাস্টমার অর্ডার → দোকানদার অ্যাকসেপ্ট → বিডিং → ডেলিভারি → OTP → Delivered

---

🧪 পরীক্ষার চেকলিস্ট

☑ অ্যাডমিন লগইন → #dlv-view-admin
☑ ফোন-as-ইমেইল লগইন (সব রোল)
☑ রেজিস্ট্রেশন (প্রতিটি রোল) + ম্যাপ লোকেশন
☑ মাস্টার প্রোডাক্ট → CLIP + pHash
☑ দোকানদার প্রোডাক্ট → ভ্যারিয়েন্ট/ডিসকাউন্ট/গিফট
☑ কাস্টমার ব্রাউজ → দূরত্ব ফিল্টার
☑ Fuse.js টেক্সট সার্চ
☑ AI ইমেজ সার্চ (✅ ফিক্স)
☑ Smart Cart → ভ্যারিয়েন্ট → দাম
☑ চেকআউট ৩ ধাপ → অর্ডার
☑ মাল্টি-শপ → বিভক্ত/মার্জ
☑ দোকানদার → প্রস্তুত → বিডিং
☑ ডেলিভারি বয় বিড → Anti-Sniping → অ্যাসাইন
☑ পিকআপ OTP → ডেলিভারি OTP → Delivered
☑ Force Delivery + রেফারেল
☑ লাইভ ট্র্যাকিং (online/offline)
☑ মাল্টি-রুট প্ল্যানার
☑ POS → স্ক্যান → বিল → WhatsApp → স্টক কমে
☑ বারকোড প্রিন্ট (পুরনো ক্লিয়ার হয়)
☑ Bulk Editor → Excel/CSV (✅ ফিক্স)
☑ ওয়্যারহাউজ
☑ ক্যাটাগরি / প্রোডাক্ট রিকোয়েস্ট (✅ category_requests লোড হয়)
☑ ব্যাজ / বারকোড প্ল্যান / Standalone (✅ ফ্রেশ ব্যালেন্স)
☑ সিস্টেম সেটিংস / গ্লোবাল ফ্রি ডেলিভারি
☑ রেফারেল (✅ স্বাভাবিক OTP-তেও)
☑ ম্যানেজার ড্যাশবোর্ড / টেরিটরি (✅ isOnline সেভ)
☑ অটো-ডিসপ্যাচ (✅ ফিক্স)
☑ খাতা / রেটিং (✅ ডাবল পেমেন্ট ফিক্স)
☑ অ্যাড (✅ টার্গেটিং ফিক্স)
☐ i18n (⚠️ অসম্পূর্ণ — ৬টি কী)
☐ GST API (⚠️ কাজ করে না)

---

⚠️ সিকিউরিটি নোট

1. IMGBB_API_KEY হার্ডকোডেড — পাবলিক রিপোতে যে কেউ ব্যবহার করতে পারে। রিস্টার্ট করুন।
2. DUMMY_PASSWORD = "Delivery@123" — সব ফোন-as-ইমেইল ইউজারের একই পাসওয়ার্ড। ফোন নম্বর জানলে যে কেউ লগইন করতে পারবে! গুরুত্বপূর্ণ ঝুঁকি। OTP/কাস্টম টোকেনে মাইগ্রেট করুন।
3. কোনো ডিভাইস বাইন্ডিং নেই — একাধিক ডিভাইসে লগইন সম্ভব। Passkey/ফিঙ্গারপ্রিন্ট যোগ করুন।
4. Security Rules কঠোর করুন — উপরের প্রস্তাব দেখুন।
5. GST API — api.gstin.in ফ্রি নয়; লাইসেন্সকৃত API ব্যবহার করুন।
6. OSRM/Nominatim — ফ্রি, রেট লিমিটেড; প্রোডাকশনে নিজস্ব ইনস্ট্যান্স।

---

🔧 উন্নতির সুপারিশ

তাৎক্ষণিক (✅ সম্পন্ন)

☑ ১২টি উচ্চ-গুরুত্ব বাগ ফিক্স
☑ ১৩টি মাঝারি-গুরুত্ব বাগ ফিক্স
☑ onSnapshot লিসেনার unsubscribe
☑ ডুপ্লিকেট ফাংশন/আইডি পরিষ্কার

স্বল্পমেয়াদি

☐ i18n সম্পূর্ণ + t() প্রয়োগ
☐ warehouse.html CSS/SDK মাইগ্রেশন
☐ কমিশন আসলে কাটা
☐ Scratch Card সম্পূর্ণ
☐ AI ভেক্টর ফরম্যাট একীভূত

দীর্ঘমেয়াদি

☐ Security Rules কঠোর
☐ OTP/টোকেন লগইন
☐ ডিভাইস ফিঙ্গারপ্রিন্ট + Passkey
☐ delivery-v2.html মডুলারে ভাগ
☐ CSS আলাদা
☐ Unit + E2E টেস্ট
☐ FCM পুশ
☐ WhatsApp Business API
☐ পেমেন্ট গেটওয়ে
☐ Error monitoring (Sentry)

---

🗺️ ভবিষ্যৎ রোডম্যাপ

☐ Scratch Card (Canvas reveal)
☐ WebRTC masked calling
☐ Token/Advance + Auto-refund
☐ Subscription plans UI
☐ Multi-language সম্পূর্ণ
☐ PWA (Service Worker + IndexedDB)
☐ অ্যানালিটিক্স ড্যাশবোর্ড
☐ CSV এক্সপোর্ট
☐ FCM নোটিফিকেশন
☐ AI রেকমেন্ডেশন
☐ B2B GST ইনভয়েস
☐ ডেলিভারি ইনসেনটিভ

---

📄 লাইসেন্স

ব্যক্তিগত/ছোট ব্যবসায়িক ব্যবহারের জন্য উন্মুক্ত। পুনঃবিতরণ বা বাণিজ্যিক ব্যবহারের আগে নিজ দায়িত্বে যাচাই করুন।

---

🙏 কৃতজ্ঞতা

Firebase, Leaflet, OpenStreetMap, ArcGIS, OSRM, Nominatim, ImgBB, Cropper.js, JsBarcode, html5-qrcode, qrcodejs, Fuse.js, @xenova/transformers

```

---

**এই ফাইলটি কপি করে আপনার `README.md`-তে পেস্ট করুন।** এতে আপনার করা সব ফিক্স ও আপডেট প্রতিফলিত হয়েছে — ২৫টি উচ্চ ও মাঝারি গুরুত্বের বাগ ফিক্স ✅ চিহ্নিত, অবশিষ্ট ১৫টি নিম্ন/ডিজাইন ইস্যু ⚠️ চিহ্নিত।
