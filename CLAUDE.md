# NetPulse

A lightweight Chrome Extension (Manifest V3) that shows the user's public IPv4 + IPv6 addresses and runs an internet speed test (ping, download, upload) from the toolbar popup.

## Tech Stack

- **Language**: Vanilla JavaScript (ES2020+)
- **Framework**: Chrome Extension Manifest V3
- **Markup / Styling**: HTML5, CSS3
- **Testing**: None by default — manual via "Load unpacked". Vitest if/when unit tests are warranted.
- **Linting**: ESLint + Prettier (configure when `package.json` is added)

## Core Principles

- Zero runtime dependencies — no frameworks, no bundlers.
- Privacy-first — never log, store, or transmit the user's IP or speed-test results beyond what the endpoints require.
- Minimum permissions — declare only the hosts the features actually hit.
- Resilient — handle offline, IPv6-unavailable networks, and blocked endpoints gracefully.
- Progressive rendering — render the popup shell immediately; network values appear as they arrive.

## Project Structure

```
netpulse/
├── manifest.json   # MV3 manifest
├── popup.html      # Popup UI
├── popup.css       # Styling
├── popup.js        # IIFE-wrapped popup logic
└── icons/          # 16/48/128 PNG icons
```

Feature logic may split into `src/ip-lookup.js` and `src/speed-test.js` as the codebase grows — loaded via `<script type="module">`, not a bundler.

## Commands

```bash
# Load the extension
# 1. Open chrome://extensions
# 2. Enable Developer mode
# 3. Click "Load unpacked" → select this directory

# Lint (once ESLint is configured)
npx eslint .

# Format
npx prettier --write .
```

## Key Rules

- Wrap `popup.js` in an IIFE with `'use strict'`.
- Never set `innerHTML` from network data — use `textContent`.
- No inline event handlers in HTML — use `addEventListener`.
- Prefer explicit hosts in `manifest.json` `host_permissions` over `<all_urls>`.
- Disable buttons while their async operation runs (no concurrent speed tests).
- Use `AbortController` for cancellable fetches.
- No `console.log` in shipped code — `console.warn` / `console.error` only.
- 2-space indent, single quotes, semicolons, trailing commas, ~100 char lines.
- File naming: `kebab-case.js`. Classes `PascalCase`, functions/vars `camelCase`, constants `SCREAMING_SNAKE_CASE`.
- Default to no code comments — only add when the **why** is non-obvious.

## Detailed Configuration

Project configuration files are in `.claude/`:
- `project-overview.md` - Project identity and philosophy
- `architecture.md` - Technical patterns, feature decisions, directory structure
- `testing.md` - Manual test plan + Vitest setup if added later
- `code-standards.md` - Coding conventions and security rules
- `pipeline.md` - Workflow agents
