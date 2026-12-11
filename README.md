# AreoLog

A modern, UX-first flight operations platform for general aviation flight schools worldwide.

> This is a public showcase repository presenting AreoLog's product vision, architecture direction, and engineering progress. Application source code and operational configurations are maintained in a private repository.

## Why AreoLog

General aviation flight schools around the world still struggle with slow legacy software, disconnected spreadsheets, and paper flight logs. Many existing platforms also trap school records inside closed clouds.

AreoLog is built around three core principles:

1. **Industry-leading UI/UX and speed** — every workflow for students, instructors, dispatchers, school owners, and aircraft owners is designed for minimal clicks and instant responsiveness.
2. **True data ownership (Zero Lock-in)** — schools own their operational, dispatch, and accounting data. Encrypted local backups to the school's own storage are a built-in architectural pillar: customers pay for speed, convenience, and student/owner experience, never because their data is held hostage.
3. **Purpose-built clients for each role**:
   - **Management (Desktop & Web)** — a native Rust/Tauri v2 desktop workspace (Windows, macOS, Linux) and web app for school owners, administrators, dispatchers, and accountants overseeing fleet airworthiness, scheduling, training progress, compliance, and billing.
   - **Portal (Mobile PWA)** — an installable, app-first mobile and tablet experience (iOS & Android) for students, pilots, instructors, and individual aircraft owners on the flight line.

## Interface Preview

<p align="center">
  <img src="assets/screenshots/01-desktop-today-dark.png" alt="AreoLog Desktop — School Operations Today (Dark Mode)" width="100%" />
</p>
<p align="center">
  <em>AreoLog Desktop (Rust / Tauri v2) — School Operations Today in frameless dark mode.</em>
</p>

### Management Console (Desktop)

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/02-desktop-schedule-light.png" alt="Flight Schedule and Bookings (Light Mode)" width="100%" /><br />
      <sub><strong>Flight Schedule &amp; Dispatch</strong> — conflict-aware booking &amp; light mode</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/03-desktop-fleet-aircraft.png" alt="Aircraft Details — SP-AWA" width="100%" /><br />
      <sub><strong>Fleet &amp; Airworthiness</strong> — Hobbs/Tach tracking, defects &amp; maintenance</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/04-desktop-settings.png" alt="Unified Floating Settings" width="100%" /><br />
      <sub><strong>Unified Settings</strong> — account, Passkeys, appearance &amp; school controls</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/05-desktop-encrypted-vault.png" alt="Zero-Trust Encrypted Backup Vault" width="100%" /><br />
      <sub><strong>Zero-Trust Encrypted Vault</strong> — local X25519 + Argon2id + AES-256-GCM backups</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="assets/screenshots/06-desktop-type-to-confirm.png" alt="Level-2 Type-to-Confirm Protection" width="84%" /><br />
  <sub><strong>Safety Guardrails</strong> — Level-2 Type-to-Confirm protection before archiving active fleet aircraft</sub>
</p>

### Flight Portal (Mobile PWA)

<table>
  <tr>
    <td width="33.3%" align="center">
      <img src="assets/screenshots/07-portal-today-light.png" alt="Portal Today — Next Flight and Readiness" width="100%" /><br />
      <sub><strong>Today</strong> — Next Flight &amp; readiness checks</sub>
    </td>
    <td width="33.3%" align="center">
      <img src="assets/screenshots/08-portal-schedule-dark.png" alt="Portal Flight Schedule (Dark Mode)" width="100%" /><br />
      <sub><strong>Schedule</strong> — mobile dark mode &amp; requests</sub>
    </td>
    <td width="33.3%" align="center">
      <img src="assets/screenshots/09-portal-logbook-light.png" alt="Portal Digital Logbook" width="100%" /><br />
      <sub><strong>Digital Logbook</strong> — verified hours &amp; CSV export</sub>
    </td>
  </tr>
</table>

## Implemented Capabilities

- **Native Desktop Client & Unified Settings:** Frameless Rust / Tauri v2 desktop app (Linux, Windows, macOS) with a single floating settings workspace, synchronized light/dark themes, automatic OS locale detection across 26 European languages, and `Cmd+K` quick navigation.
- **Zero-Trust Encrypted Local Backups:** Pure-Rust backup vault (`X25519 + Argon2id + HKDF-SHA256 + AES-256-GCM`) that encrypts school snapshots in memory before touching disk (`vault.areobak`) using the school public key, with offline restoration via an 18-word recovery phrase and SHA-256 verification.
- **Identity, Passkeys & Role Boundaries:** Two-step email-first sign-in, WebAuthn Passkeys (Touch ID, Face ID, and platform authenticators), multi-organization membership, and strict isolation between office management, platform operations, and flight-line portal access.
- **Fleet & Airworthiness:** Aircraft register, Hobbs/Tach hour tracking, serviceability statuses, defect reporting, maintenance tracking, scoped visibility for individual aircraft owners, and two-level Type-to-Confirm safety guardrails on destructive actions.
- **Scheduling & Dispatch:** Day/week slot planning, availability blocks, conflict prevention, flight dispatch, check-out, and completion workflows with operational readiness checks across aircraft, instructors, and students.
- **Training & Digital Logbook:** Structured training programs, lesson and flight-hour recording, instructor sign-off, student progress tracking, and a personal digital logbook with CSV export.
- **School Billing, Compliance & Reports:** Participant account balances, rate cards, invoicing workflows, pilot medical/license expiration alerts, audit logs, and operational reporting.
- **App-First Cross-Platform PWA:** Installable Progressive Web App with device-aware installation guidance across iOS, iPadOS, Android phones, and Android tablets.

## Technology & Engineering Highlights

AreoLog uses a pragmatic polyglot architecture: `.NET 10` for multi-tenant business domain logic, authorization, and identity, paired with `Rust` for lightweight native desktop delivery and Zero-Trust encrypted local backups.

- **Core Platform (Implemented):** C# / .NET 10, ASP.NET Core Web API, ASP.NET Core Identity, OpenIddict (OpenID Connect + PKCE), Blazor Web App, Blazor WebAssembly PWA, PostgreSQL 16, Entity Framework Core.
- **Native Desktop & Backup Layer (Implemented):** Rust + Tauri v2 cross-platform Management app (Windows, macOS, Linux) and pure-Rust Zero-Trust encrypted backup engine (`rustls`, `x25519-dalek`, `argon2`, `aes-gcm`, zero OpenSSL dependency).
- **Real-Time Telemetry (In Roadmap):** Rust telemetry ingestion worker for live ADS-B / FLARM aircraft tracking.
- **Security & Reliability Focus:** Strict multi-tenant data isolation, Zero-Data-Access platform control plane, concurrency conflict protection, strict Content Security Policy (zero inline scripts/styles), and cryptographic WebAuthn verification.

```mermaid
flowchart LR
    Staff["School Staff"] --> Management["Management<br/>Rust / Tauri v2 Desktop & Web"]
    Pilots["Students, Pilots,<br/>Instructors & Owners"] --> Portal["Flight Portal<br/>Installable Mobile PWA"]
    Management -->|"HTTPS / OIDC"| Core["Core API & Identity<br/>(.NET 10)"]
    Portal -->|"HTTPS / OIDC"| Core
    Core --> DB[("PostgreSQL 16")]
    Management -->|"X25519 + AES-256-GCM"| LocalBackup[("School Local Encrypted Vault")]
    Telemetry["Planned: Rust Telemetry<br/>(ADS-B / FLARM)"] -.-> Core
```
