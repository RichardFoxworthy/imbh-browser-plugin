# CLAUDE.md

## Project Overview

Chrome Manifest V3 browser extension for comparing home & contents and motor insurance quotes across Australian providers. Users fill one profile form; the extension automates quote retrieval from multiple insurers via content scripts that interact with provider websites.

**Key principle**: The user remains the principal actor — the extension uses their browser session, IP, and cookies. All data stays AES-256-GCM encrypted on the user's device via IndexedDB.

## Tech Stack

- **Runtime**: TypeScript 5.9, React 19, Chrome Extension APIs (Manifest V3)
- **Build**: Vite 7.3 with custom content script IIFE bundling plugin
- **Styling**: Tailwind CSS 4.2 (via `@tailwindcss/vite`)
- **State**: React useState/useEffect (Zustand planned but not yet integrated)
- **Storage**: IndexedDB via `idb` 8.0, Web Crypto API (AES-256-GCM + PBKDF2)
- **Testing**: Vitest 4.0
- **Type checking**: `tsc --noEmit` (no ESLint or Prettier configured)

## Commands

```bash
npm run dev        # Vite watch mode (builds to dist/)
npm run build      # TypeScript check + full production build
npm run test       # Run Vitest tests
npm run test:watch # Vitest in watch mode
npm run lint       # TypeScript type checking only (tsc --noEmit)
```

## Project Structure

```
src/
├── popup/          # Extension popup UI (React, 400x500px)
│   ├── Popup.tsx           # Main container, multi-view state machine
│   ├── ProfileForm.tsx     # Multi-step profile wizard
│   ├── PersonalDetailsForm.tsx
│   ├── HomeContentsForm.tsx
│   ├── MotorForm.tsx
│   ├── ProviderSelector.tsx
│   ├── QuoteProgress.tsx
│   ├── Settings.tsx
│   ├── Onboarding.tsx
│   ├── UnlockPrompt.tsx
│   └── AddInsurer.tsx
├── sidepanel/      # Persistent comparison dashboard
│   ├── SidePanel.tsx       # Main container (idle/progress/results views)
│   ├── ProgressView.tsx
│   ├── ResultsView.tsx
│   └── AdapterProgressCard.tsx
├── background/     # Service worker — central message hub
│   └── service-worker.ts   # Tab management, quote orchestration, message relay
├── content/        # Content scripts injected into insurer sites
│   ├── content-script.ts          # Entry point, message listener
│   ├── hybrid-automation-engine.ts # JSON adaptor automation (auto + assist)
│   ├── automation-engine.ts        # Legacy adapter automation
│   ├── discovery-engine.ts         # Zero-knowledge form discovery
│   ├── field-matcher.ts            # Selector + label-based field detection
│   ├── page-navigator.ts           # Button detection & clicking
│   ├── dom-observer.ts             # MutationObserver wrapper
│   ├── discovery-overlay.ts        # UI overlay for guided discovery
│   ├── assist-overlay.ts           # Manual intervention prompts
│   └── interaction-recorder.ts     # Capture field discovery data
├── adapters/       # Legacy TypeScript adapters (deprecated, still used)
│   ├── base-adapter.ts     # Abstract base class
│   ├── types.ts             # InsuranceAdapter interface
│   ├── adapter-registry.ts  # Registry of all legacy adapters
│   ├── health-monitor.ts    # Adapter health checking
│   ├── home/                # Home & Contents: budget-direct, nrma, aami, allianz, youi
│   └── motor/               # Motor: budget-direct, nrma, aami
├── adaptors/       # New crowdsourced JSON-based system (replaces adapters/)
│   ├── types.ts             # AdaptorDefinition, StepContribution types
│   ├── adaptor-runtime.ts   # Load & hydrate JSON adaptors
│   ├── adaptor-sync.ts      # Sync with central API
│   ├── adaptor-cache.ts     # Local IndexedDB caching
│   ├── skeleton-factory.ts  # Generate zero-knowledge skeletons
│   ├── transforms.ts        # Data transformation utilities
│   └── seed/                # Bundled fallback JSON adaptors
├── storage/        # Encrypted local storage layer
│   ├── db.ts                # IndexedDB schema (profiles, quotes, settings, etc.)
│   ├── crypto.ts            # AES-GCM encrypt/decrypt with PBKDF2
│   └── profile-store.ts     # Encrypted profile CRUD
├── quoting/        # Quote orchestration
│   ├── quote-runner.ts      # Sequential multi-adapter execution
│   ├── quote-store.ts       # Persist results to IndexedDB
│   └── types.ts             # QuoteRun, QuoteRunItem, QuoteRunStatus
├── profile/        # User profile data models
│   └── types.ts             # UserProfile, PersonalDetails, Address, etc.
├── fingerprint/    # Anti-detection / fingerprint spoofing
│   ├── ua-pool.ts           # User agent rotation
│   ├── spoof-inject.ts      # Navigator property spoofing (IIFE, MAIN world)
│   ├── fingerprint-relay.ts # Communication bridge (IIFE)
│   ├── header-rules.ts      # Request header modification
│   └── site-data.ts         # Clear cookies/localStorage per domain
├── comparison/     # Quote display & filtering components
│   ├── ComparisonTable.tsx  # Sortable/filterable table + CSV/JSON export
│   ├── QuoteCard.tsx
│   └── FilterControls.tsx
└── shared/         # Shared utilities & UI components
    ├── constants.ts         # Australian states, property types, cover types
    ├── utils.ts             # resolvePath, setPath, normaliseLabel, fuzzyMatch
    ├── status-config.ts     # Status display config
    └── ui/                  # Reusable components: Button, Input, Select, etc.

api/                # Separate Express.js backend for adaptor sync (PostgreSQL)
public/             # Static assets: manifest.json, icons (16/32/48/128px)
tests/              # Unit tests (Vitest)
scripts/            # Utility scripts (selector discovery)
```

