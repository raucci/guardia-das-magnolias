# Guardiã das Magnólias (Portfolio Demo)

A mobile-first Progressive Web App (PWA) originally built for shift tracking, weekly payroll/billing closeouts, and operational management for a private home-care team. This public repository hosts the **sanitized portfolio demo** running purely on client-side state.

**Live Demo:** https://guardia-das-magnolias.netlify.app

## Overview

- **Canonical App:** [guardia-app/index.html](guardia-app/index.html) (single-file HTML5 + Tailwind CSS + vanilla JavaScript SPA/PWA)
- **Hosting:** Static deployment on **Netlify**
- **Design:** Pure AMOLED dark theme (`#000000`) tailored for low eye strain during overnight shifts, large touch targets, and clear visual feedback.

## Core Capabilities

- **Caregiver Shift Clock-In / Clock-Out:** Profile + PIN login, active shift state tracking, and quick shift history.
- **Offline-Safe Local State:** Shift edits and deletions are persisted locally in `localStorage` with deterministic state reconciliation.
- **Manager Dashboard:** Week-by-week navigator, multi-day entry support, client billing vs. caregiver payout margin breakdown, JSON backup/export, and formatted WhatsApp summary export.

## Local Usage

Open `guardia-app/index.html` directly in a modern browser or serve `guardia-app/` statically (`npx serve guardia-app`).
