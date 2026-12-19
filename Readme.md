# MoneyWise 3D — Indian Student Money Suite (INR)

A zero-backend, single-file financial literacy web application in INR (`₹`) built for the **Ignite AI Buildathon (IAIB 2026 — BUILD: Financial Literacy)** track. The live submission entry point is `index.html`, running entirely in the browser with integer-paise arithmetic, `localStorage` persistence, and offline-safe fallbacks—with no login, no server, and no tracking.

## Features (F1–F6 & Modules)

* **Overview**
  * 3D Passbook hero showing wallet balance, rolling cash-runway estimate, payment-mode breakdown (`UPI`, `Cash`, `Card`), and effective balance when open Udhaar IOUs exist
  * Up to 3 savings goals with priority allocation, SVG progress rings, and daily pace targets
  * One-tap Quick-Log presets (`Chai ₹20`, `Xerox ₹30`, `Auto ₹40`, `Canteen ₹60`) with Undo
  * Safe Daily Spend & budget cap (`monthly` or `rolling 7-day`) with 80% / 100% progress ticks
  * Smart Alerts for budget thresholds, goals, and negative wallet balance
* **Splits & Bills**
  * Udhaar / Split-IOU tracker (*Who Owes Me* and *Whom I Owe*) separate from expense totals, with settlement and Undo
  * Recurring bills checklist (defaults for Mess/Tiffin, Bus Pass, and Mobile Recharge) with one-tap **Log Paid** in the bill's category and payment mode
* **Challenges**
  * Spend Round-Up spare change (`₹10`, `₹50`, `₹100` steps)
  * Allowance Skim (`0%`, `5%`, `10%`, `15%`) on Allowance / Gift income
  * No-Spend Streak Quest verified against the ledger
  * Impulse Cool-Off ("Bank the Skip") and local "Beat a Friend" target
  * 30-Tile Gullak ladder (`₹10`–`₹300`) with milestone confetti at 10, 20, and 30 tiles
* **Analytics & Ledger**
  * Monthly report card metrics (current month spend, MoM delta, peak spending weekday)
  * Chart.js `4.6.3` 30-day category doughnut and 7-day income/spent bar charts (hidden cleanly when offline)
  * Search, type/mode/category/date filters, inline edit, two-step delete with Undo, and print/PDF report support

## Architecture & Invariants

| Area | Details |
| --- | --- |
| Storage | `moneywise.v1` (state v4), `moneywise.v1.corrupt` (quarantine copy), `moneywise.theme` |
| Arithmetic | Integer paise (`MAX_PAISE = 999999999`), Indian rupee formatting, single-source `gullakPaise(i)` |
| Portability | CSV export, sanitized JSON backup/import, deterministic sample data, cross-tab `storage` sync |
| Accessibility | Light/Dark glass themes, `prefers-reduced-motion`, `aria-live` toasts, `n` (add) and `/` (search) shortcuts |

## Quick Start & Hosting

1. Open `index.html` directly in a browser (or serve the folder over HTTP).
2. Click **Try sample data** in the footer or press `n` to add entries.
3. For IAIB submission, keep `index.html` and `README.md` at the root of a **public** GitHub repository (`moneywise-3d-iaib`) and enable **GitHub Pages** so the live URL serves `index.html` without login.

## Disclosures & Safety

* **AI Tools Used:** Built with AI assistance from **Claude** and **Gemini** for drafting, UI/UX iteration, and code review; all logic was verified and can be explained independently.
* **Libraries & Fonts:** Uses Chart.js `4.6.3` (CDN with offline guard) and Google Fonts (`Bricolage Grotesque`, `Figtree`).
* **Scope:** Educational/demo use only—not financial, tax, or medical advice. Uses sample/fictional data with no secrets, API keys, or personal identifiers.