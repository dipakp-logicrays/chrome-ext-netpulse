# Code Standards

## Style Guide
Modern vanilla JavaScript (ES2020+) with ESLint + Prettier defaults. No framework-specific conventions.

## Linting
ESLint + Prettier are the expected tooling. Until `package.json` is added, treat the rules below as the manual checklist.

```bash
# Check for issues (once ESLint is configured)
npx eslint .

# Auto-fix issues
npx eslint . --fix

# Format with Prettier
npx prettier --write .
```

## Formatting
- 2-space indentation
- Single quotes for strings (except to avoid escaping)
- Semicolons required
- Trailing commas in multi-line literals
- Max line length: 100 chars (soft)

## Pre-commit Checks
- Run linter before commits
- Manually load the unpacked extension and smoke-test both features
- No `console.log` left in shipped code — use `console.warn` / `console.error` only for genuine error paths

## Naming Conventions
- Classes / Constructors: `PascalCase`
- Functions and methods: `camelCase`
- Variables: `camelCase`
- Constants (module-level immutable): `SCREAMING_SNAKE_CASE`
- DOM element IDs and CSS classes: `kebab-case`
- Files: `kebab-case.js` (e.g., `speed-test.js`, `ip-lookup.js`)
- Test files: `{name}.test.js`

## Code Structure Rules
- Wrap `popup.js` logic in an IIFE (`(function () { 'use strict'; ... })()`) to avoid polluting the global scope — matches the reference project's pattern.
- Group DOM references at the top of their module/section.
- Separate concerns: IP lookup logic, speed-test logic, and DOM glue should each be identifiable blocks (or separate files if the code grows).
- No inline event handlers in HTML — attach via `addEventListener` in JS.
- No `eval`, no `new Function`, no `innerHTML` with user-sourced or network-sourced data (use `textContent` instead).

## Security Rules
- Content Security Policy: rely on MV3 defaults; never relax CSP to allow remote scripts.
- All network requests go to known public endpoints declared in `host_permissions` (or use `<all_urls>` only if truly necessary — prefer explicit hosts).
- Do not log user IPs or speed-test results to external services.
- Sanitize anything rendered from a network response before inserting into the DOM.

## Documentation Standards
- Default to no comments. Add a short comment only when the **why** is non-obvious (hidden constraint, workaround, subtle invariant).
- Do not comment what the code does — names should carry that.
- Do not reference PRs, issue numbers, or "added for X" in code comments.
