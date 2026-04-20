# Architecture

## Directory Structure

```
netpulse/
├── manifest.json       # Chrome Extension manifest (v3)
├── popup.html          # Popup UI structure (tabbed: IP | Speed Test | Settings)
├── popup.css           # Styling — reuses the time-to-decimal-calculator design system
├── popup.js            # Popup entry point — wires UI to feature modules
├── README.md           # User-facing documentation
├── icons/
│   ├── icon16.png      # Toolbar icon
│   ├── icon48.png      # Extensions page icon
│   └── icon128.png     # Chrome Web Store icon
└── .claude/            # Claude Code configuration (not shipped)
```

If the codebase grows, feature logic may split into:
- `src/ip-lookup.js` — IPv4 + IPv6 + IP info (ISP, city, region, country)
- `src/speed-test.js` — ping / jitter / download / upload measurement + gauge animation
- `src/ui.js` — shared DOM helpers (tabs, toasts, formatters)

Use `<script type="module">` in `popup.html`; do not introduce a bundler.

## Design System

Match the look and feel of `/var/www/html/chrome-extensions/time-to-decimal-calculator`:

- **CSS custom properties** for all colors, radii, shadows, transitions
- **Gradient header** (`--color-primary-start` → `--color-primary-end`, currently `#667eea` → `#764ba2`)
- **Light + Dark themes** via `[data-theme="dark"]` attribute on `<html>`
- **Card-based surfaces** with `--radius: 12px` and layered shadows
- **Inline SVG icons** (no icon fonts, no image sprites) — 2-stroke, rounded linecap/linejoin, `currentColor`
- **Typography**: system font stack — `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif`
- **Popup width**: 400px (same as reference) — verify both features fit; grow only if necessary
- **Settings panel** opened from gear icon in header, matching reference pattern

The `icons/` directory follows the same ImageMagick generation pattern documented in the reference project's README. Design a clear NetPulse-branded icon: suggested concept is a **stylized pulse/heartbeat waveform over a globe or network node** on the same `#667eea` rounded-square background, so the two extensions feel like a family.

## Patterns Used

- **IIFE / module isolation** — popup logic wrapped, nothing leaks to `window`
- **Feature modules** — IP lookup and speed test are self-contained with clear entry functions
- **Progressive rendering** — popup shell renders instantly; values stream in as they resolve
- **Tabbed UI** — one tab per feature, same tab-switching pattern as the reference calculator's mode tabs
- **No state manager** — `document.getElementById` + local variables; no Redux/Zustand
- **AbortController everywhere** — every `fetch` is cancellable; closing a tab or restarting a test aborts in-flight requests

## Feature: What is My IP

### Data to display
- **IPv4 address** (or "Not detected" if unreachable)
- **IPv6 address** (or "Not detected" — common on IPv4-only networks)
- **IP Information** (shown for the primary address):
  - ISP / Organization
  - City
  - Region / State
  - Country (+ flag emoji)
  - Additional useful fields to display: **Timezone**, **Postal / ZIP**, **Latitude/Longitude** (with a small "Open in Maps" link), **Reverse DNS / Hostname**, **ASN**, **Proxy/VPN detected** (boolean), **Mobile connection** (boolean)

### Implementation notes
- **Two parallel fetches** to discover both address families independently:
  - `https://api4.ipify.org?format=json` → IPv4
  - `https://api6.ipify.org?format=json` → IPv6
- **IP info lookup** — one request to a geolocation API using the IPv4 address. Candidates: `ipapi.co`, `ip-api.com` (free tier, HTTP-only on free plan — check), `ipwho.is`. Pick one with HTTPS, generous free quota, and CORS enabled for browser-origin requests. Final choice belongs in the implementation plan.
- **Copy-to-clipboard** on each address (small icon button) — use `navigator.clipboard.writeText`
- **Refresh button** to re-run the lookup
- **Graceful degradation** — if IPv6 fetch fails, show "Not detected" not an error. If geolocation API is blocked, show the addresses anyway.
- **Privacy note** visible in UI: "Lookups go to {api-name}. NetPulse does not store your IP."

### Permissions
Declare the chosen hosts in `manifest.json` `host_permissions`. Do not use `<all_urls>`.

## Feature: Internet Speed Test

