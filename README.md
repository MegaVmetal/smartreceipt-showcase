# 🚀 SmartReceipt BG & Biz — Technical Case Study & Architecture Showcase

[![License: MIT](https://img.shields.io/badge/License-MIT-gold.svg)](https://opensource.org/licenses/MIT)
[![Stack: React 19](https://img.shields.io/badge/Stack-React%2019-emerald.svg)](https://react.dev/)
[![Backend: GCR / Express](https://img.shields.io/badge/Backend-GCR%20%2F%20Express-blue.svg)](https://cloud.google.com/run)
[![Database: Firestore Multi--Db](https://img.shields.io/badge/Database-Firestore%20Multi--Db-orange.svg)](https://firebase.google.com/)
[![AI: Gemini API](https://img.shields.io/badge/AI-Gemini%20API-purple.svg)](https://deepmind.google/technologies/gemini/)

> [!IMPORTANT]
> **CLOSED-SOURCE PROPRIETARY PROJECT**  
> This repository is a **Public Technical Case Study and Architectural Showcase** outlining the engineering principles, design systems, and database structures behind the **SmartReceipt** SaaS ecosystem. The production-grade source code, API keys, and proprietary prompt matrices remain private to protect Valentin Kirilov's commercial intellectual property.

---

## 📖 Executive Summary

**SmartReceipt** is a next-generation high-end fintech SaaS ecosystem designed for the Bulgarian market, consisting of two decoupled client applications, a unified containerized Express backend, and a native terminal automation utility.

1. **SmartReceipt BG (B2C Client)**: A progressive web application (PWA) built for individuals and families to scan paper receipts, track monthly household budgets, perform price comparisons across major chains, split complex restaurant bills, consult an empathetic AI Financial Mentor, customize their bottom navigation menu layout, and integrate their personal AI assistants via Model Context Protocol (MCP).
2. **SmartReceipt Biz (B2B SaaS Portal)**: A standalone business portal (`smartreceipt-biz`) engineered with a high-end Gold-Obsidian styling system, providing real-time warehouse inventory ledgers, scanned invoice archives, VAT recovery analysis (20%, 9%, 0% rates), and direct localized CSV accounting exports.
3. **SmartReceipt Watcher (Phase 4 Automation CLI)**: A native, zero-dependency Node.js background daemon that recursively watches local folders, parses documents via simulated AI OCR, prints color-coded terminal summaries, and records transaction logs.

---

## 📐 Unified System Architecture

The following Mermaid diagram visualizes the decoupled multi-tenant B2C and B2B SaaS ecosystem:

```mermaid
graph TD
    %% Clients
    B2C_Client["📱 B2C PWA Client <br> (smartreceipt-bg) <br> HSL Sage Green / Glass"]
    B2B_Client["💼 B2B SaaS Portal <br> (smartreceipt-biz) <br> HSL Gold-Obsidian"]
    Watcher_CLI["💻 Local Watcher CLI <br> (smartreceipt-watcher) <br> Native Node.js Daemon"]

    %% Authentication
    Firebase_Auth["🛡️ Firebase Auth <br> (Google OAuth 2.0 / Persistent Sessions)"]

    %% Backend Server
    Express_Server["⚙️ B2C/B2B Express Server <br> (Google Cloud Run Container)"]

    %% AI APIs
    Vertex_AI["🧠 Google Vertex AI <br> (Gemini 2.5 Flash / Pro)"]
    Google_Search["🌐 Google Search Grounding <br> (Live Price Comparisons)"]

    %% Multi-Tenant Databases
    Firestore_DB[(🔥 Multi-Database Firestore <br> Database ID: ai-studio-4183093...)]
    Users_Coll["Collection: /users <br> (isBusinessEnabled / businessId)"]
    Receipts_Coll["Collection: /users/{uid}/receipts <br> (isInvoice: true / invoiceNumber)"]
    Inventory_Coll["Collection: /inventories/{businessId}/products <br> (SKU tracking / Atomic steps)"]

    %% Client Relations
    B2C_Client --> Firebase_Auth
    B2B_Client --> Firebase_Auth
    
    %% Firestore scopes
    B2C_Client --> |Real-time snapshot| Receipts_Coll
    B2B_Client --> |Real-time snapshot| Inventory_Coll
    B2B_Client --> |Scope filter| Receipts_Coll
    
    %% Authentication & Database Relations
    Firebase_Auth --> Users_Coll
    
    %% API / OCR Communications
    B2C_Client --> |Secure POST /api/scan| Express_Server
    B2B_Client --> |Camera Scan POST /api/scan| Express_Server
    Watcher_CLI --> |Optional HTTP POST| Express_Server
    
    %% AI Orchestration
    Express_Server --> |Prompt Matrix| Vertex_AI
    Vertex_AI --> |google_search tool| Google_Search
    
    %% Firestore Writes
    Express_Server --> |Write parsed invoice| Receipts_Coll
    
    %% Formatting
    style B2C_Client fill:#064e3b,stroke:#059669,stroke-width:2px,color:#fff
    style B2B_Client fill:#1e1b4b,stroke:#d97706,stroke-width:2px,color:#fff
    style Watcher_CLI fill:#1f2937,stroke:#374151,stroke-width:2px,color:#fff
    style Express_Server fill:#1e3a8a,stroke:#2563eb,stroke-width:2px,color:#fff
    style Vertex_AI fill:#4c1d95,stroke:#7c3aed,stroke-width:2px,color:#fff
    style Firestore_DB fill:#7c2d12,stroke:#ea580c,stroke-width:2px,color:#fff
```

---

## 🎨 Creative Brand Guidelines & Themes

To establish visual excellence, both client applications utilize curated, high-contrast HSL color palettes and glassmorphism cards instead of generic framework styles.

### 🌿 B2C Consumer Theme: Sage Green & Mint Glassmorphism
- **Aesthetic**: Suspended, calm, and health-focused financial tracking.
- **Tokens**:
  - Primary Green Accent: `hsl(142 76% 36%)`
  - Emerald Mint Background: `hsl(142 80% 98%)` with dark mode transitions.
  - Floating suspended cards (`.glass`) and interactive custom scrollbars.

### 👑 B2B Enterprise Theme: Obsidian Dark & Amber Gold
- **Aesthetic**: Premium, executive dashboard look for retail store managers.
- **Tokens**:
  - Primary Brand Gold: `hsl(38 90% 48%)`
  - Obsidian Dark Slate background: `hsl(220 30% 3.5%)`
  - Metallic radial grid mesh (`.gradient-mesh`) and strong suspended glass overlays (`.glass-strong`).

---

## ⚙️ Strict Architectural Commitments

The codebase enforces immutable principles to guarantee security, accuracy, and legal compliance.

### 1. Currency Invariance (Euro-First Database)
- **Rule**: All transaction values, purchase totals, and stock prices are stored and calculated strictly in **Euro (€)**.
- **Why**: Bulgaria joined the Eurozone in 2026. This prevents database roundoff anomalies.
- **Bulgarian Lev (BGN) presentation**: Conversions to BGN (using the official fixed exchange rate `1.95583`) are performed strictly in the **presentation layer (view component)** when rendering secondary prices for Bulgarian citizens.

### 2. Zero-Leakage FSD Boundary Isolation
- **Rule**: B2C personal budgeting coordinates (e.g. food cycles, household spending advice) are completely isolated from B2B warehouse inventory modules.
- **Directories**: Organized strictly under modular **Feature-Sliced Design (FSD)** paradigms, ensuring B2B portals run in a standalone directory with decoupled dependencies.

### 3. Local Sandbox Bypass Mode
- **Rule**: The B2B portal must run on `http://localhost:5173/` during local development without being blocked by Firebase Auth unauthorized-domain whitelisting.
- **Bypass**: Built a highly interactive local state simulator directly into the authentication gate. Clicking "Демо Режим (Bypass)" loads mock inventory SKU arrays and parses drag-and-drop receipts instantly, allowing 100% test coverage offline.

### 4. EU AI Act & GDPR Compliance
- **AI Act (Article 52)**: Embedded clear Bulgarian transparency notifications informing users they are interacting with an AI system.
- **AI Disclaimer**: Explicitly warns that AI models may "hallucinate". Users must review and approve OCR parsed invoices before committing them to the ERP inventory.
- **GDPR & DPA**: All Vertex AI requests undergo data minimization: no emails, names, or profile pictures are transmitted. Requests are governed by Google Cloud DPA, preventing model training on user invoice images.
- **Trade Secrets Act (ЗЗТТ)**: Corporate EIK registers and stock logs are protected as commercial trade secrets.

---

## 🛠️ Advanced Feature Showcases

### A. Proportional Split Splitter with Tip Calibration
- **Proportional unit shares**: Instead of dividing receipt totals equally, users assign exactly how many units of an item each person consumed (e.g., 3 coffees for person A, 2 for person B).
- **Tip & Rounding balance**: Dual inputs for Tip (€) and Grand Total auto-balance, with a single-click rounding button that rounds the totals up to the nearest multiple of 5 or 10.
- **Identity-Based Saving**: Saves only the specific participant's split items and tip to their Firestore collection, excluding other friends' data for privacy.

### B. Webcam/Document Invoice OCR Scanner
- **webcam Stream**: Captures invoices live via `getUserMedia` and Canvas APIs.
- **Laser scan overlay**: Animates a golden laser horizontal scan beam down the document during OCR.
- **ERP SKU Auto-Matching**: Compares scanned invoice rows with existing warehouse stocks. Triggers green badges `[Намерен SKU]` with stock deltas (e.g., Coffee stock `12` -> `20` units) or gold badges `[Ново SKU]` suggesting a new database item registration.

### C. Sibling CLI Watcher Daemon
- **Zero-Dependency implementation**: Built purely with native Node.js libraries (`fs`, `path`, `http`).
- **Ansi reports**: Watches `./dropzone` recursively. When an invoice is dropped, it prints a colored terminal dashboard, displays terminal progress bars, prints detailed ASCII receipt tables, and writes JSON metadata logs.

### D. Customizable Bottom Navigation & Dynamic Reordering (v1.3.0)
- **Dynamic Layout Composition**: Users can reorder or toggle menu items in their Profile settings to prevent viewport layout squeeze on narrow mobile viewports.
- **Dual-Storage Persistence**: Instantly falls back to local storage and syncs changes directly with the Firestore user profile document.

### E. Model Context Protocol (MCP) Integration (v1.2.1)
- **Secure Token Handshake**: Generates a secure persistent token (`mcp_...`) allowing local AI agents (Cursor, Claude Desktop, or Gemini) to securely query expenses or upload parsed receipt items via standardized JSON-RPC schemas.

### F. Smart Notification Hub & Planned Expenses Reminders (v1.3.6)
- **Family Shopping Warnings**: Real-time family shopping list subscription to warn users of uncompleted items on dashboard load, preventing redundant trips and conflicts.
- **Due Month Calculations**: Scans configured periodic expenses (vehicle inspections, property taxes, insurances, vehicle services) due next month and displays warnings.
- **Price Verification Integration**: Dynamically formats localized Google Search queries to allow users to verify current service prices in Bulgaria with one click.

### G. Price Inconsistency Resolution & Gemini Prompt Hardening (v1.3.7)
- **OCR Prompt Hardening**: Upgraded Vertex AI prompt templates for receipt scans and manual entries to strictly distinguish unit prices from total line item prices. This guarantees that multi-quantity items (e.g. "3 x 3.50") calculate the correct total (10.50 €) and resolve rounding discrepancies.
- **Express Rate Limiter and State Restorations**: Resolved type safety mismatches in the background server rate limiters, and restored missing React state declarations within the category normalization dashboards.

### H. Configurable Stock Tracker & Smart Alerts (v1.3.8)
- **Configurable Stock/Inventory Tracker**: Integrated a Stock Tracker card in the shopping list displaying current stock levels for frequently consumed family items (e.g. cigarettes, milk).
- **Auto-Incrementing from Receipts**: Scans items inside uploaded or manually entered receipts to automatically find matches and increment stock levels when purchased.
- **Smart Notification Hub Alerts**: Warns users on the dashboard when stock levels fall below configured thresholds, with a one-click button to quickly add the item back to the shopping list.

---

## 📞 Strategic Handover & Contact

For architectural discussions, SaaS consultation, or commercial inquiries:
- **Email (Technical support):** [support@smartreceipt.bg](mailto:support@smartreceipt.bg)
- **Email (Privacy & Compliance):** [privacy@smartreceipt.bg](mailto:privacy@smartreceipt.bg)
- **Web App portal:** [smartreceipt-bg-app.web.app](https://smartreceipt-bg-app.web.app)
