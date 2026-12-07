<div align="center">
  <img src="./client/public/CampusXChange_Logo.png" alt="CampXChange Logo" width="110" />
  <h1>CampXChange</h1>
  <p><strong>Verified Campus Peer-to-Peer Marketplace</strong></p>
  <p>Buy, sell, swap, and donate textbooks, electronics, hostel essentials, and lab gear within a trusted student community.</p>

  <p>
    <a href="https://campxchange.in/">
      <img src="https://img.shields.io/badge/Live%20Platform-campxchange.in-F97316?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live at campxchange.in" />
    </a>
    <img src="https://img.shields.io/badge/Version-2.4.0-0F172A?style=for-the-badge" alt="Version 2.4.0" />
  </p>

  <p>
    <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 19" />
    <img src="https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite 8" />
    <img src="https://img.shields.io/badge/Tailwind%20CSS-3.4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
    <img src="https://img.shields.io/badge/Django-6.1-092E20?style=flat-square&logo=django&logoColor=white" alt="Django 6.1" />
    <img src="https://img.shields.io/badge/DRF-3.18-A30000?style=flat-square&logo=django&logoColor=white" alt="Django REST Framework" />
    <img src="https://img.shields.io/badge/MongoDB-Atlas%20%2F%20Local-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
    <img src="https://img.shields.io/badge/Firebase-FCM-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase FCM" />
  </p>

  <p>
    <a href="https://campxchange.in/">Live Demo</a> •
    <a href="#key-features">Key Features</a> •
    <a href="#architecture--repository-structure">Architecture</a> •
    <a href="#tech-stack">Tech Stack</a> •
    <a href="#local-development-setup">Local Setup</a> •
    <a href="#api-overview">API Overview</a>
  </p>
</div>

---

## Overview

**CampXChange** is a full-stack, campus-exclusive peer-to-peer marketplace built for university students. General classified platforms lack institutional verification, micro-campus context, and safe in-person exchange workflows. CampXChange solves this by combining **verified student onboarding**, **structured offer negotiation**, **QR/PIN-verified physical handovers**, **real-time chat**, and a **role-based admin governance portal**.

