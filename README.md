<div align="center">

# 🏥 Clinic Management System

**One interface for bookings, patients, prescriptions, lab requests and clinic finances.**

[![React](https://img.shields.io/badge/React-19.2-61DAFB?style=for-the-badge&logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.2-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-2.11-764ABC?style=for-the-badge&logo=redux&logoColor=white)](https://redux-toolkit.js.org/)

<img src="https://skillicons.dev/icons?i=react,ts,vite,tailwind,redux,pnpm" alt="Tech stack icons" />

[**Live demo**](https://demo.3yadty.com) · [Features](#-features) · [Tech stack](#-tech-stack) · [Getting started](#-getting-started)

</div>

---

## 📑 Table of contents

- [About](#-about)
- [Features](#-features)
- [Tech stack](#-tech-stack)
- [Project structure](#-project-structure)
- [Getting started](#-getting-started)
- [Environment variables](#-environment-variables)
- [Scripts](#-scripts)
- [Author](#-author)

## 📖 About

Clinics often run bookings, patient records, prescriptions and accounting in separate tools or on paper. This front end puts them in one app with separate areas for clinic staff, doctors and patients.

> This repository is the front end only. It talks to a backend API set by `VITE_API_URL`, which is not part of this repo.

## ✨ Features

The code is organized by feature under `src/features/`.

| Area | What it covers |
| --- | --- |
| 🔐 **Authentication** | Login flow and protected routes |
| 📊 **Dashboard** | Bookings, clinics, doctors, employees, patients, prescriptions, daily summary, reports, settings |
| 💰 **Finance** | Transactions, treasuries, expenses and expense categories |
| 🩺 **Doctor area** | Doctor-facing screens |
| 🧑‍⚕️ **Patient area** | Overview, bookings, balances and profile |
| 🧪 **Clinical records** | Analysis (lab tests), scans, drugs and dosages |
| 🔔 **Notifications** | Real-time updates through Laravel Echo and Pusher |
| 🌐 **Landing page** | Public landing page and profile page |

Also included: Chart.js charts, printable pages (`react-to-print`), light and dark theme, toasts and dialogs.

## 🛠️ Tech stack

| Area | Tool | Version |
| --- | --- | --- |
| Framework | React | ^19.2 |
| Language | TypeScript | ~5.9 |
| Build tool | Vite | ^8 |
| Routing | React Router | ^7 |
| State | Redux Toolkit | ^2.11 |
| Server state | TanStack Query + Axios | ^5 / ^1.15 |
| Forms | React Hook Form + Zod | ^7.73 / ^3.25 |
| Styling | Tailwind CSS | ^4.2 |
| UI primitives | Radix UI, shadcn, Framer Motion | n/a |
| Charts | Chart.js + react-chartjs-2 | ^4.5 / ^5.3 |
| Realtime | Laravel Echo + Pusher JS | ^2.3 / ^8.5 |
| Tooling | ESLint 9, Prettier, React Compiler | n/a |

Versions are the ranges in `package.json`.

## 🗂️ Project structure

```text
src/
├── app/         # Router, protected routes, Redux store
├── features/    # auth, dashboard, doctor, patient, analysis, scans,
│                # drugs, dosages, notifications, profile, landing
├── pages/       # Error and Not Found pages
├── shared/      # Shared components, hooks and utilities
└── main.tsx
```

## 🚀 Getting started

**Prerequisites:** Node.js 20+, pnpm 8+, and a running backend API.

```bash
git clone https://github.com/M0stafa-Khaled/medical-system.git
cd medical-system
pnpm install
cp .env.example .env    # then fill in the values below
pnpm dev
```

## 🔧 Environment variables

| Variable | Purpose |
| --- | --- |
| `VITE_ENV` | Environment name (`development` by default) |
| `VITE_WEB_NAME` | App display name |
| `VITE_SLUG` | Clinic or tenant slug |
| `VITE_API_URL` | Base URL of the backend API |
| `VITE_ENCRYPT_SECRET_KEY` | Secret key used by the app for encryption |
| `VITE_PUSHER_APP_KEY` | Pusher app key for real-time notifications |
| `VITE_PUSHER_PORT` | Pusher port |
| `VITE_PUSHER_SCHEME` | Pusher scheme (`http` or `https`) |

## 📜 Scripts

| Command | What it does |
| --- | --- |
| `pnpm dev` | Start the Vite dev server |
| `pnpm build` | Type-check with `tsc -b` and build for production |
| `pnpm preview` | Preview the production build on port 5173 |
| `pnpm host` | Dev server exposed on the local network |
| `pnpm lint` | Run ESLint |

## 👤 Author

**Mostafa Khaled** · [@M0stafa-Khaled](https://github.com/M0stafa-Khaled)
