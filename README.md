# 🚀 Hyperlocal Delivery & Marketplace System (v3)

## 📌 Project Overview
This is a comprehensive, single-page application (SPA) built with **Vanilla JavaScript**, **Firebase (Firestore & Auth)**, and **GitHub Pages**. It serves as a multi-vendor hyperlocal delivery and marketplace ecosystem, designed for local businesses (Grocery, Restaurant, Tiles, Marble, etc.) and independent shopkeepers.

The system operates on a multi-tenant SaaS model where the Admin controls the platform, Managers oversee specific PIN codes, Shopkeepers sell products, Wholesalers sell in bulk, Delivery Boys fulfill orders, and Customers make purchases.

---

## 📂 Quick Access to Project Files

> **For AI Models & Developers:** Click the links below to instantly view the raw code for each file.

*   **[delivery-v2.html](https://raw.githubusercontent.com/abedulonline-glitch/coupon-app/main/delivery-v2.html)** - The core Hyperlocal Delivery, POS, and Manager Dashboard App.
*   **[warehouse.html](https://raw.githubusercontent.com/abedulonline-glitch/coupon-app/main/warehouse.html)** - Smart Inventory, Party Management (GST Auto-fill), and Dispatch Approval System.
*   **[firebase-config-beta.js](https://raw.githubusercontent.com/abedulonline-glitch/coupon-app/main/firebase-config-beta.js)** - Firebase project credentials and initialization.
*   **[i18n.js](https://raw.githubusercontent.com/abedulonline-glitch/coupon-app/main/i18n.js)** - Multi-language dictionary.

---

## 🏗️ Tech Stack & Libraries
*   **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES Modules)
*   **Backend / Database:** Firebase (Firestore, Auth)
*   **Hosting:** GitHub Pages
*   **Libraries Used:**
    *   `Leaflet.js`: For interactive maps (Customer address, Shop location, Manager tracking).
    *   `Cropper.js`: For image cropping before upload.
    *   `ImgBB API`: For image hosting.
    *   `JsBarcode`: For generating product barcodes.
    *   `html5-qrcode`: For the POS barcode scanner.
    *   `@xenova/transformers`: For AI-based Image Search (CLIP model).
    *   `Fuse.js`: For fuzzy text search.

---

## 👥 User Roles & Access Levels

1.  **Super Admin / Admin:**
    *   Creates Master Products (Name, Category, Image only).
    *   Manages Platform Settings (Commission rates, subscription fees, delivery charges).
    *   Approves/Rejects Shopkeepers and Delivery Boys.
    *   Manages Categories and Category Requests.
    *   Approves Product Requests sent by Shopkeepers.
    *   Generates and prints A4 Barcode sheets.

2.  **Manager:**
    *   Assigned to one or multiple PIN codes.
    *   Manages Shopkeepers and Delivery Boys within their PIN codes.
    *   Can force-assign orders to delivery boys if no one bids.
    *   Has a live tracking map of shops and delivery boys in their area.
    *   Manages the Warehouse Panel (Stock, Dispatch Approvals).

3.  **Shopkeeper:**
    *   Selects products from the Admin's Master Catalog (or adds custom products in SaaS mode).
    *   Sets Base Price, Weight, Stock, Packaging Charges, and Dynamic Discount Rules.
    *   Can use the B2B Wholesale Market to purchase bulk items from Wholesalers.
    *   Purchases Subscriptions (Premium Badge, Barcode Plan, Standalone Mode).
    *   Requests new products to the Admin.

4.  **Wholesaler (B2B):**
    *   Registers as a bulk supplier.
    *   Lists products from the Admin's Master Catalog with Bulk Price and Minimum Order limits.
    *   Receives B2B orders from Shopkeepers.

5.  **Delivery Boy:**
    *   Registers without a mandatory location.
    *   Bids on "Ready" orders (Reverse Auction with 120s Timer & Anti-sniping logic).
    *   Uses the 4-digit Pickup OTP to collect goods from the Shopkeeper.
    *   Uses the Delivery OTP to hand over the goods to the customer.
    *   Maintains Stock Dispatch requests in the Warehouse panel.

6.  **Customer:**
    *   Registers using Phone-as-Email method.
    *   Browses products based on Distance Range (1-15 km slider).
    *   Uses the Smart Weight/Budget Calculator for custom quantities.
    *   Places orders (Single or Multi-shop Smart Cart).
    *   Can opt for Token/Advance payment (Auto-refund on expiry).
    *   Tracks delivery boys live (with AI offline speed logic).
    *   Receives Scratch Cards/Gifts upon successful deals.

---

## 🗄️ Database Structure (Firestore Collections)

*   `users`: Profiles (Admin, Manager, Shopkeeper, Delivery, Customer, Wholesaler). Includes `walletBalance`, `role`, `pinCode`, `lat`, `lng`, `managerPins`, `isPremium`, `isBarcodeActive`, `freeDelivery`, etc.
*   `master_products`: Created by Admin. Fields: `name`, `category`, `image`, `imageVector` (AI feature).
*   `products`: Created by Shopkeepers/Wholesalers. Fields: `shopId`, `masterProductId`, `price`, `baseWeight`, `unit`, `stock`, `productType` (retail/wholesale), `minOrderQty`, `discountTiers`, `giftSlabs`, `imageVector`.
*   `orders`: Fields: `customerId`, `shopId`, `deliveryBoyId`, `items`, `status` (pending_shop_accept, preparing, bidding, assigned, picked_up, delivered, cancelled), `otp`, `pickupOtp`, `deliveryCharge`, `tokenData`, `giftStatus`, `giftDetails`.
*   `parties`: Supplier/Customer data for GST Billing. Fields: `name`, `phone`, `address`, `gst`, `partyType` (supplier/customer).
*   `inventory_stock`: Warehouse stock. Fields: `productName`, `warehouse`, `rack`, `distance`, `side`, `quantity`, `partyId`.
*   `dispatch_requests`: Delivery Boy's pick requests waiting for Manager approval.
*   `gifts`: Scratch card gift items (Name, Image).
*   `product_requests`: New product suggestions sent by Shopkeepers.
*   `categories`: Approved categories by Admin.
*   `system_settings`: Global configurations (`global_config` document with commission, fees, delivery rates).
*   `ads`: Promotional images/videos (supports Role/Pincode/Phone targeting).

---

## 🧠 Core Business Logic & Algorithms

### 1. Smart Cart & Multi-Vendor Order Splitting
*   Customers can add products from multiple shops into a single Smart Cart.
*   The system internally splits the order into separate orders for each shop but shows a single bill to the customer.
*   **Variant Selection:** Customers can select Brand & Size (e.g., Gamesh 100gm) directly inside the cart.

### 2. Dynamic Delivery Charge & Free Delivery
*   Delivery charge is calculated based on Base Charge + Distance (per km) + Weight (per kg).
*   **Delivery Modes:** 
    *   Urgent: Full Charge + Urgent Extra.
    *   Same Day: Full Charge (or 50% if free delivery is active).
    *   Next Day: Half Charge (or 100% Free if free delivery is active).
*   **Global Free Delivery:** Admin can toggle a switch to make delivery free for everyone.
*   **Shop Free Delivery:** Shopkeepers can toggle free delivery for their specific products.

### 3. Reverse Auction (Bidding) & Auto-Dispatch
*   When a shopkeeper marks an order as `ready`, Delivery Boys can **Bid** on it.
*   **Timer Logic:** 120 seconds for normal, 45 seconds for urgent orders.
*   **Anti-Sniping:** If a bid is placed in the last 10 seconds, the timer extends by 15 seconds.
*   **Auto-Assign:** After the timer ends, the system automatically assigns the order to the lowest bidder.

### 4. Subscription & Monetization (Admin Revenue)
*   **Premium/Verified Badges, Barcode Plan, Standalone Mode** for Shopkeepers.
*   **Token/Advance System:** Customers can pay a token amount (Fixed ₹ or %) at checkout. If the deal isn't completed within the expiry time (e.g., 48h), the order is cancelled and the token is auto-refunded to the Customer's wallet.

### 5. Anti-Fraud & Security
*   **Two-Step OTP:** Pickup OTP (Shopkeeper to Delivery Boy) and Delivery OTP (Customer to Delivery Boy).
*   **Maker-Checker System:** Delivery Boys request stock dispatch; Managers must approve it to deduct the stock.
*   **WebRTC Ready:** Architecture supports masked calling between Customer, Delivery Boy, and Manager.

### 6. AI Image Search (CLIP Model)
*   Uses CLIP Vision Model (`Xenova/clip-vit-base-patch32`).
*   When a product is added, an `imageVector` (256 dimensions) is generated.
*   Customers can take a photo, crop it, and search for visually similar products using Cosine Similarity.
*   Threshold is set to 0.55 (55%).

### 7. Smart Scratch Card & Gifts
*   Customers receive a locked Scratch Card upon placing a Token order.
*   The card unlocks only when the Manager clicks "Deal Complete".
*   The customer scratches the card (Canvas-based) to reveal the gift.
*   The Manager clicks "Gift Given" to hide the card from the customer's dashboard.

---

## 📱 POS (Point of Sale) System
*   **Instant Scanner:** Uses the phone's camera to scan barcodes.
*   **Quick Billing:** Automatically adds scanned items, allows manual quantity adjustments (`+`/`-`), and calculates the total.
*   **WhatsApp Receipt:** Sends a pre-formatted text receipt to the customer.
*   **A4 Barcode Print:** Admins can generate an A4 PDF/Print sheet.

---

## 🗺️ Map Integration
*   Uses `Leaflet.js` + `OpenStreetMap` (Free).
*   **Customer Address:** Interactive map for pinning addresses.
*   **Manager Dashboard:** Live tracking of shops (`🏪`) and delivery boys (`🛵`).
*   **Customer Live Tracking:** Shows the delivery boy moving towards the customer with AI-based offline tracking (simulated speed) if the delivery boy loses network.

---

## 🔧 Recent Updates (Session Log)
*   Implemented Phone-as-Email Auth & Role-based Dashboards.
*   Added Smart Weight/Budget Calculator with Dynamic Pricing.
*   Implemented Barcode Generation and POS Billing.
*   Added Manager Dashboard with Live Map Tracking and Auto-Dispatch.
*   Integrated AI Image Vector generation (CLIP) & Image Search via Cropper.
*   **v3 Updates:**
    *   **Multi-Role System:** Added Wholesaler (B2B) role and dashboards.
    *   **Smart Cart:** Added Brand/Size variant selection and Multi-Vendor order splitting.
    *   **Advanced Delivery Logic:** Added Global/Shop Free Delivery toggles, Dynamic Delivery Charges, and Urgent/Same-day/Next-day modes.
    *   **Bidding System:** Added 120s timer, anti-sniping, and instant lowest-bid assignment.
    *   **Two-Step OTP:** Added Pickup OTP and Delivery OTP.
    *   **Token System:** Added Flexible Token (₹ or %), Auto-Expiry, and Wallet Refund.
    *   **Gamification:** Added Locked Scratch Cards, Geo-fenced unlock (via Manager approval), and Gift management.
    *   **Warehouse System:** Added `warehouse.html` for Inventory, Rack/Location management, GST Auto-fill via API, and Dispatch Approvals.
    *   **Targeted Ads:** Admin can target ads based on Role, Pincode, and Phone number.
    *   **Product Requests:** Shopkeepers can suggest new products to Admin.
    *   **Event Listeners:** Added Live Tracking, Delay Reports, and Offline mode for Delivery Boys.

---

## 🚀 How to Deploy
1. Clone the repository.
2. Update `firebase-config-beta.js` with your Firebase project credentials.
3. Update the ImgBB API Key in `delivery-v2.html` and `warehouse.html`.
4. Ensure `warehouse.html` is in the same directory as `delivery-v2.html`.
5. Push to GitHub and enable GitHub Pages.
