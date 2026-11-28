# MOBILE APPLICATION DEVELOPMENT | PROJECT PROPOSAL

## KhataPro
**Smart Business, Inventory & Udhaar Management System for Local Shopkeepers**

| Field | Details | Field | Details |
| :--- | :--- | :--- | :--- |
| **Student Name:** | M Umair Saqib | **Registration No:** | 242201045 |
| **Class / Section:** | BSCS-5A | **Platform:** | Android (Java) |
| **Submitted To:** | Sir Uzair | **Course:** | Mobile App Dev |
| **Department:** | Computer Science | **Submission Date:** | November 25, 2026 |

---

## 01. EXECUTIVE SUMMARY & PROBLEM STATEMENT

Across Pakistan's retail and neighborhood kiryana ecosystem, thousands of small shopkeepers still rely on traditional paper notebooks (*kacha khata*) to track customer credit (*udhaar*), supplier payments, daily cash inflows, and shelf inventory. Manual ledger keeping is inherently error-prone, vulnerable to physical loss or damage, and lacks real-time visibility into outstanding receivables, profit margins, or impending stockouts.

**Proposed Solution:** KhataPro is an offline-first Android application built in Java that digitizes daily bookkeeping, credit recovery, and inventory control for local merchants. By combining multilingual support (Urdu, Roman Urdu, and English), voice-driven transaction entry, OCR bill scanning, and predictive business insights, KhataPro eliminates manual calculations while remaining intuitive for non-technical shopkeepers.

---

## 02. CORE FUNCTIONALITIES & UNIQUE VALUE-ADDED FEATURES

| Core Bookkeeping & Operations | AI & Smart Differentiators (Unique Features) |
| :--- | :--- |
| • **Digital Customer Khata:** Dedicated customer profiles with running udhaar/payment logs and instant auto-calculated balances. | • **AI Voice Khata:** Speak naturally in Urdu/Roman Urdu (e.g., *"Ali ko 500 rupay ka udhaar likh do"*) to auto-fill entries with confirmation. |
| • **Inventory & Low-Stock Alerts:** Real-time stock tracking with automated threshold alerts before high-demand items run out. | • **Smart Business Assistant:** Natural-language Q&A answering *"How much did I earn today?"* or *"Who owes me the most?"* |
| • **Digital Invoices & Expense Logs:** Generate itemized sales bills, track shop overheads, and compute daily net profit/loss. | • **Payment Risk Indicator:** Flags chronically overdue accounts based on historical payment delays as a soft advisory cue. |
| • **Multilingual Interface:** Seamless switching between Urdu, Roman Urdu, and English for localized accessibility. | • **Smart Stock Prediction:** Forecasts imminent stock depletion using rolling historical sales velocity. |
| • **PDF Reports & Multi-Device Sync:** Exportable ledger statements and cloud synchronization across Android devices. | • **WhatsApp Digital Receipts & Offline-First:** 1-tap receipt sharing via WhatsApp; full local operation with auto-sync on reconnection. |

---

## 03. APPLICATION SCREEN ARCHITECTURE (12 MODULES)

KhataPro is structured around 12 streamlined Android screens designed for minimal taps and rapid counter-side checkout:

| # | Screen Module | Description | # | Screen Module | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1.** | **Login / Signup** | Phone OTP & email authentication via Firebase Auth with biometric/PIN quick-lock. | **7.** | **Inventory Management** | Categorized product catalog displaying current stock levels, unit costs, and low-stock highlights. |
| **2.** | **Business Setup** | One-time onboarding for shop name, currency, preferred language, and opening cash balance. | **8.** | **Add / Edit Products** | Barcode/SKU entry, purchase/sale pricing, reorder thresholds, and ML Kit OCR bill import. |
| **3.** | **Business Health Dashboard** | Central hub displaying today's sales, expenses, estimated profit, total udhaar, and stock value. | **9.** | **Sales & Digital Invoices** | Quick point-of-sale billing that automatically deducts stock and logs cash or udhaar sales. |
| **4.** | **Customer List** | Searchable directory showing each customer's net receivable/payable badge and risk indicator. | **10.** | **Expense Management** | Log daily operational costs (rent, electricity, transport) for accurate net profit calculation. |
| **5.** | **Customer Ledger** | Chronological timeline of credit/payments, running balance, PDF export, and WhatsApp reminder trigger. | **11.** | **Reports & Analytics** | Interactive MPAndroidChart visuals for revenue trends, top debtors, and slow-moving stock. |
| **6.** | **Add Transaction** | Dual-mode entry supporting keypad input and AI Voice Khata parsing with confirmation prompt. | **12.** | **Backup & Settings** | Manual/automatic cloud sync status, local database backup/restore, and language preferences. |

---

## 04. TECHNICAL STACK & OFFLINE-FIRST SYSTEM ARCHITECTURE

To guarantee zero downtime in shops with unstable mobile data, KhataPro implements a Repository Pattern backed by a local SQLite/Room single source of truth synchronized asynchronously with Firebase:

| Architectural Layer | Selected Technology | Role & Implementation Details |
| :--- | :--- | :--- |
| **Core Language & IDE** | Java (Android Studio) | Native Android SDK development using MVVM architecture, LiveData, and Material Design 3. |
| **Local Persistence** | Room Database (SQLite) | Offline-first storage for customers, ledgers, products, and sync-queue flags. |
| **Cloud Sync & Auth** | Firebase Firestore & Auth | Real-time multi-device cloud replication, conflict resolution, and secure user login. |
| **Media & Backups** | Firebase Storage & iText/PDF | Cloud storage for receipt images, encrypted DB backups, and formatted PDF ledger generation. |
| **Receipt Scanning** | Google ML Kit OCR | Extracts supplier items, quantities, and totals from printed wholesale bills via camera. |
| **Voice Khata Engine** | Android SpeechRecognizer | Captures Urdu/Roman Urdu speech and maps entities (Name, Amount, Udhaar/Payment) via NLP rules. |
| **Data Visualization** | MPAndroidChart | Renders bar, line, and pie charts on the Business Health Dashboard and Analytics screens. |

---

## 05. DEVELOPMENT ROADMAP & PROJECT TIMELINE (8 WEEKS)

| Phase & Duration | Key Engineering Milestones | Deliverables |
| :--- | :--- | :--- |
| **Phase 1: Weeks 1–2** | UI/UX wireframing, Material 3 layouts, Room DB schema design, and Firebase Auth setup. | Interactive XML UI & Local DB |
| **Phase 2: Weeks 3–4** | Core Customer Khata, Udhaar/Payment ledgers, Inventory CRUD, and Sales/Invoice billing. | Functional Offline Bookkeeping |
| **Phase 3: Weeks 5–6** | AI Voice Khata parser, ML Kit OCR bill scanning, Firestore background sync, and WhatsApp sharing. | Smart & Cloud Modules |
| **Phase 4: Weeks 7–8** | MPAndroidChart analytics, Stock/Risk heuristics, Urdu/Roman Urdu localization, and QA testing. | Final Release APK & Report |

---

## 06. EXPECTED IMPACT & CONCLUSION

KhataPro bridges the gap between complex enterprise accounting software and informal paper registers. By pairing a resilient offline-first Room/Firebase architecture with practical AI conveniences—such as Urdu Voice Khata, OCR bill capture, payment risk cues, and stock depletion forecasting—the application empowers local shopkeepers to recover credit faster, prevent stockouts, and make data-driven daily business decisions.