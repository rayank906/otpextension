# Gmail Verification Autofill — MVP Plan

## Goal
Build a personal-use Chrome extension that offers a user-confirmed email verification autofill experience. Start with Gmail authorization and a mock verification website using synthetic codes. Keep all processing local, with no hosted backend, database, analytics, or third-party AI services.

## Scope and boundaries
- Chrome desktop, Manifest V3, one Gmail account.
- User initiates each action from the extension popup; no continuous inbox monitoring or automatic submission.
- Develop Gmail connectivity using ordinary, non-authentication test emails. Develop and validate autofill using synthetic codes on a local test page, independently of Gmail connectivity.
- Do not implement automatic retrieval or extraction of live authentication secrets, or transfer live email verification codes into arbitrary websites. For real verification, use the provider's existing trusted verification flow or manually enter the code.
- No Gmail DOM scraping, credential collection, remote storage, or broad website access.

## Stack
- TypeScript, React, Vite, npm
- Chrome Manifest V3 and Chrome Identity API
- Gmail REST API for authorized connectivity checks
- Vitest (+ jsdom) for unit tests; manual Chrome testing for extension integration

## Key decisions
- OAuth: `chrome.identity.getAuthToken` with a Chrome Extension OAuth client. Client ID and manifest `key` (public key, for a stable dev ID) are read from `.env.local` and injected at build time. Nothing secret is committed.
- Gmail: scope `https://www.googleapis.com/auth/gmail.metadata` only. Connectivity check = `GET gmail/v1/users/me/profile` (email address + message count). No message listing or bodies.
- Permissions: `identity`, `activeTab`, `scripting`. No `host_permissions` (Gmail API supports CORS with a Bearer token; confirm during manual testing).
- Test origin: fixture pages served at `http://localhost:5174`, the only fill-eligible origin (constant in `src/shared/config.ts`).
- No new runtime dependencies. Runtime validation uses hand-written type guards. Only new dev dependency: `jsdom`.

## Architecture
- Background service worker (`src/background/index.ts`): the single trusted orchestrator. Owns tokens, Gmail calls, origin checks and scan/fill injection. Stateless across restarts; connection status comes from non-interactive `getAuthToken`. Tokens are never stored or logged.
- Popup (`src/popup/*`): displays state and sends requests. Never receives tokens; responses carry status and profile summary only.
- Content script (`src/content/index.ts`): built as a self-contained IIFE. Injected on demand via `chrome.scripting.executeScript({ target: { tabId, documentIds: [id] }, files: [...] })`. Top frame only; rechecks `location.origin` and `window === window.top` before acting. No inbox access.
- Shared messages (`src/shared/messages.ts`): discriminated union + `isRequest`/`isResponse` guards. Handlers return `Result<T> = { ok: true, data } | { ok: false, error: { code, message } }`.
  Error codes: `NOT_CONNECTED`, `CONSENT_DENIED`, `AUTH_EXPIRED`, `OFFLINE`, `API_ERROR`, `OAUTH_NOT_CONFIGURED`, `WRONG_ORIGIN`, `STALE_TAB`, `NO_MATCH`, `AMBIGUOUS`, `INVALID_MESSAGE`.

### Autofill flow
1. User opens the popup (grants `activeTab`); popup sends `SCAN_ACTIVE_TAB`.
2. Worker checks `tab.url` against the test origin, injects the content script and receives a layout result (`single`, `multi`, `none`, `ambiguous`), plus `documentId` and a `scanId`.
3. Popup shows a preview: layout, field count and the fixture code to be used.
4. User clicks Fill; popup sends `FILL_SYNTHETIC { scanId, fixtureId }`. The worker resolves the code from `src/fixtures/synthetic.ts` (messages never carry arbitrary codes), then rechecks tab ID, origin and `documentId`. A navigated document fails the target and returns `STALE_TAB`.
5. Content script rescans and fills only if the match is identical to the earlier scan. It sets values via the native value setter and dispatches `input`/`change` events. It never submits.

### Form matching (`src/utils/form.ts`)
- Single field: `autocomplete="one-time-code"`, or numeric `inputmode` with `maxlength` 4–8, or name/id/label hints (code, otp, verification).
- Multiple fields: 4–8 adjacent `maxlength=1` inputs in the same container.
- More than one candidate group returns `ambiguous`. Hidden, disabled and read-only fields are ignored. Ordinary forms (email, password, phone, search) must return `none`.