## Architecture

### Extension Components

1. **Popup** — Profile creation, provider selection, quote initiation
2. **Service Worker** (`background/service-worker.ts`) — Central hub: orchestrates quote runs, manages tabs, relays messages between popup/sidepanel and content scripts
3. **Content Scripts** — Injected into insurer websites to fill forms and extract quotes
4. **Side Panel** — Persistent dashboard showing live progress and final comparison results

### Dual Adapter System

- **Legacy adapters** (`src/adapters/`): Hand-coded TypeScript classes per insurer, one adapter per provider per product type. Being deprecated.
- **Crowdsourced adaptors** (`src/adaptors/`): JSON-based definitions that can be bootstrapped via zero-knowledge discovery and improved through user contributions. This is the future system.

See `CROWDSOURCED-ADAPTORS.md` for the full crowdsourced system design.

### Data Flow

```
User Profile → Service Worker → Opens Tab → Content Script fills form
                                          → Content Script extracts quote
                                          → Service Worker collects result
                                          → Side Panel displays comparison
```

### Storage Schema (IndexedDB)

Stores: `profiles`, `quotes`, `settings`, `adapterHealth`, `adaptorCache`, `pendingContributions`, `selectorHealth`

All profile data is encrypted at rest with AES-256-GCM. The passphrase never leaves the device.

## Key Conventions

### TypeScript

- Strict mode enabled; all code must pass `tsc --noEmit`
- Path alias: `@/*` maps to `./src/*`
- Target: ES2020, Module: ESNext, bundler module resolution
- `.ts` extensions allowed in imports

### Content Scripts

- Content scripts are built as IIFE bundles (not ES modules) via the custom Vite plugin in `vite.config.ts`
- Three content scripts with different injection points:
  - `content.js` — `document_idle`, ISOLATED world
  - `fingerprint-relay.js` — `document_start`, ISOLATED world
  - `fingerprint-spoof.js` — `document_start`, MAIN world
- Content scripts communicate with the service worker via `chrome.runtime.sendMessage` / `chrome.runtime.onMessage`

### React Components

- Popup and SidePanel each have their own React root (`main.tsx` entry points)
- Shared UI components live in `src/shared/ui/` (Button, Input, Select, Checkbox, Card, Stepper)
- Styling uses Tailwind utility classes exclusively

### Naming

- `adapters/` (legacy, TypeScript) vs `adaptors/` (new, JSON-based) — note the spelling difference is intentional to distinguish the two systems
- Profile types use camelCase for fields, matching the TypeScript interfaces in `src/profile/types.ts`

### Security

- Never store plaintext PII — all profile data must go through `src/storage/crypto.ts`
- No external network calls with user data — quotes are fetched by the user's own browser
- Fingerprint spoofing is used to avoid bot detection on insurer sites

## Testing

Tests live in `tests/` and use Vitest with global test utilities. Run with `npm run test`.

Current test coverage:
- `tests/unit/utils.test.ts` — Utility functions (resolvePath, normaliseLabel, fuzzyMatch)
- `tests/unit/crypto.test.ts` — Encryption round-trip
- `tests/unit/transforms.test.ts` — Data transformations

## Additional Documentation

- `README.md` — High-level overview, architecture, privacy guarantees
- `PLAN.md` — Detailed 12-phase implementation roadmap with data models
- `CROWDSOURCED-ADAPTORS.md` — Crowdsourced adaptor system design (discovery, maturity levels, contribution workflow)
