# Project: Smart Foodie POS (Android Mobile App)

## 1. Project Overview
A touch-optimized, mobile-first POS system for a food business. Designed to run on Android devices as a PWA (Progressive Web App), allowing the owner to take orders, manage the menu, and track sales offline.

## 2. Business Requirements
### A. Menu & Categories
* Create food categories: Rice & Curry, Kottu, Short Eats, Drinks, etc.
* Each item needs: Name, Price, Image (optional), and Availability toggle (On/Off).

### B. Mobile Ordering (POS)
* **Touch-Friendly UI:** Large buttons for easy use with one hand.
* **Order Modes:** Dine-in (select Table Number) or Takeaway.
* **Cart Logic:** Add/Remove items, adjust quantities, and calculate total instantly.

### C. Digital Receipt & Billing
* **WhatsApp Integration:** Generate a text-based receipt and open WhatsApp to send it to the customer.
* **Print Support:** Option to connect to a Bluetooth thermal printer.

### D. Kitchen & Order Status
* Simple dashboard to see "Pending" orders and mark them as "Completed".

### E. Sales & Reports
* Daily Sales Summary: Total cash, total card, and most sold food items.

---

## 3. Technical Requirements & Stack
* **UI/UX:** Tailwind CSS (Mobile-first responsive design).
* **Core Logic:** Vanilla JavaScript (ES6+).
* **Database:** Dexie.js (IndexedDB) for 100% offline data storage inside the phone.
* **App Wrapper:** PWA (Manifest.json + Service Worker) to make it "Installable" on Android without a Play Store account.

---

## 4. Database Schema (Dexie.js)
Database Name: `FoodieAppDB`
* `menu`: `++id, name, price, category, isAvailable`
* `orders`: `++id, items, total, type, tableNo, status, timestamp`
* `settings`: `key, value` (Store shop name, phone number, etc.)

---

## 5. Detailed Implementation Steps

### Phase 1: Mobile-First Setup
1. Create `index.html`.
2. Add Viewport Meta Tag (Crucial for Android):
   `<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">`
3. Link Tailwind CSS and Dexie.js.

### Phase 2: App UI Design
* **Header:** Search bar and Category filters (pills/scrollable).
* **Main Area:** Two-column grid of food cards.
* **Bottom Bar:** Quick access to 'New Order', 'Kitchen', and 'Reports'.
* **Cart Drawer:** A slide-up panel to view and confirm the order.

### Phase 3: Logic Development
1. **Menu Logic:** Functions to load items by category and toggle availability.
2. **Order Logic:**
   * `addToCart(item)`: Add and update quantity.
   * `checkout()`: Save order to `orders` table.
3. **WhatsApp Receipt:** * Create a function to format the order into a string.
   * Use `window.open('https://wa.me/?text=' + encodedText)` to send.

### Phase 4: Making it an "App" (PWA)
1. **Manifest.json:** Define app icon (192x192), splash screen, and "standalone" display mode.
2. **Service Worker:** Basic script to cache the HTML/CSS/JS so the app works without the internet.

---

## 6. File Structure
```text
/food-pos-app
│
├── index.html          # Main App Interface (All-in-one)
├── manifest.json       # Android App Manifest
├── sw.js               # Service Worker (Offline Support)
├── /js
│   ├── db.js           # Dexie Database Setup
│   └── app.js          # Cart, UI, and WhatsApp Logic
└── /assets
    └── logo.png        # App Icon