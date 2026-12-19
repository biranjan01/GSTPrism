<div align="center">

<img src="assets/logo.svg" alt="GSTPrism logo" width="88" height="88" />

# GSTPrism

### All-in-one GST billing, inventory & accounting for Indian businesses

Offline-first desktop app for shops, traders & distributors · Windows and macOS

[![Latest Release](https://img.shields.io/github/v/release/biranjan01/GSTPrism?style=for-the-badge&label=latest%20release&color=0B6B53)](https://github.com/biranjan01/GSTPrism/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/biranjan01/GSTPrism/total?style=for-the-badge&label=downloads&color=0A2A4A)](https://github.com/biranjan01/GSTPrism/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS-0B6B53?style=for-the-badge)](https://github.com/biranjan01/GSTPrism/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-0B6B53?style=for-the-badge)](LICENSE)

**[⬇️ Download for Windows](https://github.com/biranjan01/GSTPrism/releases/latest)** · **[⬇️ Download for macOS](https://github.com/biranjan01/GSTPrism/releases/latest)** · **[📦 All releases](https://github.com/biranjan01/GSTPrism/releases)**

</div>

<div align="center">

<img src="assets/screenshots/pos-dashboard.png" alt="The GSTPrism touch POS: a grid of stock items with prices on the left, the cart with cash, UPI, card and bank payment options on the right, and a live receipt preview at the bottom" width="780" />

</div>

## What it is

GSTPrism is a small Indian shop's billing counter, turned into software. Ring up a sale on the touch POS, print the GST invoice, and the stock has already moved. Purchases, godowns, manufacturing, ledgers and return reports live in the same window, so nobody has to reconcile five apps at closing time.

The app runs **on your own computer**. Unplug the internet and the shop keeps billing. Online, it updates itself and can back everything up to your own Google Drive.

> This repository hosts the **official installers and updates** for GSTPrism.

## Features

| Area | What you get |
|---|---|
| 🛒 **Sell** | Touch POS, GST invoices, quotations, sales returns, delivery challans |
| 🛍️ **Buy** | Purchase bills, purchase orders, purchase returns |
| 📦 **Inventory** | Items & stock, godowns, manufacturing (BOM), barcode label printing |
| 👥 **Parties** | Customers & suppliers with running balances and full history |
| 💰 **Accounts** | Ledger, payments, expenses, balance sheet & P&L |
| 🧾 **GST** | Return-ready reports, e-invoice and e-way bill data |
| 📊 **Insights** | Dashboard, reports, invoice delivery over SMS & WhatsApp |
| ⚙️ **Admin** | Users & roles, multi-company, tax & invoice settings, in-app support |
| ☁️ **Backup** | Optional Google Drive sync, online store |

## Install

### 🪟 Windows (10 / 11, 64-bit)

1. Download `GSTPrism-Setup-<version>-x64.exe` from the [latest release](https://github.com/biranjan01/GSTPrism/releases/latest).
2. Run it. SmartScreen will say *"Windows protected your PC"* — the installer is unsigned, so click **More info → Run anyway**.
3. Installs for your user account only (no admin prompt). Activate with your license key on first launch.

### 🍎 macOS (Apple Silicon, macOS 11+)

1. Download `GSTPrism-<version>-arm64.dmg` from the [latest release](https://github.com/biranjan01/GSTPrism/releases/latest).
2. Drag **GSTPrism** into your **Applications** folder.
3. First launch: **right-click → Open → Open** (Gatekeeper, same unsigned-app reason). Then activate.

## Updates happen by themselves

1. **8 seconds after launch** the app checks for a new version. Silent, and it fails quietly when you're offline.
2. The update downloads in the background with live progress in the banner.
3. The file is **checksum-verified** before anything is replaced.
4. One click on **“Restart & update”** — Windows installs silently, macOS swaps the app in about a second, and GSTPrism comes back on the new version.

Every installation gets updates, activated or not. You never need to come back here just to upgrade.

## Your data stays yours

- Billing lives in a **local database on your computer**. We never receive it.
- Cloud backup is optional and goes to **your own Google Drive** — your account, your file, restorable from the same Drive.
- The only routine server call is **license verification**, so subscriptions can be honoured.

## Requirements

| | Minimum |
|---|---|
| 🪟 Windows | 10 / 11, 64-bit (x64 or ARM64) |
| 🍎 macOS | 11 Big Sur or later, Apple Silicon (M1–M4) |
| 💾 Disk | ~300 MB free |
| 🌐 Internet | Activation, updates, optional backup — billing works offline |

## FAQ

<details>
<summary><b>Windows says “Windows protected your PC” — is it safe?</b></summary>

The installer is unsigned (no code-signing certificate yet), so SmartScreen warns on every unknown app. Click <b>More info → Run anyway</b>. Updates behave the same way.
</details>

<details>
<summary><b>macOS says the app “can’t be opened” — what do I do?</b></summary>

Right-click GSTPrism in Applications → <b>Open</b> → <b>Open</b>. Once only; afterwards it launches normally.
</details>

<details>
<summary><b>Do I need internet to bill?</b></summary>

No. Billing, reports and inventory are fully offline. The internet is used only for license activation, automatic updates and optional Google Drive backup.
</details>

<details>
<summary><b>Where is my data? Can you see it?</b></summary>

In a local database on your machine. We never receive your billing data. If you switch on backup, it goes to your own Google Drive and nowhere else.
</details>

<details>
<summary><b>No update banner appeared — what now?</b></summary>

Restart the app (the check runs 8 seconds after launch) while you're online. If there's still nothing, the [Releases page](https://github.com/biranjan01/GSTPrism/releases/latest) always has the newest installer.
</details>

<details>
<summary><b>Can my staff use it at the same time?</b></summary>

Yes — separate logins under <b>Users & Roles</b> with limited rights, and <b>Companies</b> if you run more than one business from the same install.
</details>

## Releases

Full history and release notes: **[github.com/biranjan01/GSTPrism/releases](https://github.com/biranjan01/GSTPrism/releases)**

| Version | Highlights |
|---|---|
| **0.1.6** | First update delivered fully in-app (macOS + Windows) |
| **0.1.5** | In-app updater baseline for macOS |
| **0.1.4** | Update-mechanism test release |
| **0.1.3** | First public release with auto-update |

## License

- **Repository content** (docs, release metadata) — [MIT](LICENSE).
- **The GSTPrism application** — proprietary, © MS RK Traders, see [LICENSE-APP.md](LICENSE-APP.md). Free to evaluate; a license key is required for continued use; no redistribution.

Third-party software used in the app, under their own licenses:

| Component | License |
|---|---|
| [Electron](https://github.com/electron/electron), [React](https://github.com/facebook/react), [Vite](https://github.com/vitejs/vite), [electron-updater](https://github.com/electron-userland/electron-builder), [jsBarcode](https://github.com/lindell/JsBarcode), [qrcode](https://github.com/soldair/node-qrcode) | MIT |
| [SQLite](https://www.sqlite.org/) via [sql.js](https://github.com/sql-js/sql.js) | Public Domain |
| [TypeScript](https://github.com/microsoft/TypeScript) | Apache-2.0 |

## Built by

GSTPrism is designed, built and maintained by **[@biranjan01](https://github.com/biranjan01)** — a product of **MS RK Traders**.

Bugs, feature requests, or anything that annoyed you at the counter: **[open an issue](https://github.com/biranjan01/GSTPrism/issues)**.

---

### 🎁 One year, on the house

If you're evaluating GSTPrism for your shop, ask me for a **1-year complimentary license** — every feature, every update, no cost for a year. Send the code phrase **“GSTPrism GitHub — 1-year complimentary”** with your name and email in an [issue](https://github.com/biranjan01/GSTPrism/issues) or a [GitHub DM](https://github.com/biranjan01), and I'll activate it and help you get set up.

---

<div align="center">

**GSTPrism** · © MS RK Traders

[![GitHub](https://img.shields.io/badge/GitHub-@biranjan01-181717?style=flat-square&logo=github)](https://github.com/biranjan01)

</div>
