# Vivaldi

**Privacy first health app for women**

Vivaldi is a prototype for a mobile app that helps women track their menstrual cycles and manage their health history — all without sending personal data to the cloud.

🔗 **Live prototype:** https://79dcf181.vivaldi-a8w.pages.dev/

---

## Screenshots

<table>
  <tr>
    <td align="center"><img src="screenshots/health-tab.png" width="180"/><br/><sub>Health tab</sub></td>
    <td align="center"><img src="screenshots/log-health-record.png" width="180"/><br/><sub>Log health record</sub></td>
    <td align="center"><img src="screenshots/flows-tab.png" width="180"/><br/><sub>Flows tab</sub></td>
    <td align="center"><img src="screenshots/log-period.png" width="180"/><br/><sub>Log period</sub></td>
  </tr>
</table>

---

## What it does

**Health tab**
- Log and track health appointments and procedures by category (gynecological, lab work, preventive care, and custom)
- Timeline and category views
- Smart nudges when check-ups are due or overdue
- Categories include: pap smear, IUD, STI screening, hormone panel, iron/ferritin, mammogram, and more

**Flows tab**
- Menstrual cycle calendar with flow intensity color-coding
- Cycle prediction banner showing expected next period
- Last cycle day-by-day flow visualization
- Cycle stats (average length, average period duration, flow distribution)

**Settings**
- Appearance: light / dark / system mode, theme color
- Push notifications: period reminders, health appointment reminders
- Privacy & security: iCloud backup toggle, delete all data
- Feedback: bug reports and feature suggestions

---

## Privacy philosophy

- All data stored **locally on device** (Core Data / SwiftData)
- Optional encrypted iCloud backup — never shared with third parties
- No accounts, no tracking, no ads

---

## Prototype

The current prototype is a single-file HTML/CSS/JS mockup built for demo purposes. It simulates the full app experience including bottom sheet interactions, form flows, and navigation.

**Stack (prototype)**
- Vanilla HTML / CSS / JavaScript
- No frameworks or dependencies
- Hosted on Cloudflare Pages

**Planned stack (iOS app)**
- Swift / SwiftUI
- Core Data + CloudKit for optional iCloud sync
- Local-first, privacy-by-design architecture

---

## Status

🚧 Early prototype — feedback welcome.
