# Maa Shakti Welding Work_Vansoli

An offline-first personal ledger and workshop management app (Android APK & PWA) built for **Maa Shakti Welding Work, Vansoli** to manage orders, labor billing, worker attendance, material expenses, personal withdrawals (upad), and partner profit sharing.

## ✨ Key Features

- **Order & Billing Management:** Track customer orders, itemized labor/work billing, GST (optional), advances/payments, and pending dues.
- **Worker Attendance & Wages:** Daily attendance register (`1` / `0.5` / `0` days) and lumpsum wage support with automatic salary calculations.
- **Expenses & Personal Upad:** Record material/shop expenses (`who paid`) and individual partner/worker withdrawals per order.
- **Partner Settlement:** Automatic net profit calculation and equal/custom partner share breakdown.
- **Print & PDF Bills:**
  - **Customer Bill Print:** Clean customer-facing invoice with shop logo, advances, and net payable balance.
  - **Partner Full Ledger (A4):** Complete internal order breakdown including expenses, attendance, and partner shares.
- **Offline-First + Auto-Sync:** Works without internet (`localStorage` + `service-worker.js`) and automatically syncs pending changes when back online.
- **Dynamic Google Sheets & Drive Sync:** Two-way sync with any copy of the `MSW_Hisab_Database` 6-tab Google Sheet (`Orders_Master`, `Billing_Items`, `Customer_Payments`, `Expenses`, `Personal_Upad`, `Attendance`) plus Google Drive JSON backup.
- **Mobile Gestures:** Smooth horizontal swipe between tabs, two-finger pinch-to-zoom, and hardware Back button navigation.

## 📁 Project Structure

```text
├── package.json
├── capacitor.config.json
├── .github/
│   └── workflows/
│       └── build-apk.yml
└── www/
    ├── index.html
    ├── manifest.json
    ├── service-worker.js
    ├── icon-192.png
    ├── icon-512.png
    └── icon-512-maskable.png
