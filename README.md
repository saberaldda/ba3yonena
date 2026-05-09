<p align="center">
  <img src="docs/logo.svg" alt="Himayemizde logo" height="80">
</p>

<h1 align="center">Himayemizde <span dir="rtl">(بأعيننا)</span></h1>

<p align="center">
  <strong>Charity and orphan sponsorship platform.</strong><br>
  A full-stack Laravel platform that connects donors and sponsors with vetted orphan cases — multi-step registration, sponsor portal, role-based admin, and a mobile API. Built trilingual from day one in Arabic, English, and Turkish.
</p>

<p align="center">
  <a href="https://orphans.denizfeneri.org/"><strong>🌐 Live → orphans.denizfeneri.org</strong></a>
</p>

<p align="center">
  <img src="docs/banner.svg" alt="Himayemizde — Orphan Sponsorship Platform" width="900">
</p>

---

## 💛 What it does

Himayemizde (بأعيننا — "in our eyes") is the operating system a charity uses to run an orphan-sponsorship program end-to-end:

- 🤝 **For donors and sponsors** — browse active programs and projects, search vetted cases, register as a sponsor, and manage ongoing sponsorships from a dedicated portal
- 📋 **For caseworkers** — register orphans through a guided multi-step form with built-in validation, family-member capture, and identity verification questions
- 🏛️ **For administrators** — review and approve registrations, manage roles and permissions, configure programs, and run reports across the full geographic hierarchy

The whole platform ships in three languages with full RTL support for Arabic.

## ✨ Features

### 🤝 Donor & sponsor frontend
- 📊 Dynamic home with live statistics (active cases, sponsored children, completed projects)
- 🗂️ Programs and projects browsing with detail pages
- 📝 Multi-step orphan registration with smart validation (national ID, date-of-birth, family-member capture)
- 🔐 Sponsor portal with login, sponsorship management, and dynamic CMS pages
- ✉️ Contact form routed to admin notifications
- 🌐 Locale switcher across Arabic, English, Turkish

### 🛠️ Admin panel
- 📊 Dashboard with live metrics and recent activity
- ✅ Full orphan registration review workflow (approve, reject, request edits)
- 📥 Per-row Excel and PDF export of registration records
- 🔐 Role and permission management (Spatie-style ACL on top of custom RoleDetail / RolePermission models)
- 🗺️ Geographic data CRUD: **Continents → Countries → Governorates → Cities → Districts**, with country phone codes
- 📝 Content management: Categories, Sub-categories, Programs, Projects, static Pages, Banners, FAQs
- 🌐 Dynamic translation manager — edit labels for all three locales without redeploying
- ⚙️ General settings, statistics tuning, admin notifications

### 📱 Mobile API
- 🔑 Laravel Passport OAuth2 authentication
- 🔔 Firebase Cloud Messaging push notifications via `kreait/laravel-firebase` and `apility/laravel-fcm`
- 🔌 Endpoints feeding a companion mobile sponsor app

## 🛠 Tech stack

**Backend** — PHP 8.1, Laravel 8, MySQL, Laravel Passport, Laravel Telescope, Livewire 2
**Frontend** — Blade, Bootstrap, jQuery, Yajra Datatables
**Media** — Intervention Image + Imagick for processing
**Exports** — Maatwebsite Excel, niklasravnsborg/laravel-pdf, PHPWord (DOCX templates for case files)
**Notifications** — Firebase Cloud Messaging (mobile push) + admin in-app notifications
**Internationalization** — Trilingual (AR / EN / TR), full RTL support, dynamic admin-managed translations

## 🟢 Status

Production. Maintained.

## 👨‍💻 About

Built and maintained by [@saberaldda](https://github.com/saberaldda).
For inquiries: saberaldda@gmail.com
