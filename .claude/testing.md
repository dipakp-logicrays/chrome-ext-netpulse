# Testing Configuration

## Test Framework
None by default. The extension is small enough that primary validation is manual via Chrome's "Load unpacked" flow. If unit tests become warranted (e.g., for speed-test math or IP parsing helpers), add **Vitest** — it runs in Node, needs no bundler, and pairs well with vanilla JS modules.

## TDD Methodology (when tests are added)

Each task follows strict Red → Green → Refactor:

1. Write failing test for one requirement
2. Write minimum code to pass
3. Refactor while tests stay green
4. Repeat for next requirement
5. Commit when task complete

## Manual Test Plan

Until automated tests exist, every change must be verified by:

1. Open `chrome://extensions`
2. Enable **Developer mode**
3. Click **Load unpacked** → select the project root
4. Click the NetPulse toolbar icon to open the popup
5. Verify both features:
   - **My IP**: IPv4 and IPv6 both populate (or IPv6 shows a clear "unavailable" message on IPv4-only networks)
   - **Speed Test**: Ping, download, and upload all complete; cancel/restart works
6. Test edge cases: offline mode, slow network (throttle via DevTools), rapid repeated clicks
7. Check the DevTools console (right-click popup → Inspect) for errors/warnings

## Commands (if Vitest is added later)
```bash
# Run all tests (parallel by default in Vitest)
npm test

# Run in watch mode
npm test -- --watch

# Run a specific test file
npm test -- path/to/file.test.js

# Run with coverage
npm test -- --coverage
```

## Parallel Execution
Vitest runs tests in parallel by default. Use `--no-file-parallelism` only when debugging a flaky test.

## Test File Locations (if added)
- Unit tests: co-located as `*.test.js` next to the module under test, OR in a `tests/` directory mirroring source layout
- No integration tests planned — Chrome extension APIs are better exercised manually

## Coverage Requirements (if tests are added)
- Target: **70%** for pure logic (IP formatting, speed-test calculations)
- DOM interaction code in `popup.js` is low-value to unit-test — prefer manual verification
- New pure-logic modules must ship with tests

## Test Naming Convention
- Test files: `{moduleName}.test.js`
- Test descriptions: `describe('moduleName', () => { it('does something specific', ...) })`
