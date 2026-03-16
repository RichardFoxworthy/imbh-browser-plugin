# CLAUDE.md

## Project Overview

Chrome Manifest V3 browser extension for comparing Australian home & contents and motor insurance quotes. Users create an encrypted profile once, then the extension automates form-filling across 15+ insurer websites and displays quotes in a side panel for comparison.

**No data leaves the browser.** All profile data is AES-256-GCM encrypted and stored locally in IndexedDB.

## Tech Stack

- **UI**: React 19, TypeScript (strict), Tailwind CSS 4
- **State**: Zustand
- **Storage**: IndexedDB (`idb` library) + Web Crypto API
- **Build**: Vite 7 with custom esbuild IIFE plugin for content scripts
- **Testing**: Vitest (globals mode)
- **Extension**: Chrome Manifest V3 (service worker, content scripts, side panel)

## Commands

```bash
npm run dev          # Vite build --watch (development)
npm run build        # tsc --noEmit && vite build (production)
npm test             # vitest run (all tests)
npm run test:watch   # vitest (watch mode)
npm run lint         # tsc --noEmit (type checking only)
```

**Loading the extension**: Build, then load `dist/` in `chrome://extensions` with Developer Mode enabled.

## Project Structure

```
src/
  adaptors/          # Crowdsourced JSON-based adaptor system (modern)
    seed/            # Seed data for initial adaptors
  adapters/          # Legacy static TypeScript adapters
    home/            # Home insurance adapters (budget-direct, nrma, aami, allianz, youi)
    motor/           # Motor insurance adapters (budget-direct, nrma, aami)
  background/        # MV3 service worker - orchestrates quote runs, routes messages
  content/           # Content scripts - form automation, field matching, DOM observation
  fingerprint/       # Anti-fingerprinting (UA rotation, header spoofing, navigator spoofing)
  popup/             # Extension popup UI (React) - profile forms, provider selection, progress
  sidepanel/         # Side panel UI (React) - quote comparison dashboard
  profile/           # Data models (UserProfile, HomeContentsProfile, MotorProfile)
  storage/           # Encryption (AES-GCM + PBKDF2) and IndexedDB persistence
  quoting/           # Quote orchestration - sequential tab management, fingerprint rotation
  comparison/        # Quote comparison components (under construction)
  shared/            # Utilities and reusable UI components (Button, Input, Select, etc.)
tests/
  unit/              # Unit tests (crypto, utils, transforms)
public/              # manifest.json, icons
scripts/             # Build scripts
```

## Architecture

### Dual Adaptor System

The project has two adaptor systems:

1. **Legacy adapters** (`src/adapters/`): Static TypeScript classes implementing `InsuranceAdapter`. Each adapter has hardcoded selectors for a specific provider.
2. **Crowdsourced adaptors** (`src/adaptors/`): JSON-based definitions that can be updated without code changes. Supports user contributions and self-healing via a central sync service.

Both are supported by the hybrid automation engine in `src/content/hybrid-automation-engine.ts`.

### Three Automation Modes

- **Auto**: Fully automated form filling from step definitions
- **Assist**: User navigates manually; system provides suggestions for each field
- **Discovery**: Records an unknown form journey for crowdsourced contribution

### Message Passing

The service worker (`src/background/service-worker.ts`) is the central orchestrator. It communicates with content scripts and the popup/sidepanel via Chrome's messaging API. Content scripts handle DOM interaction in the insurer's page context.

### Anti-Fingerprinting

Each quote run rotates identity:
- User agent pool rotation (`src/fingerprint/ua-pool.ts`)
- Declarative net request header rules (`src/fingerprint/header-rules.ts`)
- Navigator property spoofing via MAIN world script (`src/fingerprint/spoof-inject.ts`)
- Cookie/site data clearing between runs (`src/fingerprint/site-data.ts`)

## Code Conventions

- **TypeScript strict mode** - no implicit any, all types explicit
- **Path alias**: `@/*` maps to `./src/*`
- **File naming**: Components are PascalCase `.tsx`; utilities/services are kebab-case `.ts`
- **Components**: React functional components with hooks
- **Constants**: `SCREAMING_SNAKE_CASE`
- **Functions/variables**: `camelCase`
- **Interfaces/types**: `PascalCase`
- **No ESLint/Prettier** - type checking via `tsc --noEmit` is the only lint step
- **Feature-based directories** - code organized by domain, not by file type
- **Type definitions co-located** with their implementations (each module has its own `types.ts`)

## Key Data Models

Defined in `src/profile/types.ts`:

- `UserProfile`: Top-level encrypted profile (personal + home + motor)
- `PersonalDetails`: Name, DOB, contact, address history, claims
- `HomeContentsProfile`: Property type, construction, security, sum insured
- `MotorProfile`: Vehicle details, drivers, cover type, usage, excess
- `VehicleDetails`: Make, model, year, transmission, fuel, registration

Adaptor types in `src/adaptors/types.ts`:
- `AdaptorDefinition`: Provider, steps, extraction rules
- `StepContribution`: User feedback (verification, update, new_step, failure_report)
- `DiscoverySession`: Complete form journey recording

## Testing

Tests live in `tests/unit/`. Vitest runs in globals mode (no imports needed for `describe`/`it`/`expect`).

Current test coverage areas:
- `crypto.test.ts` - Encryption round-trip tests
- `utils.test.ts` - Utility function tests
- `transforms.test.ts` - Value transformation tests

Run a single test file: `npx vitest run tests/unit/crypto.test.ts`

## Extension Permissions

The manifest requests permissions for: `activeTab`, `tabs`, `storage`, `sidePanel`, `alarms`, `browsingData`, `cookies`, `declarativeNetRequest`. Host permissions cover 15+ Australian insurer domains.

## Important Notes

- Profile data is **never** sent to external servers; crowdsourced contributions only contain selectors and form structure (no PII)
- Content scripts run in both ISOLATED and MAIN worlds (fingerprint spoofing requires MAIN world access)
- The service worker must handle MV3 lifecycle constraints (can be terminated at any time)
- IndexedDB schema is at version 2 (includes crowdsourced data stores)
- Existing documentation: `README.md` (overview), `PLAN.md` (12-step roadmap), `CROWDSOURCED-ADAPTORS.md` (adaptor architecture)