### Build
- `vite.config.ts`: multi-entry build for `popup/index.html` and `background/index.ts` with fixed output names; worker declared as `"type": "module"`.
- `vite.content.config.ts`: `content.js` as an IIFE, `emptyOutDir: false`.
- Inline Vite plugin turns `public/manifest.json` into `dist/manifest.json`, injecting `oauth2.client_id` and `key` from env. If the client ID is missing, the build still succeeds and the popup shows "OAuth not configured".
- `vite.fixtures.config.ts`: serves `fixtures/` on port 5174 with `single.html`, `multi.html`, `negative.html`, `ambiguous.html` (separate pages, so switching between them is a real navigation).

## Repository structure
```
src/
  background/index.ts
  popup/App.tsx
  popup/index.html
  popup/main.tsx
  content/index.ts
  services/auth.ts
  services/gmail.ts
  shared/config.ts
  shared/messages.ts
  shared/types.ts
  fixtures/synthetic.ts
  utils/form.ts
public/manifest.json
fixtures/{single,multi,negative,ambiguous}.html
tests/
vite.config.ts
vite.content.config.ts
vite.fixtures.config.ts
.env.example
.gitignore
README.md
PLAN.md
```

## Phase 1 — Extension foundation
- [ ] T1. Remove scaffold demo assets and root `index.html`; add `typecheck` and `test` scripts, `jsdom`, Vitest config and `.env.example` (`VITE_OAUTH_CLIENT_ID`, `EXTENSION_KEY`).
- [ ] T2. Build pipeline: both Vite configs, manifest plugin, minimal-permission manifest. Verify `dist/` layout matches the manifest.
- [ ] T3. Shared types, `Result`/error codes and message guards, with unit tests.
- [ ] T4. Minimal popup and worker `PING` round trip. (Owner loads the unpacked extension.)

Acceptance: `npm run build` succeeds; the unpacked extension loads without errors; popup and worker communicate.

## Phase 2 — OAuth and connectivity
- [ ] T5. `src/services/auth.ts`: connect (interactive), status (non-interactive), disconnect (revoke + `removeCachedAuthToken`), error-code mapping. Tests use a fake `chrome.identity`.
- [ ] T6. `src/services/gmail.ts`: `getProfile` with one retry on 401 (drop cached token, fetch a new one), plus offline and API error mapping. Tests mock `fetch`.
- [ ] T7. Popup connect, disconnect, test-connectivity and status UI. (Owner configures OAuth and manually tests consent, cancellation and revocation.)

Acceptance: user can connect and disconnect; the profile connectivity check succeeds; cancellation and failures produce useful UI errors.

## Phase 3 — Mock verification form and autofill
- [ ] T8. Fixture pages on `localhost:5174` and synthetic codes in `src/fixtures/synthetic.ts`.
- [ ] T9. Form matching and fill utilities, with jsdom tests for every fixture layout including negative and ambiguous.
- [ ] T10. Content script IIFE plus worker scan/fill handlers with origin, frame, `documentId` and `scanId` guards; unit tests for the guard logic.
- [ ] T11. Popup scan preview and explicit Fill button. (Owner manually tests wrong origin, navigation after scan, tab switching and a non-localhost site.)

Acceptance: approved synthetic codes populate supported local forms; cancel, wrong origin, stale tab and ambiguous input cases do not fill anything.

## Phase 4 — UI and tests
- [ ] T12. Loading, disconnected, success and error states throughout the popup.
- [ ] T13. Audit manifest permissions and build output; confirm no tokens, mailbox contents or secrets appear in logs, `dist/` or `chrome.storage`. Minimal README: build, test, load and configure the OAuth client ID.

## Commands / definition of done
`npm run dev` (watch builds + fixtures server), `npm run build`, `npm run test`, `npm run typecheck`, `npm run lint`, `npm run fixtures`. All must pass before marking the MVP complete.

## Working instructions
Implement one phase at a time. Read PLAN.md before editing, keep the manifest and build outputs in sync, and update checkboxes only after verification. Do not invent credentials or claim that manual Chrome/Cloud tests have passed. Google Cloud setup, OAuth client registration, test-user configuration, Chrome installation and consent are exclusively owner responsibilities. Do not perform or automate these tasks. Implement application-side OAuth integration with a configurable client ID; ask the owner for the ID only when needed for manual integration testing. Continue independent implementation and mock tests when credentials are unavailable. Keep the scope local and avoid adding a backend or dependencies without a concrete need. Use synthetic fixtures for all verification-code tests. Do not create additional documentation or elaborate README sections.
