# CLAUDE.md

This file provides guidance for AI assistants working with this codebase.

## Project Overview

**チームラボ オンラインスキルアップ STEP1** (TeamLab Online Skill-up STEP1)

A learning/training project demonstrating basic PHP web development with PostgreSQL and Docker. The stack is intentionally minimal and serves as a starter template for full-stack fundamentals.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | PHP 7 |
| Web Server | Nginx |
| Application Server | PHP-FPM 7 |
| Database | PostgreSQL 9.6 |
| DB Admin UI | pgAdmin 4 |
| Containerization | Docker / Docker Compose |
| Deployment | Heroku (via Procfile) |

## Repository Structure

```
.
├── app/                  # PHP application source files
│   ├── index.php         # Main entry point — Hello World + timestamp
│   ├── index.html        # Static HTML demo page
│   ├── index.css         # Minimal CSS (h1 → red)
│   ├── check_db.php      # PostgreSQL connection test via PDO
│   └── 2ch.php           # Comment form demo (GET-based, XSS-safe)
├── nginx/
│   └── site.conf         # Nginx virtual host config (PHP-FPM fastcgi)
├── pgsql/
│   └── Dockerfile        # PostgreSQL image (ja_JP locale, Asia/Tokyo tz)
├── Dockerfile            # PHP-FPM image with pdo_pgsql extension
├── docker-compose.yml    # Orchestrates nginx, php, pgsql, pgadmin
├── composer.json         # Platform constraint: PHP 7.0.22
├── Procfile              # Heroku: heroku-php-apache2 app/
└── README.md             # Japanese setup instructions
```

## Development Environment

### Prerequisites

- Docker
- Docker Compose

### Start / Stop

```bash
# Start all services
docker-compose up

# Start in background
docker-compose up -d

# Stop all services
docker-compose down
```

### Service URLs

| Service | URL |
|---------|-----|
| Application | http://localhost:9000 |
| pgAdmin | http://localhost:5050 |
| PostgreSQL | localhost:5432 (direct) |

### pgAdmin Credentials

- **Email:** user@domain.com
- **Password:** SuperSecret

### Database Server Connection (in pgAdmin)

| Field | Value |
|-------|-------|
| Hostname | `pgsql` |
| Database | `postgres` |
| User | `postgres` |
| Password | `example` |
| Port | `5432` |

## Key Files Explained

### `app/index.php`
Main entry point. Outputs "Hello World" and the current server timestamp formatted as `Y/m/d H:i:s`.

### `app/check_db.php`
Database connectivity diagnostic. Connects via PDO to PostgreSQL, runs `SELECT CURRENT_TIMESTAMP`, and prints the result. Useful for verifying the `pgsql` container is healthy.

### `app/2ch.php`
A minimal BBS-style comment form. Accepts a `comment` GET parameter, escapes it with `htmlspecialchars()`, and displays it. If no parameter is present, renders the submission form.

### `nginx/site.conf`
Routes `.html` and `.css` requests as static files. All other requests are forwarded to PHP-FPM on `php:9000`. URL rewriting sends unknown paths through `index.php`.

## Conventions

- **All application PHP/HTML/CSS files live in `app/`** — do not place source files in the project root.
- **Mixed PHP + HTML** is the current style (no MVC framework).
- **Procedural PHP** — no classes or namespaces used.
- **Lowercase filenames** with hyphens or underscores for multi-word names.
- **Always escape user input** with `htmlspecialchars()` before outputting to HTML.
- Database credentials are hardcoded for local development only — this is acceptable in this training context.

## PHP Extension Requirements

The PHP Docker image installs:
- `pdo`
- `pdo_pgsql`

If you add new PHP extensions, update `Dockerfile` with the appropriate `docker-php-ext-install` commands.

## Security Notes (for learning context)

| Concern | Current State |
|---------|--------------|
| XSS | Mitigated via `htmlspecialchars()` in `2ch.php` |
| CSRF | No protection (not implemented) |
| SQL Injection | No dynamic queries yet; use PDO prepared statements if adding queries |
| Auth | No authentication system |
| Secrets | Dev credentials hardcoded — never do this in production |

## No Test Suite

There is currently no automated test suite. Manual testing is done by:
1. `docker-compose up`
2. Visiting http://localhost:9000 (PHP entry point)
3. Visiting http://localhost:9000/check_db.php (DB connectivity check)
4. Visiting http://localhost:9000/2ch.php (form demo)

## Adding New Features

1. Add PHP files to the `app/` directory.
2. Nginx is already configured to serve them — no additional Nginx changes needed for `.php` files.
3. Use `PDO` for all database interactions and always use **prepared statements** with bound parameters.
4. Escape all output with `htmlspecialchars()`.
5. Rebuild the PHP container if you install new extensions: `docker-compose build php`.
