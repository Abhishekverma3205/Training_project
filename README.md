# GyanUday University — College Management System

A full-stack **Django** web application that manages the end-to-end operations of a college — students, faculty, courses, attendance, fees, and results — with a live analytics dashboard and a JWT-secured REST API.

Built as a **7-phase teaching project** for 3rd-year B.Tech students to learn Django from the ground up, covering ORM, class-based views, REST Framework, signals, and cloud deployment.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [User Roles](#user-roles)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Environment Variables](#environment-variables)
- [REST API](#rest-api)
- [Rebranding](#rebranding)
- [Deployment (Render)](#deployment-render)
- [Learning Phases](#learning-phases)

---

## Features

| Module | Capabilities |
|---|---|
| **Accounts** | Custom `User` model with roles (Admin / Faculty / Student), login, profile management |
| **Students** | Department CRUD, Student registration & profiles, Faculty profiles, roll-number validation |
| **Courses** | Course catalogue (Theory / Lab / Project / Elective), credit tracking, faculty assignment |
| **Enrollment** | Explicit junction model linking students ↔ courses; grade tracking |
| **Attendance** | Daily attendance recording, ORM-based aggregation, per-student percentage |
| **Fees** | Fee structures per department/semester, per-student fee records, partial payment support, auto-status update via signals |
| **Results** | Exam events (Mid-Sem, End-Sem, Unit, Practical, Internal), automatic grade computation, pass/fail analytics |
| **Activity Log** | System-wide event log populated by Django Signals (enrollment, payments, low attendance, etc.) |
| **Dashboard** | Live stats cards + Chart.js bar/pie charts for attendance, fees, and student distribution |
| **REST API** | JWT-authenticated API for students, departments, faculty, courses, enrollments, and attendance |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.13 |
| Framework | Django 4.2 |
| API | Django REST Framework 3.15 · SimpleJWT 5.3 · django-filter |
| Frontend | Django Templates · Chart.js (CDN) |
| Database | SQLite (dev) · PostgreSQL-ready (`psycopg2-binary`) |
| Static files | WhiteNoise 6.8 |
| Production server | Gunicorn 23 |
| Deployment | Render (auto-configured via `render.yaml`) |
| Image handling | Pillow 11 |

---

## Project Structure

```
Training_project/
├── gyan_uday/            # Django project settings & root URLs
│   ├── settings.py       # Single settings file (works locally and on Render)
│   ├── urls.py           # Root URL configuration
│   └── api_urls.py       # Master REST API URL config (/api/)
│
├── accounts/             # Phase 2 — Custom User model, auth, roles
├── students/             # Phase 3 — Department, Student, FacultyProfile
├── courses/              # Phase 4 — Course, Enrollment (ManyToMany)
├── attendance/           # Phase 4 — Attendance records + ORM aggregation
├── fees/                 # Phase 6 — FeeStructure, Fee, Payment
├── results/              # Phase 7 — Exam, Mark, ActivityLog + Signals
├── dashboard/            # Phase 1 & 6 — Live dashboard with Chart.js
│
├── templates/            # Global HTML templates (base.html, per-app)
├── static/               # Project-level CSS / JS / images
│
├── manage.py
├── requirements.txt
├── render.yaml           # One-click Render deployment config
├── rebrand.py            # Script to rename the project for another college
└── .env.example          # Environment variable template
```

---

## User Roles

| Role | Access |
|---|---|
| **Admin** | Full access to all modules, Django admin panel, user management |
| **Faculty** | Course and attendance management for assigned courses |
| **Student** | View own profile, attendance, fees, and results |

Roles are enforced via the custom `User.role` field on `accounts.User` (the project's `AUTH_USER_MODEL`).

---

## Prerequisites

- Python 3.10+
- pip
- Git

---

## Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/Abhishekverma3205/Training_project.git
cd Training_project

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # macOS / Linux
venv\Scripts\activate           # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Configure environment variables
cp .env.example .env            # then edit .env with your values

# 5. Apply database migrations
python manage.py makemigrations
python manage.py migrate

# 6. Create a superuser (Admin account)
python manage.py createsuperuser

# 7. Collect static files (optional for development)
python manage.py collectstatic

# 8. Start the development server
python manage.py runserver
```

Open **http://127.0.0.1:8000** in your browser.  
The root URL redirects to the dashboard. Log in with the superuser credentials you just created.

---

## Environment Variables

Copy `.env.example` to `.env` and set the following variables:

| Variable | Description | Default |
|---|---|---|
| `SECRET_KEY` | Django secret key — **change in production** | insecure dev key |
| `DEBUG` | `True` for development, `False` for production | `True` |
| `ALLOWED_HOSTS` | Comma-separated list of allowed hosts | `localhost,127.0.0.1` |

> **Note:** This project uses `os.environ` directly — no `python-decouple` or `dotenv` package required. For local dev, set variables in your shell or a `.env` file loaded by your environment. On Render, set them in the dashboard.

---

## REST API

Base URL: `/api/`

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/token/` | Obtain access + refresh JWT tokens |
| `POST` | `/api/token/refresh/` | Refresh an access token |
| `POST` | `/api/token/verify/` | Verify a token |

All other API endpoints require a `Bearer` token in the `Authorization` header.

### Endpoints

| Resource | Endpoint | Methods |
|---|---|---|
| Students | `/api/students/` | GET, POST, PUT, PATCH, DELETE |
| Departments | `/api/departments/` | GET, POST, PUT, PATCH, DELETE |
| Faculty | `/api/faculty/` | GET |
| Courses | `/api/courses/` | GET, POST, PUT, PATCH, DELETE |
| Enrollments | `/api/enrollments/` | GET, POST, PUT, PATCH, DELETE |
| Attendance | `/api/attendance/` | GET, POST, PUT, PATCH, DELETE |
| Attendance Summary | `/api/attendance/summary/` | GET |
| Department Stats | `/api/attendance/department-stats/` | GET |

**Pagination:** 20 results per page (controlled by `?page=` query param).  
**Filtering / Search / Ordering:** Supported on all list endpoints via `django-filter`.

---

## Rebranding

To rename the project for a different college, run:

```bash
python rebrand.py "Your College Name" "YCN"
```

**Examples:**

```bash
python rebrand.py "Sunrise Institute of Technology" "SIT"
python rebrand.py "DY Patil College" "DYP"
```

This updates the college name and initials across `templates/base.html` and `templates/accounts/login.html`. Restart the server to see the changes.

---

## Deployment (Render)

This project ships with a `render.yaml` file that auto-configures a Render Web Service.

1. Push the repository to GitHub.
2. Go to [render.com](https://render.com) → **New Web Service** → connect your GitHub repo.
3. Render auto-detects `render.yaml` and configures the build and start commands.
4. In the Render dashboard, set the following environment variables:
   - `SECRET_KEY` — generate a strong secret key
   - `DEBUG` — set to `False`
   - `ALLOWED_HOSTS` — include your `.onrender.com` domain
5. Click **Deploy** — the app is live in ~3 minutes.

**Build command (from `render.yaml`):**
```bash
pip install -r requirements.txt && python manage.py collectstatic --noinput && python manage.py migrate
```

**Start command:**
```bash
gunicorn gyan_uday.wsgi:application
```

---

## Learning Phases

This project is structured as a 7-phase curriculum:

| Phase | Focus | App(s) |
|---|---|---|
| 1 | Django setup, MVT pattern, basic dashboard | `dashboard` |
| 2 | Custom User model, authentication, roles | `accounts` |
| 3 | ORM — ForeignKey, OneToOne, querysets | `students` |
| 4 | ManyToMany (Enrollment), ORM aggregation | `courses`, `attendance` |
| 5 | Django REST Framework, JWT auth, serializers | API layer |
| 6 | Complex queries, fee management, payments | `fees` |
| 7 | Signals, automatic grade computation, activity log | `results` |

