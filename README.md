<img src="docs/icon.png" width="96" align="left" alt="Expensio icon" />

# Expensio: Expense & Budget

Offline-first expense tracker and budget app for India. Live on Google Play.

[**Install on Google Play**](https://play.google.com/store/apps/details?id=com.krish.expensio) · Finance · 100+ downloads

<br clear="left" />

> **Source is private.** Expensio is a published app, so this repository holds
> the product documentation rather than the code. Everything below describes
> the shipped build.

## What it does

Most expense trackers require a sign-up and monetise the transaction history.
Expensio runs entirely on the phone. Spending data stays on the device unless
the user turns backup on themselves. No ads, no third-party trackers, and the
Play Store data safety section reports no data collected and none shared.

- Expenses, income and transfers, entered through a number pad
- Multiple accounts: cash, card, savings, UPI, or custom
- 20+ categories, all editable
- Monthly budgets with overspend alerts
- Donut charts, category breakdowns and daily flow, with a day by day view on any category
- Daily reminders and weekly insights
- Biometric and PIN lock
- Export to CSV, PDF, JSON and XLSX
- Optional Google cloud backup
- Dark, light and system themes
- Indian Rupee formatting, so ₹1,00,000 renders the way people here read it

## Screenshots

<p>
  <img src="docs/screen-1.png" width="200" alt="Expensio screenshot" />
  <img src="docs/screen-2.png" width="200" alt="Expensio screenshot" />
  <img src="docs/screen-3.png" width="200" alt="Expensio screenshot" />
  <img src="docs/screen-4.png" width="200" alt="Expensio screenshot" />
</p>
<p>
  <img src="docs/screen-5.png" width="200" alt="Expensio screenshot" />
  <img src="docs/screen-6.png" width="200" alt="Expensio screenshot" />
  <img src="docs/screen-7.png" width="200" alt="Expensio screenshot" />
</p>

## Stack

React Native, Expo, TypeScript.

## Permissions, and why each one exists

| Permission | Used for |
| --- | --- |
| Internet | Optional cloud backup only. The app works with it denied. |
| Biometric | App lock. |
| Notifications | Reminders the user enables. |

## What shipping it actually involved

Building the app was the part I had expected. The rest was not:

- Signed release builds, which behave differently from debug builds
- A privacy policy and terms pages, both required before the Play Store will accept a submission
- Store listing copy, which is a conversion problem rather than a writing one
- The review process, including the possibility of rejection

Released solo at 19.

## Roadmap

<!-- TODO Krish: replace these with what you are actually building next. -->

---

Built by [Krish Singh](https://www.linkedin.com/in/krish-appcreations). B.Tech, IIT Patna.
