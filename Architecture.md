# Public Architectural Design & FSD Organization

This document details the file structure organization and design separations utilized across the **SmartReceipt** SaaS codebase to achieve a highly scalable, decoupled, and maintainable software architecture.

---

## 📁 Public Directory Structure Map

The codebase is organized into isolated workspaces, separating B2C client assets, B2B enterprise SaaS structures, local automation daemons, and public showcases:

```
ProjectBGReceipt/
│
├── smartreceipt-bg/             # 📱 B2C Consumer PWA Client & Server
│   ├── tsconfig.json            # Strict TypeScript rules
│   ├── server.ts                # Express backend (GCR container orchestrating Gemini API)
│   ├── firestore.rules          # Secure Firestore Security Rules
│   └── src/
│       ├── types.ts             # B2C interfaces (Receipt, Family, User)
│       ├── firebase.ts          # Authentication and DB initialization
│       ├── index.css            # Sage Green styling and glassmorphic utilities
│       ├── lib/                 # Pure utility helper libraries
│       │   ├── date-util.ts     # European DD-MM-YYYY parsers & sorting
│       │   └── currency.ts      # Euro-to-BGN presentation converter
│       └── components/          # Feature-Sliced modular components
│           ├── Dashboard.tsx    # Personal finances & Recharts
│           ├── EditReceiptModal.tsx # Proportional restaurant split & Tip inputs
│           ├── ShoppingList.tsx # Family shared list & market price comparison
│           ├── Profile.tsx      # User settings & Bottom Menu customization controls
│           ├── ChangelogModal.tsx # Version history & Feature highlight modals
│           ├── PrivacyPage.tsx  # GDPR Compliance template
│           └── TermsPage.tsx    # General Terms of Service
│
├── smartreceipt-biz/            # 💼 Standalone B2B SaaS Warehouse Portal
│   ├── Architecture.md          # B2B brand tokens and currency invariance
│   ├── Memory.md                # B2B developer session timeline logs
│   ├── package.json             # Core SaaS dependencies (recharts, motion)
│   └── src/
│       ├── types.ts             # Strict B2B models (InventoryItem, Invoice)
│       ├── firebase.ts          # Sandbox & production DB connectivity
│       ├── index.css            # Golden Obsidian styling, custom meshes
│       └── components/
│           ├── Dashboard.tsx    # 4 gold KPI widgets & low stock alerts
│           ├── InventoryLedger.tsx # Stock grid tables & atomic steppers
│           ├── InvoicesLedger.tsx  # Scanned invoice matrix logs
│           ├── Analytics.tsx    # VAT groupings & accountant CSV generator
│           └── Scanner.tsx      # webcam/file OCR document scanner
│
├── smartreceipt-watcher/        # 💻 Phase 4 Local Folder Watcher Daemon
│   ├── package.json             # Daemon runner configuration
│   ├── index.js                 # Native Node.js chokidar-free folder watcher
│   └── README.md                # Watcher CLI user manual
│
└── smartreceipt-showcase/       # 🚀 Public Technical Case Study & Showcase
    ├── package.json             # Showcase metadata
    ├── README.md                # System architectures & Mermaid diagrams
    └── Architecture.md          # Architectural and folder design specifications
```

---

## 🧱 Clean Engineering Boundaries & FSD Rules

Both applications strictly follow the **Feature-Sliced Design (FSD)** paradigm to eliminate architectural bloat:

### 1. Public / Presentation Layer Decoupling
All components in the `/components` directories are decoupled from direct state mutators. For instance, the B2B `<Scanner />` and B2B `<InventoryLedger />` components do not call Firebase Firestore directly; instead, they trigger abstract event callbacks (like `onInventoryChange` or `onInvoiceAdd`), which are orchestrated at the parent layer (`App.tsx`). This allows them to run seamlessly in both **Real database mode** and **Offline Sandbox Bypass mode**.

### 2. High-Performance Mobile PWA & Service Workers
The B2C application implements a robust Progressive Web Application (PWA) cache policy, utilising a custom service worker (`sw.js`) and localized `localStorage` keys for lightning-fast offline operations, ensuring zero performance friction on standard iOS and Android device heights.

### 3. Strict Verbatim Module Syntax Typing
The entire TypeScript codebase enforces strict rules:
- `noImplicitAny: true` - prevents compiler bypasses.
- `strictNullChecks: true` - catches null-pointer runtime errors.
- Separate type-only imports using `import type` separate from standard components, keeping production JS bundles highly optimized and lightweight.
