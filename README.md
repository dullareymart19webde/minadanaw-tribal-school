# Mindanao Tribal School Inc. (MTSI) Portal

> **Preserving Heritage, Empowering the Future.**  
> An open-source school information website and role-based management portal built for **Mindanao Tribal School Inc. (MTSI)** in Bukidnon, Philippines.

---

## Overview

Mindanao Tribal School Inc. (MTSI) provides DepEd-recognized Indigenous Peoples Education (IPED) that integrates standard academic subjects with ancestral traditions, dialects, and community leadership.

This project provides a zero-licensing-cost web platform combining a **public institutional website** with **three role-based portals** (Admin, Faculty, and Student) powered by React, Vite, and Firebase.

---

## Features

### Public Website
- **Home, About & Programs** (`/`, `/about`, `/programs`) — School mission, founder's message, and core programs (IPED Core Curriculum, Living Traditions, Cultural Exchange, Youth Leadership).
- **Events & Contact** (`/events`, `/contact`) — Public announcements, upcoming school events, and contact information.
- **Authentication** (`/login`, `/register`) — Role-aware sign-in and student registration backed by Firebase Authentication and Firestore.

### Admin Portal (`/portal/admin`)
- **Dashboard & Stats** — Enrollment overview and school analytics.
- **Admissions & Master List** — Review student applications and manage courses/subjects (`masterlist`).
- **Students & Faculty Management** — Manage student profiles, faculty records, schedules, and academic clearance.
- **News & Events** — Publish public school news and calendar events.

### Faculty Portal (`/portal/faculty`)
- **Dashboard & Classes** — Overview of assigned classes and teaching schedules.
- **Advisory** — Advisory class tracking.
- **Gradebook & Resources** — Grade management and learning resource sharing.

### Student Portal (`/portal/student`)
- **Dashboard & Schedule** — Personalized student overview and class timetable.
- **Grades & Attendance** — View academic performance and attendance records.
- **Billing** — Tuition and fee status tracking.
- **News & LMS** — School updates and learning management modules.

---

## Tech Stack

- **Frontend:** React 19, Vite 8, React Router v7
- **Data & State:** TanStack React Query v5, React Context (`AuthContext`)
- **UI & Animation:** Framer Motion, Lucide React
- **Backend & Security:** Firebase Authentication, Cloud Firestore, Firestore Security Rules (`firestore.rules`)
- **Linting:** Oxlint

---

## Project Structure

```text
├── firestore.rules          # Role-based Firestore access control (admin / faculty / student)
├── index.html               # App entry HTML & MTSI metadata
├── package.json             # Dependencies and scripts
├── seed.js                  # Script to seed the default admin account in Firebase
└── src/
    ├── App.jsx              # Public and protected role-based routes
    ├── firebase.js          # Firebase app, Auth, and Firestore initialization
    ├── context/
    │   └── AuthContext.jsx  # Auth state listener & Firestore user role lookup
    ├── components/          # Shared UI components, Navbar, Hero, Footer, ProtectedRoute
    └── pages/
        ├── admin/           # Admin portal pages
        ├── faculty/         # Faculty portal pages
        ├── student/         # Student portal pages
        └── layouts/         # Role-specific dashboard layouts
```

---

## Getting Started

### Prerequisites
- Node.js (v18+ recommended)
- npm
- A Firebase project with **Authentication** (Email/Password) and **Cloud Firestore** enabled

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/dullareymart19webde/minadanaw-tribal-school.git
   cd minadanaw-tribal-school
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure Firebase**
   Update `src/firebase.js` with your own Firebase project configuration if deploying your own instance, and deploy `firestore.rules` to your Firestore database.

4. **Seed the default admin account (optional)**
   ```bash
   node seed.js
   ```
   > **Note:** `seed.js` creates a default administrator (`admin@mtsi.edu.ph`). Change the default credentials immediately before deploying to production.

5. **Run the development server**
   ```bash
   npm run dev
   ```

---

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server with HMR |
| `npm run build` | Build the production bundle into `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run Oxlint across the project |

---

## Roadmap

- Tighten Firestore security rules for per-student data isolation and faculty write permissions.
- Complete live Firestore integration across all Faculty and Student portal views.
- Add automated tests and environment-variable support (`import.meta.env`) for Firebase config.
- Optimize bundle size and offline resilience for low-bandwidth rural deployments.
