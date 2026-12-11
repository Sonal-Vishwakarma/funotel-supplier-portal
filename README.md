<div align="center">

# Funotel Supplier Portal

### Where hotels, venues and activity providers run their side of Funotel: services, bookings, check-ins, finance and reports

**Product owner:** SoftDef &nbsp;·&nbsp; **My role:** Full Stack Developer (frontend of the portal) &nbsp;·&nbsp; **Sep 2025 – Apr 2026**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Redux Toolkit](https://img.shields.io/badge/Redux%20Toolkit-764ABC?style=flat&logo=redux&logoColor=white)
![Material UI](https://img.shields.io/badge/Material%20UI-007FFF?style=flat&logo=mui&logoColor=white)
![AG Grid](https://img.shields.io/badge/AG%20Grid-0E2A47?style=flat)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)

</div>

> **Note:** The supplier portal is part of Funotel, a commercial product; its source code is private to SoftDef. This
> repository is a **project showcase**: what the portal does, what I built and how. It contains no company code.

---

## About the portal

[Funotel](https://github.com/Sonal-Vishwakarma/funotel-booking-platform) sells events, play, dining, hotels, villas and
activities from many suppliers. Each supplier needs one place to list what they offer, see who booked, check guests in and
track their money. The supplier portal is that place.

## What I built

Screens for **12+ modules** of the portal:

| Module | What a supplier can do |
|---|---|
| **Registration and sign-in** | Join Funotel as a supplier through a multi-step registration, and sign in |
| **Dashboard** | See bookings and service performance at a glance, with charts |
| **Services** | A service setup wizard: add and edit services, approval status, multiple languages, photo, reel and video-ad uploads |
| **Bookings and slots** | All bookings, add a booking, a bookings calendar, and time-slot booking operations |
| **Check-ins** | Check guests in and see all check-ins |
| **Finance** | Bank account set-up, bookings and settlements |
| **Reports** | Supplier reports |
| **Reviews** | Read and manage customer reviews |
| **Configuration** | Supplier, service and mobile app configuration |
| **Users** | Manage the supplier's team and user profiles |
| **Change logs** | See what changed and when |

**Also:**
- **11 shared React hooks and 2 keyboard hooks** that replaced duplicated logic in 15 files (about 110 lines removed) and added Escape and arrow-key support.
- **Fixed Next.js hydration (SSR/CSR) mismatches** across the app and moved hard-coded values into shared constants.
- **Rebuilt reusable components:** tables, modals, buttons, search and select, plus a responsive header and sidebar.
- **Faster APIs:** cut API response time by 20%.
- Large data tables with sorting, filtering and paging (AG Grid), forms with validation (React Hook Form) and charts (Chart.js).

## How it's built

- **Frontend:** Next.js (App Router), React, TypeScript, Redux Toolkit, Material UI, Tailwind CSS
- **Data and UI:** AG Grid, React Hook Form, Chart.js, Day.js, Framer Motion
- **Quality:** ESLint, Prettier

## My role

Full Stack Developer at SoftDef: built the portal screens above and the shared hooks, connected them to the Node.js / Express / MongoDB backend and
took them from design to production with the backend and product teams.

---

<div align="center">

**Sonal Vishwakarma** · Full Stack Developer · [LinkedIn](https://www.linkedin.com/in/sonal-vishwakarma-187274213/) · [GitHub](https://github.com/Sonal-Vishwakarma)

</div>
