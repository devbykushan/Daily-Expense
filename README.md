# CampusSpend — Campus Daily Expense & Savings Analyzer PWA

A lightweight, offline-first Progressive Web App (PWA) designed for university/campus students to track daily expenses, monitor monthly budgets, calculate a **Daily Safe Limit**, and analyze spending habits.

## Features
- **Campus-Focused Categories:** Canteen / Meals, Bus / Train, Boarding / Hostel, Printout / Copy, Data / Reload, Stationery, Medical, Leisure, and Other.
- **Dashboard & Daily Safe Limit:** Live remaining balance, savings percentage progress bar, today's spend, status summary (`Healthy` / `Low Savings` / `Warning`), and automatic **Daily Safe Limit** (`Rs. X/day`) based on remaining days in the month.
- **Analytics Tab:**
  - Today's Income vs Expense vs Daily Net Savings
  - Safe daily limit vs average daily spending pace
  - Last 7 days spending bar chart
  - Category breakdown with an offline SVG donut chart and percentage bars (`This Month` / `Today` / `All Time`)
- **Backup & Restore:** Export and restore full data as **JSON**, plus **CSV / Excel** export.
- **100% Offline & Installable PWA:** Includes `manifest.json`, `service-worker.js`, app icons, and an in-app install prompt. All data stays private in browser `localStorage`.

## Tech Stack
- Vanilla HTML5, CSS3, JavaScript (Zero external dependencies)
- Browser `localStorage` for client-side persistence
- Web App Manifest & Service Worker for PWA installability and offline caching

## Deploy on GitHub Pages
1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set Source to **Deploy from a branch**, select `main` and `/ (root)`, then click **Save**.
4. Your live HTTPS PWA URL will be:
   `https://devbykushan.github.io/Daily-Expense-Savings-Tracker/`

## Embed in Blogger
1. Open `blogger-embed.html`.
2. Replace `https://devbykushan.github.io/Daily-Expense-Savings-Tracker/` with your GitHub Pages URL.
3. Paste the snippet into a new Blogger Page in **HTML view** and publish.