- **Live Web Application:** [https://campxchange.in/](https://campxchange.in/)

---

## Key Features

### Student Verification & Trust
- **Dual-Path Onboarding:** Frictionless buyer registration alongside verified seller onboarding (`/api/auth/register/`, `/api/auth/upgrade-to-seller/`).
- **Student ID & Selfie Verification:** Client-side OCR (`tesseract.js`), live webcam face framing (`@mediapipe/tasks-vision`, `react-webcam`), and optional AI-assisted ID validation (`/api/auth/verify-id-ai/`).
- **Email OTP & Google OAuth:** Time-bound OTP verification and Google / Firebase authentication support.
- **Public Seller Reputation & Reviews:** Deal-gated buyer reviews and public seller trust profiles (`/api/marketplace/seller/<id>/`).

### Marketplace & Transaction Workflow
- **Multi-Modal Listings:** Create, edit, toggle status, and browse listings across campus categories with multi-image uploads.
- **Discovery & Search:** Dynamic categories, autocomplete search suggestions, promotional banners, and community announcements.
- **Offer & Counter-Offer Engine:** Structured buyer offers, seller responses, and buyer counter-offer acceptance/rejection.
- **Cryptographic QR & PIN Handover:** Sellers generate a handover QR/PIN (`/api/marketplace/offers/<id>/generate-qr/`); buyers scan via camera (`html5-qrcode`) or verify manually (`/api/marketplace/handover/verify/`, `/api/marketplace/handover/confirm/`) during physical meetup.

### Communication & Engagement
- **Listing-Scoped Chat:** Direct buyer-seller messaging tied to each listing and peer (`/api/marketplace/chat/<listing_id>/<peer_id>/`).
- **Push & In-App Notifications:** Firebase Cloud Messaging (FCM) device registration, topic subscriptions, notification preferences, and unread tracking.

### Security & Admin Governance
- **Dedicated Admin Portal (`admin/`):** Separate React + Vite dashboard with RBAC team management, student moderation, listing & deal oversight, report resolution, banned-word filtering, broadcast/urgent notices, analytics, audit logs, and system health monitoring.
- **API & Session Security:**
  - `DataSecurityMiddleware` enforcing `X-App-Security-Key` header validation on `/api/` endpoints.
  - Argon2 password hashing (`argon2-cffi`) and Cookie + JWT authentication (`SimpleJWT`).
  - Dual-device session isolation (`X-Client-Type`) with active session inspection and revocation.
  - Scoped DRF rate throttling for login, signup, password reset, image uploads, and handover actions.
  - Secure image proxy endpoint (`/api/media/secure-image/`).

---

## Architecture & Repository Structure

```text
CampXchange/
├── client/                     # Student-facing Web App (React 19, Vite 8, Tailwind CSS)
├── admin/                      # Admin Governance Dashboard (React 19, Vite 8, Tailwind CSS)
├── server/                     # Backend REST API (Django 6.1, DRF, SimpleJWT, MongoDB)
│   ├── server/                 # Core settings, middleware, URLs, health checks
│   ├── users/                  # Authentication, OTP, sessions, ID verification, staff RBAC
│   ├── marketplace/            # Listings, offers, QR handover, chat, notifications, analytics
│   ├── seed_database.py        # Initial categories & platform settings seeder
│   └── create_admin.py         # Environment-driven superuser provisioning script
├── android/                    # Native Android feature specifications
├── Android_Implementation/     # Kotlin + Jetpack Compose architecture & module blueprints
├── docs/                       # Security & engineering reports
├── scripts/                    # Platform utilities (version sync)
└── version.json                # Unified platform version source of truth
```

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Student Web Client** | React 19, Vite 8, React Router 7, Tailwind CSS 3.4, Axios, React Hook Form, Zod, Lucide React, Tesseract.js, MediaPipe Tasks Vision, `html5-qrcode`, `qrcode.react`, `react-webcam`, Firebase SDK |
| **Admin Portal** | React 19, Vite 8, React Router 7, Tailwind CSS 3.4, Axios, Lucide React, React Hot Toast |
| **Backend API** | Python 3.12, Django 6.1, Django REST Framework 3.18, SimpleJWT, `django-cors-headers`, Argon2 (`argon2-cffi`), Cryptography, WhiteNoise, Gunicorn |
| **Database** | MongoDB (Atlas or Local) via `django-mongodb-backend` & PyMongo |
| **Cloud & AI Services** | Cloudinary (media storage), Resend (transactional email), Firebase Admin SDK (FCM push), Google GenAI (`google-genai`) |
| **Mobile Blueprints** | Kotlin, Jetpack Compose, Material 3, Hilt, Retrofit/OkHttp, CameraX, Google ML Kit, Room, DataStore |

---

## Local Development Setup

### Prerequisites
- **Python 3.12+**
- **Node.js 20+ & npm**
- **MongoDB** (local `mongod` instance or a MongoDB Atlas connection string)

### 1. Backend Server (`server/`)

```powershell
cd server
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Create `server/.env` from `server/.env.example` and configure your values (at minimum `MONGODB_URI`, `SECRET_KEY`, `DATA_SECURITY_KEY`, and `DEBUG=True` for local dev):

```powershell
python manage.py migrate
python seed_database.py
python manage.py runserver 0.0.0.0:8000
```

To provision a superadmin user for the Admin Portal:

```powershell
$env:ADMIN_EMAIL="admin@campxchange.in"
$env:ADMIN_USERNAME="admin"
$env:ADMIN_PASSWORD="StrongPasswordHere"
python create_admin.py
```

The API will run at `http://127.0.0.1:8000` (health probe: `http://127.0.0.1:8000/api/health/`).

### 2. Student Web Client (`client/`)

```powershell
cd client
npm install
```

Create `client/.env` from `client/.env.example` (`VITE_API_BASE_URL=http://localhost:8000/api` and `VITE_APP_SECURITY_KEY` matching `DATA_SECURITY_KEY`), then start Vite:

```powershell
npm run dev
```

Runs at `http://localhost:5173`.

### 3. Admin Portal (`admin/`)

```powershell
cd admin
npm install
```

Create `admin/.env` (`VITE_API_BASE_URL=/api` and `VITE_APP_SECURITY_KEY` matching `DATA_SECURITY_KEY`), then start Vite:

```powershell
npm run dev
```

Runs at `http://localhost:5174` (proxies `/api` and `/media/` to `http://127.0.0.1:8000`).

---

## Environment Variables

<details>
<summary>Backend (<code>server/.env</code>) and Frontend (<code>client/.env</code>, <code>admin/.env</code>) Configuration</summary>

### Backend (`server/.env`)
| Variable | Description |
| :--- | :--- |
| `MONGODB_URI` | MongoDB Atlas or local connection URI |
| `MONGODB_NAME` | Target MongoDB database name (`campxchange`) |
| `SECRET_KEY` | Django cryptographic secret key |
| `DATA_SECURITY_KEY` | Shared key validated via `X-App-Security-Key` middleware |
| `DEBUG` | `True` for local development, `False` for production |
| `ALLOWED_HOSTS` | Comma-separated allowed hostnames |
| `CORS_ALLOWED_ORIGINS` | Allowed frontend origins |
| `CSRF_TRUSTED_ORIGINS` | Trusted CSRF origins |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Cloudinary media storage credentials |
| `RESEND_API_KEY`, `RESEND_FROM_EMAIL` | Email delivery configuration |
| `GOOGLE_CLIENT_ID`, `FIREBASE_API_KEY`, `FIREBASE_PROJECT_ID`, `FIREBASE_SERVICE_ACCOUNT_KEY` | OAuth & FCM push notification credentials |
| `GEMINI_API_KEY`, `GEMINI_MODEL` | Optional AI ID verification settings |

### Frontend (`client/.env` & `admin/.env`)
| Variable | Description |
| :--- | :--- |
| `VITE_API_BASE_URL` | API base URL (`http://localhost:8000/api` or `/api`) |
| `VITE_APP_SECURITY_KEY` | Must match backend `DATA_SECURITY_KEY` |
| `VITE_GOOGLE_CLIENT_ID` | Optional Google Sign-In client ID |
| `VITE_FIREBASE_*` | Firebase Web SDK & VAPID push notification keys |

</details>

---

## API Overview

| Prefix | Scope |
| :--- | :--- |
| `/api/health/`, `/api/ping/` | Service & database health probes |
| `/api/auth/` | Registration, OTP verification, JWT/Cookie login, Google Auth, session management, ID verification, staff RBAC |
| `/api/marketplace/` | Listings, categories, banners, offers, QR handover, chat, notifications, reviews, reports, admin analytics & audit logs |
| `/api/media/secure-image/` | Proxied media delivery |
| `/campxchange-admin/` | Django built-in admin panel |

---

## Additional Documentation

- [Server Architecture & Setup Guide](./SERVER_ARCHITECTURE_AND_SETUP.md)
- [Database Layer Documentation](./DATABASE_LAYER_DOCUMENTATION.md)
- [Design System](./DESIGN_SYSTEM.md)
- [Admin Governance Roadmap](./ADMIN_ROADMAP.md)
- [Native Android Specifications](./Android_Implementation/README.md)

---

<div align="center">
  <p>Built for safer campus commerce — <a href="https://campxchange.in/">https://campxchange.in/</a></p>
</div>
