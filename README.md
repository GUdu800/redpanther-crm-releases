# Red Panther Business WhatsApp CRM — Official Android App Releases

Official signed Android `.apk` releases for **Red Panther Business WhatsApp CRM** (`https://wp.redpanther.in`), distributed via GitHub Global CDN for maximum download speed and zero web-server load.

> **Source Code Notice**: This repository is dedicated **strictly to compiled Android binary releases and OTA version metadata**. Application source code is maintained privately.

---

## Latest Release — v4.0.5 (Build 63)

| Field | Value |
| :--- | :--- |
| **App Name** | Red Panther Business WhatsApp CRM |
| **Version** | `v4.0.5` (Build `63`) |
| **Direct CDN Download** | [Download RedPanther-CRM.apk](https://github.com/GUdu800/redpanther-crm-releases/releases/latest/download/RedPanther-CRM.apk) |
| **Versioned Download** | [v4.0.5/RedPanther-CRM.apk](https://github.com/GUdu800/redpanther-crm-releases/releases/download/v4.0.5/RedPanther-CRM.apk) |
| **Edge Redirect Link** | `https://wp.redpanther.in/downloads/RedPanther-CRM.apk` *(Cloudflare 302 -> GitHub CDN)* |
| **File Size** | `62,376,693 bytes` (~59.49 MiB) |
| **Released On** | `2026-11-30` (`00:32 IST`) |
| **Android Requirement** | Android `8.0` (API 26) or higher |
| **SHA-256 Checksum** | `048b6a7aeb698a28087d840f22b4fbd99a98d14486905d9613b952ed9ba34a33` |

---

## What's Inside Red Panther CRM v4.0.5

- **7-Day Free Trial & Hard Subscription Lockout**: Seamless onboarding with an automatic 7-day trial, offline-hardened lockout detection, and a dedicated renewal screen on plan/trial expiry (`HTTP 402` flow).
- **Daily & Monthly AI Quotas**: Transparent workspace AI token and request usage tracking across all CRM & Copilot tools.
- **Upgraded Mobile CRM AI Copilot (`v4.0.4+`)**: Owner Assistant separates interactive **Copilot Chat** from the automated **AI Learning Feed**, rendering rich interactive cards for **Learning Updates** (Global vs Client-Only scope badges + source chat jump), **Meta Ads Summary**, **CRM Leads Pipeline**, **Due Tasks KPIs**, **Memory Confirmations**, and **Smart Follow-Up Radar**.
- **WhatsApp Cloud API & Coexistence Inbox**: Real-time bidirectional messaging with media preview/download, voice notes, quoted replies, clickable bare domain links (`Suta.in`, `amazon.co.in`), locked/archived chat folders, and push alerts.
- **5-Layer AI Memory (`M1–M5`) & Multi-Tenant Isolation**: Context-aware AI assistant with strict tenant data isolation, AI Copilot smart drafting, Pre-24h Follow-Up nudges, Client Brief resolution, and Admin-Only **AI Memory Studio**.
- **Dedicated Android Caller ID Sync**: Scoped local Android Account (`in.redpanther.wpcrm.account`) for CRM contacts without mixing personal Google Contacts.
- **SHA-256 Verified In-App OTA Updater**: Automatically checks `/downloads/version.json` and verifies integrity before installing updates.

---

## Release History

| Version | Build | Released On | Size | SHA-256 | Highlights |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [`v4.0.5`](https://github.com/GUdu800/redpanther-crm-releases/releases/tag/v4.0.5) | `63` | `2026-11-30` | `62,376,693 B` | `048b6a7aeb698a28087d840f22b4fbd99a98d14486905d9613b952ed9ba34a33` | 7-Day Free Trial, hard post-trial Android lockout (`HTTP 402`), daily/monthly AI quotas |
| [`v4.0.4`](https://github.com/GUdu800/redpanther-crm-releases/releases/tag/v4.0.4) | `62` | `2026-11-29` | `62,360,221 B` | `784fe0a4b940fcf27b92b70b586c281fc02fb9037c597cafd7aa7326a07d0a91` | Mobile CRM AI Copilot cards, Learning Feed filter, multi-tenant AI bubble badges |
| [`v4.0.3`](https://github.com/GUdu800/redpanther-crm-releases/releases/tag/v4.0.3) | `61` | `2026-11-19` | `62,015,993 B` | `7c40f2863064c207e7341d1774ac99ef789748b26c4b8079379f4cbe809eb2cb` | Clickable bare domain links, GitHub CDN + Cloudflare Edge OTA distribution |

---

## Verify APK Integrity (Optional)

Before installing, verify that your downloaded `RedPanther-CRM.apk` (`v4.0.5` Build `63`) matches the official SHA-256 checksum:

- **Windows (PowerShell)**:
  ```powershell
  Get-FileHash .\RedPanther-CRM.apk -Algorithm SHA256
  ```
- **macOS / Linux / Android Termux**:
  ```bash
  sha256sum RedPanther-CRM.apk
  ```
Expected hash (`v4.0.5`):
```text
048b6a7aeb698a28087d840f22b4fbd99a98d14486905d9613b952ed9ba34a33
```

---

## Support & Platform Links

- **CRM Web Portal**: https://wp.redpanther.in
- **Official Website**: https://redpanther.in
- **Support Email**: `support@redpanther.in`
- **All Releases**: [GitHub Releases](https://github.com/GUdu800/redpanther-crm-releases/releases)
