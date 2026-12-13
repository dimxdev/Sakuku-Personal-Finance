**English** | [Bahasa Indonesia](README.id.md)

# SakuKu: Personal Finance App Prototype

SakuKu is a mobile-style personal finance app prototype for students and young professionals. It lets a user record income and expenses, set savings goals, review monthly reports, and manage reminders, all inside a clean and simple interface. The app is rendered inside a phone frame in the center of the screen, so it feels like a mobile app even when opened on a desktop browser.

It is a front-end prototype for a Human Computer Interaction course, with the focus on UI and UX design. There is no backend: login, registration, and all data are simulated in the browser, and the data starts from sample (seed) values and resets when the page is reloaded.

## Screenshots

<p align="center">
  <img src="docs/screenshots/sakuku-1.webp" width="100%" alt="SakuKu" />
</p>
<p align="center">
  <img src="docs/screenshots/sakuku-2.webp" width="49%" alt="SakuKu" />
</p>

## Features

- Splash screen, onboarding, login, and registration screens.
- Home dashboard with balance, income, expenses, and the main savings goal.
- Add income or expense with a numeric keypad and icon-based categories.
- Savings goals: create, edit, and delete.
- Reminders: create, edit, enable or disable, and delete.
- Transaction history with search and filters by type, date, and category.
- Monthly reports with charts for income versus expenses and a category breakdown.
- Payment methods (bank accounts and e-wallets): add, edit, and delete.
- Profile screens: edit profile, change password, privacy and data, help center, help and support, about the app.
- Light and dark mode, switched with one tap.
- Bilingual interface, Indonesian and English, switched instantly.

## Tech stack

- React 18 and TypeScript
- Vite 6
- Tailwind CSS 4 and shadcn/ui components (Radix UI)
- Motion for screen transitions
- Recharts for charts
- Sonner for toast notifications
- next-themes for the theme switch, Lucide for icons

## How it works

`src/app/App.tsx` keeps the current screen in state and renders the matching screen component, with animated transitions between them. There is no URL routing. `src/app/data/store.tsx` holds the transactions, savings goals, reminders, and user in React state, starting from seed data, and `src/app/data/i18n.tsx` holds the Indonesian and English text.

## Project structure

```
src/
  app/
    App.tsx             screen switching inside the phone frame
    components/         shared components (BottomNav, TransactionRow, ...)
      screens/          one file per screen
      ui/               shadcn/ui components
    data/               store.tsx (state and seed data), i18n.tsx (translations)
  styles/               Tailwind and theme styles
docs/screenshots/
```

## Getting started

Prerequisites: Node.js and npm (or pnpm).

```bash
npm install
npm run dev       # usually http://localhost:5173
npm run build     # production build
```

## Context

Course project for Human Computer Interaction, built by a team of three, with a focus on UI and UX design.

| Name | GitHub |
|---|---|
| Dimas | [@dimxdev](https://github.com/dimxdev) |
| Nabila | [@nabilaasn](https://github.com/nabilaasn) |
| Safril | [@fril08](https://github.com/fril08) |
