<div align="center">

<img src="source/assets/icon/app_icon.png" width="96" alt="FixTrack logo">

# FixTrack

**Phone repair shop & POS management — Windows + Android, offline-first**

نظام متكامل لإدارة محلات صيانة وبيع الموبايلات: صيانة + كاشير + مخزون + تقارير + فروع

![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter)
![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20Android-informational)
![Tests](https://img.shields.io/badge/tests-suite%20included-informational)
![Version](https://img.shields.io/badge/version-1.0.4-blue)

</div>

<p align="center">
  <img src="source/test_visual/shots/dashboard_desktop.png" width="820" alt="Dashboard">
</p>

## What is it?

FixTrack replaces the generic cashier software that phone shops in Egypt run today. One app handles
the **repair workflow** (intake → stages → customer approval → delivery with warranty) **and** the
**shop counter** (accessories by barcode, new phones by IMEI, buying used phones, mobile-wallet and
recharge services), with reports for the owner.

The shop's Windows PC is the server: it runs a local HTTP server inside the desktop app, and every
Android phone in the shop connects to it over Wi-Fi. Everything keeps working without internet.
The cloud (Firebase free tier) is used only for the customer tracking page and for linking branches.

## Features

| Area | What it does |
|---|---|
| **Repairs** | Device intake with customer, fault, photos and PIN; stages (received → diagnosing → waiting approval → repairing → ready → delivered); parts per ticket; technician assignment & commissions; repair warranty and warranty returns |
| **Receipts & tracking** | Printed receipt (80/58 mm ESC/POS thermal printers or A4/PDF) with a QR code → customer tracks the repair online and approves the cost |
| **Messages** | WhatsApp (pre-filled `wa.me`, no ban risk) and automatic SMS from the shop's Android SIM; pickup reminders after 3/7/14/30 days |
| **POS / cashier** | Barcode scanning (USB scanner or phone camera), sales invoices & returns, customer credit & collection, cash drawer sessions with expenses and day close |
| **Phones** | New phones tracked per IMEI, used-phone purchase with national-ID photo and seller declaration, IMEI history check |
| **Wallets & services** | Vodafone Cash / InstaPay / recharge / bills with commission tracking and drawer effects |
| **Inventory & purchases** | Products, stock moves, suppliers, purchase invoices, barcode labels, **Excel/CSV import with column mapping** from the shop's old program |
| **Reports** | Owner dashboard, sales/repairs/profit reports with Excel and PDF export |
| **Branches** | Link branches through Firestore: day summaries, cross-branch stock lookup and transfers |
| **Users & security** | Roles (owner, reception, technician), audit log, PIN delivery, daily zip backups + restore |
| **Licensing** | Ed25519-signed offline activation codes, 14-day trial, device limit, clock-tamper check |

## Screenshots

| Repair intake | Repair details (phone, dark) | Cashier |
|---|---|---|
| ![Intake](source/test_visual/shots/intake_desktop.png) | ![Detail](source/test_visual/shots/detail_phone_dark.png) | ![POS](source/test_visual/shots/pos_desktop.png) |

| Reports | Wallets | Buying a used phone |
|---|---|---|
| ![Reports](source/test_visual/shots/reports_desktop.png) | ![Wallets](source/test_visual/shots/wallets_desktop.png) | ![Buy used](source/test_visual/shots/buy_used_desktop.png) |

<p align="center">
  <img src="source/test_visual/shots/dashboard_phone.png" width="240" alt="Phone dashboard">
  &nbsp;
  <img src="source/test_visual/shots/intake_phone.png" width="240" alt="Phone intake">
  &nbsp;
  <img src="source/test_visual/shots/pos_phone.png" width="240" alt="Phone POS">
</p>

## Architecture

```
            ┌───────────────────── Shop (LAN, works offline) ─────────────────────┐
            │                                                                     │
  Android ──┼──► Windows PC: FixTrack desktop app                                 │
  phones    │      ├─ Flutter UI                                                  │
  (Wi-Fi)   │      └─ shelf HTTP server (isolate) ── SQLite ── daily zip backups  │
            └───────────────┬─────────────────────────────────────────────────────┘
                            │ only when online
                            ▼
                Firebase (free Spark plan)
                ├─ Hosting: customer tracking page (QR) + user guide
                └─ Firestore: approvals, pickup booking, branch sync
```

- **Flutter 3.47** single codebase, **Riverpod 3** state management
- **shelf** server running in a background isolate, raw **sqlite3** with `user_version` migrations
- Own lightweight XLSX reader/writer and PDF export, ESC/POS printing
- Bundled fonts and assets (no runtime downloads) so it runs on old/low-end devices

## Project layout

```
source/                 the FixTrack app (Windows + Android)
  lib/src/server/       local API server, database, auth, licensing
  lib/src/features/     screens: tickets, pos, inventory, phones, services, reports, branches…
  firebase/             tracking page + Firestore rules
  installer/            Inno Setup script (Windows installer)
  test/                 72 server/API tests
  test_cloud/           live Firestore tests (branches)
  test_visual/          screenshot tests (images above)
license-maker/          owner-only tool that signs activation codes (needs the private key, not in this repo)
```

## Build & run

```bash
cd source
flutter pub get
flutter run -d windows        # desktop app (also the shop server)
flutter test                  # 72 tests
flutter build apk --release   # Android app
```

The Windows installer is built with `source/tool/build_release.ps1` (Inno Setup).
Signing keys (`android/key.properties`, keystore, `license-private.key`) are intentionally **not** in the repository.

---

## بالعربي

**FixTrack** برنامج لمحلات صيانة وبيع الموبايلات، شغال على **ويندوز وأندرويد**. بيغني المحل عن برنامج الكاشير القديم:

- **الصيانة:** استلام الجهاز، ومراحل الشغل، وموافقة العميل على التكلفة، والتسليم بالضمان، وعمولة الفني.
- **إيصال فيه QR:** العميل بيتابع جهازه من الموبايل، وبيوصله واتساب أو SMS أول ما الجهاز يجهز.
- **الكاشير:** بيع بالباركود، وموبايلات جديدة بالـIMEI، وشراء موبايلات مستعملة بصورة البطاقة، وفودافون كاش والشحن.
- **المخزون:** الموردين وفواتير الشراء، ونقل الأصناف من البرنامج القديم بملف Excel.
- **التقارير والفروع:** تقارير لصاحب المحل بتتصدر Excel أو PDF، وربط بين الفروع.

كمبيوتر المحل هو السيرفر، والموبايلات بتتصل بيه على نفس الواي فاي، فالبرنامج **شغال من غير إنترنت**.

## M.GH.AL Technology Ecosystem

**Part of the M.GH.AL Technology Ecosystem**  
Repository documentation and maintainer profile: **Mohammed Ghaleb Alaosimi**.

This ecosystem affiliation identifies the project's organizational context. It does not replace or override source-code authorship, copyright notices, upstream provenance, or third-party license obligations.

- [Portfolio](https://mghalaosimi-web.vercel.app)
- [GitHub](https://github.com/mghalaosimi-web)
- [LinkedIn](https://www.linkedin.com/in/mohammed-alaosimi-038155443/)
- [ORCID](https://orcid.org/0009-0000-6007-3170)
- [Credly](https://www.credly.com/users/mohammed-ghaleb-al-aosimi)
- [Instagram](https://www.instagram.com/q_v94/)
- [TikTok](https://www.tiktok.com/@m.gh.al.2006)

## Project lifecycle and evidence boundaries

**Owner-confirmed status: under active development.** FixTrack is being developed under a paid development arrangement, as confirmed by the project owner. This status does not mean that the product is complete or ready for general release.

The package manifest currently identifies the application as version `1.0.4+14` (`source/pubspec.yaml`). The README's feature descriptions summarize implemented code areas, but individual workflows, integrations, and deployment conditions must still be validated against the current build and target environment. The presence of a screen, API route, database table, or test file is not proof that every related scenario is production-ready.

The repository contains a Flutter application, local HTTP server, SQLite data layer, Firebase integration code, installer scripts, and automated tests. The load-test folder also contains dated test scripts and historical reports; those reports are repository-recorded results, not a new benchmark performed by this documentation update.

## Source provenance, rights, and third-party components

The Git history includes contributions under multiple author identities. The ecosystem attribution identifies the product's organizational context and the developer's role; it does not erase contributor history or establish exclusive ownership of every source file.

No root-level license grant is asserted by this README. Preserve existing copyright notices, dependency licenses, Firebase-related notices, fonts, icons, and other third-party assets. Do not add a new license or remove attribution without documented authorization. Product/brand ownership, contractual development rights, and source-code copyright are separate questions and must be assessed from the relevant agreements and source history.


## Technical research

- [Fourteen-axis technical and research study](docs/research/PROJECT_STUDY.md)
