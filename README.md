<div align="center">
  <img src="docs/screenshots/logo.png" alt="AutoWA Logo" width="96" height="96" />

  <h1>AutoWA</h1>
  <p><strong>Production-Grade WhatsApp Campaign Automation &amp; Delivery Management for Windows</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.10+" />
    <img src="https://img.shields.io/badge/UI-PySide6%20(Qt6)-41CD52?style=for-the-badge&logo=qt&logoColor=white" alt="PySide6 Qt6" />
    <img src="https://img.shields.io/badge/Automation-Selenium%204%20%2B%20CDP-43B02A?style=for-the-badge&logo=selenium&logoColor=white" alt="Selenium 4 + CDP" />
    <img src="https://img.shields.io/badge/Storage-SQLite%20WAL-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite WAL" />
    <img src="https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows" />
  </p>

  <p>
    <a href="#-visual-tour">Screenshots</a> •
    <a href="#-key-features">Key Features</a> •
    <a href="#-architecture">Architecture</a> •
    <a href="#-quick-start">Quick Start</a> •
    <a href="#-building-the-windows-executable">Build .exe</a>
  </p>
</div>

---

## Overview

**AutoWA** is a desktop application built with **Python**, **PySide6 (Qt6)**, **SQLite (WAL mode)**, and **Selenium 4** designed to plan, personalize, execute, monitor, and recover WhatsApp Web messaging campaigns reliably at scale.

Unlike fragile browser scripts, AutoWA uses a **transactional SQLite job queue**, **single-session locking**, **in-app SPA chat navigation**, **Chrome DevTools Protocol (CDP)** text injection for full emoji/Unicode fidelity, **visual delivery verification**, and **crash recovery** so campaigns can be paused, resumed, or retried without ever sending duplicate messages.

---

## 📸 Visual Tour

### Analytics Dashboard
Real-time overview of total contacts, confirmed deliveries, pending queues, failures, 14-day activity chart, and live audit stream.

![AutoWA Dashboard](docs/screenshots/dashboard.png)

### Campaign Builder & Excel Validation
Drag-and-drop `.xlsx`/`.xls` import (with or without header rows), reuse recipients from previous campaigns, automatic phone normalization & deduplication, dynamic `{Variable}` templates, and multi-image attachments with live WhatsApp preview.

![New Campaign Builder](docs/screenshots/new_campaign.png)

### Live Campaign Execution & Pacing Control
Real-time progress ring, per-contact status tracking, live editable min/max randomized intervals, instant cooperative cancellation, one-click retry for failed contacts, and direct campaign deletion.

![Campaign Execution](docs/screenshots/execution.png)

### History, Diagnostics & Controlled Retries
Full per-message audit history with search, status/date/campaign filters, failure stage diagnostics, Excel export, and duplicate-safe selective retries.

![History and Retries](docs/screenshots/history.png)

### Browser Session, Timeouts & System Settings
Isolated Chrome profile management (no QR re-scanning, zero interference with personal Chrome), Selenium Manager + Chrome for Testing fallback, configurable chat wait limits, default intervals, SQLite backups, and GitHub Releases auto-updater.

![Settings](docs/screenshots/settings.png)

---

## ✨ Key Features

### 🚀 High-Reliability WhatsApp Web Engine
- **In-App SPA Chat Navigation + URL Fallback:** Opens chats directly inside the active WhatsApp Web session without full page reloads, dramatically cutting CPU/RAM overhead and chat open times, with automatic fallback to `web.whatsapp.com/send?phone=...`.
- **Slow-PC Friendly Unlimited Chat Wait:** Waits until WhatsApp Web returns a definitive outcome (chat ready, confirmed invalid number, user cancellation, or browser closed)—eliminating timeout false positives on modest hardware. Optional finite timeout is configurable in Settings.
- **Automatic Prefix Fallback (`52` ↔ `521` / `54` ↔ `549`):** Automatically handles WhatsApp Web's legacy mobile prefix resolution so valid 10-digit Mexican numbers never fail unnecessarily.
- **CDP Unicode & Emoji Composer:** Uses Chrome DevTools Protocol (`Input.insertText`) for reliable multiline messages and full emoji support, with `send_keys` fallback.
- **Dual-Strategy Media Attachments:** Injects single or multiple images directly via synthetic `DataTransfer` clipboard paste events, with automatic fallback to the native file input selector, plus Pillow integrity and file-size validation.
- **Real Delivery Verification:** Confirms outgoing checkmarks and absence of pending clock icons before advancing to the next recipient.

### 🛡️ Anti-Duplicate Queue & Crash Recovery
- **Transactional SQLite (WAL Mode):** Every recipient is claimed and persisted as `in_progress` *before* interacting with the browser, and every attempt is logged to `send_attempts` with timestamps, error stage, and failed UI component.
- **Automatic Crash Recovery:** If the app closes unexpectedly mid-campaign, interrupted campaigns are marked `interrupted` and in-flight messages become `uncertain`—preventing blind duplicate resends on restart.
- **Consent / Opt-Out Enforcement:** Contacts marked as `opted_out` are automatically excluded both at campaign creation and right before dispatch.
- **Single-Session Browser Lock:** Prevents concurrent campaigns from colliding on the same WhatsApp Web session.

