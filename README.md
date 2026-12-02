# Menard Francisco

Backend developer working in Python.

FastAPI, SQLAlchemy, PostgreSQL, Redis, Celery, Docker.

## Projects

### [knock-knock](https://github.com/Menarddddd/knockknock)
Webhook delivery service. Clients post events; the service fans out to subscribed endpoints, signs each request with HMAC-SHA256, and retries failures with exponential backoff.

Covers the parts that don't demo well: at-least-once delivery, recovery of jobs orphaned by a broker outage, and validation of user-supplied endpoint URLs.

`FastAPI` `PostgreSQL` `Redis` `Celery` `Docker` `Alembic`

### [TicketHub API](https://github.com/Menarddddd/tickethub-api)
Event ticketing API built around a time-limited reservation lifecycle. Tickets move through reserved, purchased, checked-in, cancelled, and expired states, with inventory returned to the event on cancellation.

Roles for user, organizer, and admin. Expiration runs lazily on access, with a bulk sweep available to admins.

`FastAPI` `SQLAlchemy 2.0` `JWT` `SQLite` `Rate limiting`

### [CoreHub API](https://github.com/Menarddddd/corehub)
Internal company portal: users, departments, tasks, messaging, notifications, and announcements in one service.

Dual-token JWT with refresh rotation and revocation, Redis caching invalidated on write, cursor-paginated chat, and a dashboard endpoint that aggregates four queries concurrently.

`FastAPI` `PostgreSQL` `Redis` `JWT` `Docker` `Pytest` `Alembic`

Live demo: [corehub](https://corehub-amber-acorn-510.fly.dev/docs) — demo accounts in the repo README.

## Skills

- **Languages** — Python, SQL
- **Backend** — FastAPI, SQLAlchemy, Pydantic, asyncio, REST APIs
- **Data** — PostgreSQL, Redis, SQLite
- **Infrastructure** — Docker, Docker Compose, Linux (Ubuntu), Git
- **Security** — JWT, HMAC request signing, RBAC, isolation, input validation

## Contact

[LinkedIn](https://linkedin.com/in/menard-francisco-b21486353) · menardfrancisco.infosec@gmail.com

Open to Python backend and platform roles.
