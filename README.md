# Django Corporate Ticket Portal

A corporate service desk and internal ticket portal (`corp_portal`, `tickets`) built with Django and Django REST Framework.

## Features

- **Role-Based Access (`Profile`)**: Supports `user` (creates and views own tickets), `moderator` (manages all tickets, transitions statuses, assigns executors), and `admin` (full access including deletions and off-hours operations).
- **Ticket Workflow (`Ticket`, `Comment`, `TicketHistory`)**:
  - Covers internal departments (`it`, `hr`, `admin_office`, `finance`, `other`) and priority levels (`low`, `medium`, `high`, `critical`).
  - Enforces status transitions (`new`, `in_progress`, `resolved`, `rejected`, `closed`), comment threads, and change history tracking.
  - Includes a dedicated moderator panel (`/moderator/`).
- **REST API (`/api/`)**: Endpoints for `tickets`, `comments`, `history`, `audit-log`, and `profiles`.
- **Custom Middleware (`tickets/middleware.py`)**:
  1. `RequestIDMiddleware` — attaches a unique request ID to logs and response headers.
  2. `AutoUserMiddleware` — resolves the active user/role and ensures a `Profile` exists.
  3. `WorkingHoursRestrictionMiddleware` — restricts sensitive actions for non-admins outside working hours.
  4. `RateLimitMiddleware` — rate-limits requests to selected endpoints.
  5. `AuditLogMiddleware` — records request metadata (IP, User-Agent, method, path, result) into `AuditLog`.

## Tech Stack

- Python
- Django (`>=4.2,<5.0`)
- Django REST Framework (`>=3.14,<3.16`)
- SQLite

## Getting Started

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```