### Metrics to display
- **Download speed** (Mbps) — primary number, largest
- **Upload speed** (Mbps)
- **Ping / latency** (ms) — round-trip time
- **Jitter** (ms) — variance across ping samples
- **Packet loss** (%) — if the endpoint supports it
- **Server** — name + location of the test server
- **Your ISP** — pulled from the IP info feature (share the cache)
- **Connection type** — IPv4 / IPv6 / dual-stack used for the test
- **Timestamp** — when the test ran
- **Test duration** — total seconds elapsed

### Animated UI
- **Semi-circular gauge** (SVG) mimicking the reference screenshot: arc from 0 → 100+ Mbps, animated needle/fill, live-updating number in the center
- **Phase indicator** below the gauge: "Testing ping…" → "Testing download…" → "Testing upload…" → "Complete"
- **Phase icons**: down-arrow for download, up-arrow for upload, wave/bolt for ping (inline SVG, `currentColor`)
- **Summary cards** at the bottom (mirroring the screenshot): download / upload / ping tiles that populate as each phase completes
- **Cancel button** — aborts in-flight fetches via `AbortController`, resets UI
- **Re-test button** after completion

### Implementation notes
- **Endpoint choice:** recommended **Cloudflare speed test endpoints** (`speed.cloudflare.com/__down?bytes=N`, `speed.cloudflare.com/__up`). Reasons: HTTPS, global anycast, generous size limits, CORS-friendly, no API key.
- **Ping**: 5–10 small HEAD requests, take median; jitter = stddev of samples
- **Download**: fetch increasing sizes (e.g., 1 MB, 10 MB, 25 MB) until either the target duration (~10s) is reached or the user cancels. Compute Mbps = `(bytesTransferred * 8) / (seconds * 1_000_000)`.
- **Upload**: POST random blobs of increasing size, same time-bounded approach
- **Avoid concurrent tests** — disable "Run test" button while running
- **Show live Mbps** during the download/upload phase (update at ~10 Hz) for the gauge animation
- **Persist last 5 results** in `chrome.storage.local` (opt-in via settings) — nice-to-have, not MVP

### Permissions
Declare speed-test host(s) in `manifest.json` `host_permissions`.

## Settings Panel (shared)

Gear icon in header opens a panel like the reference. Include:
- **Theme**: light / dark / system
- **Units**: Mbps vs MB/s (speed test)
- **Save history**: on/off (speed test results)
- **IP info provider**: dropdown (advanced)
- **Show IPv6 when not available**: on/off (compact mode)

## Conventions

- One feature per file (once split)
- DOM IDs in HTML match variable names in JS
- All static user-visible strings live in the DOM (HTML)
- Dynamic strings set via `textContent`, never `innerHTML` (XSS safety — geolocation API responses are network-sourced)

## Key Integrations (finalized)

- IPv4 echo: `api4.ipify.org`
- IPv6 echo: `api6.ipify.org`
- IP info: **`ipapi.co`** (HTTPS, JSON, CORS-friendly, free tier)
- Speed test: **Cloudflare `speed.cloudflare.com`** (`__down`, `__up`, `meta`) — HTTPS, anycast, no API key
- Chrome `storage.local` — for theme setting (MVP); result history deferred to v1.1

## MVP Scope (v1.0)

**My IP tab**
- IPv4 + IPv6 addresses (parallel fetch) with "Not detected" fallback
- IP info (via ipapi.co): ISP, City, Region, Country
- Copy-to-clipboard on each address
- Refresh button

**Speed Test tab**
- All available Cloudflare metrics: ping, jitter, download, upload, server name + location, connection type (IPv4/IPv6), timestamp, test duration
- Animated semi-circular SVG gauge with live-updating number
- Phase indicator and summary tiles filling in progressively
- Cancel button (AbortController)
- Re-test button

**Shared**
- Tabbed UI (My IP / Speed Test)
- Light/Dark theme toggle via settings panel
- 400px popup width, design system matches `time-to-decimal-calculator`

## v1.1 Bucket (deferred)

- Extra IP fields: timezone, ASN, reverse DNS, VPN/proxy/mobile flags, lat/long "Open in Maps", country flag emoji
- Extra speed-test fields: packet loss, grade badge ("Streaming / 4K ready"), share-result clipboard
- Speed-test history (last 5 runs in `chrome.storage.local`)
- System theme mode, units toggle (Mbps/MB/s), IP info provider dropdown
- Right-click context menu, keyboard shortcut, toolbar badge with live latency
- Export history as JSON/CSV
