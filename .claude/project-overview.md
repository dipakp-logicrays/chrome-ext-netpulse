# Project Overview

## Project Name
NetPulse

## Description
A lightweight Chrome extension that provides two network utilities from the browser toolbar:
1. **What is My IP** — displays IPv4 + IPv6 addresses plus IP information (ISP, city, region, country, timezone, ASN, etc.) with copy-to-clipboard.
2. **Internet Speed Test** — animated semi-circular gauge measuring ping, jitter, download, and upload speeds, with server and ISP details.

Visual design follows the companion extension at `/var/www/html/chrome-extensions/time-to-decimal-calculator` (gradient header, card-based surfaces, light/dark themes, inline SVG icons, system font stack).

## Tech Stack
- Framework: Chrome Extension Manifest V3
- Language: Vanilla JavaScript (ES2020+)
- Markup: HTML5
- Styling: CSS3 (custom properties, flexbox, gradients)
- Build: None — plain static files loaded unpacked
- Key Dependencies: None (no external libraries; uses browser `fetch` API and public network endpoints)

## Project Type
Chrome browser extension (toolbar popup utility)

## Core Principles
- Zero dependencies — no frameworks, no bundlers, no npm runtime deps
- Privacy-first — do not log, store, or transmit user IP addresses or speed-test results beyond what the endpoints strictly require
- Instant feedback — popup should render structure immediately; network results appear as they arrive
- Resilient — gracefully handle offline state, blocked endpoints, and IPv6-unavailable networks
- Minimum permissions — request only what the two features strictly need

## Target Users
End users who want a quick way to check their public IP (IPv4 + IPv6) and run a speed test without visiting a website.