### ⏱️ Flexible & Live-Editable Pacing
- **Custom Intervals (1–600 s):** Configure fixed wait times or **randomized min/max ranges** per message with live countdown feedback (*"Next chat in X s…"*).
- **Live Adjustments:** Changing intervals while a campaign is running updates the active countdown immediately.
- **Instant Cooperative Cancellation:** Cancelling or deleting an active campaign aborts waits and browser polling in under a second without freezing the UI.

### 🧩 Resilient Selector & Driver Architecture
- **Zero Hardcoded XPaths:** All WhatsApp Web selectors are centralized in [selectors.py](app/automation/selectors.py) with multiple semantic fallback candidates and hot-overridable user overrides via `custom_selectors.json`.
- **Zero Manual ChromeDriver Maintenance:** Powered by **Selenium Manager** with automatic fallback to the official **Chrome for Testing** JSON feed and ZIP CRC integrity verification.
- **Built-in GitHub Releases Auto-Updater:** Checks releases on startup, verifies SHA-256 package digests, and updates the installation while preserving all user data outside the install directory.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    UI["PySide6 Desktop UI<br/>(Dashboard, Builder, Execution, History, Settings)"]
    Backend["AppBackend<br/>(Qt Signals & Orchestration)"]
    Worker["CampaignWorker / BrowserSessionWorker<br/>(Background QThread)"]
    Provider["WhatsAppWebProvider<br/>(SPA Nav + CDP + DataTransfer + Selectors)"]
    Chrome["Google Chrome<br/>(Isolated User Profile)"]
    DB[("SQLite WAL<br/>contacts, campaigns,<br/>campaign_messages, send_attempts")]

    UI <-->|"Commands & Signals"| Backend
    Backend -->|"Start / Pause / Cancel / Live Interval"| Worker
    Worker -->|"Acquire Lock & Dispatch"| Provider
    Provider <-->|"Selenium 4 + CDP"| Chrome
    Backend <-->|"Repositories"| DB
    Worker <-->|"Claim Pending / Record Outcome"| DB
```

### Project Structure

| Path | Responsibility |
| :--- | :--- |
| `app/automation/` | Chrome lifecycle (`browser.py`), semantic selector catalog (`selectors.py`), and WhatsApp Web automation (`whatsapp.py`) |
| `app/core/` | `AppBackend` facade coordinating repositories, workers, settings, and live Qt signals |
| `app/workers/` | Non-blocking `QThread` workers for campaign execution, session verification, and update checks |
| `app/database/` | SQLite WAL connection, automatic schema migrations (`migrations/`), crash recovery, and repositories |
| `app/domain/` | Enums, international/MX phone validation (`phone.py`), and dynamic `{Variable}` template engine (`template.py`) |
| `app/services/` | Excel `.xlsx`/`.xls` ingestion (`excel_service.py`), SQLite backup rotation, and GitHub Releases updater |
| `app/ui/` | Modular PySide6 pages, custom dark theme, responsive layouts (`AdaptiveRow`, `FlowRow`), charts, and tables |
| `tests/` | Automated unit and UI test suite (`pytest` + `pytest-qt`), including multi-resolution responsive layout checks |

---

## ⚡ Quick Start

### Prerequisites
- **Windows 10 / 11**
- **Python 3.10+**
- **Google Chrome** installed

### 1. Setup & Run in Development
```powershell
python -m venv .venv
.\.venv\Scripts\pip.exe install -r requirements.txt
.\.venv\Scripts\python.exe main.py
```

### 2. Run the Test Suite
```powershell
.\.venv\Scripts\pip.exe install -r requirements-dev.txt
.\.venv\Scripts\python.exe -m pytest -v
```

---

## 📦 Building the Windows Executable

AutoWA is packaged as a standalone Windows distribution using **PyInstaller** (`AutoWA.spec`), bundling Selenium Manager, SQLite migrations, and the multi-resolution application icon (`app/assets/AutoWA.ico`):

```powershell
.\.venv\Scripts\pyinstaller.exe --noconfirm --clean AutoWA.spec
```

The distributable folder is generated at:
```text
dist\AutoWA\AutoWA.exe
```

To package a release archive for GitHub Releases:
```powershell
Compress-Archive -Path dist\AutoWA -DestinationPath dist\AutoWA-v1.2.1-win64.zip -Force
```

---

## 🔒 Data Persistence & Privacy

All runtime data is stored outside the installation folder in `%LOCALAPPDATA%\AutoWA` so upgrades never touch user state:
- `mensaflow.db` — SQLite WAL database (contacts, campaigns, message queue, audit trail)
- `chrome-profile/` — Dedicated Chrome profile keeping your WhatsApp Web session isolated
- `settings.json` — User preferences
- `custom_selectors.json` — Optional runtime selector overrides
- `backups/` — Pre-migration and manual SQLite backups
- `logs/mensaflow.log` — Rotating diagnostic logs (5 MB × 3)

> **Responsible Use:** AutoWA is built for legitimate customer communication, reminders, and opt-in notifications. Always respect recipient consent and WhatsApp's Terms of Service.
