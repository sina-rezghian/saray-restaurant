
<div align="center">

# 🍽️ SARAY | رستوران سارای

### Restaurant Website & Management Platform

A full-stack Django application for digital menus, table
reservations, content management, and database administration.

Designed for a Persian-speaking audience with RTL interfaces,
Jalali calendar support, and locally hosted frontend assets.

![Python](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-6.1-092E20?style=for-the-badge&logo=django)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Playwright](https://img.shields.io/badge/Playwright-Testing-2EAD33?style=for-the-badge)
![RTL](https://img.shields.io/badge/Localization-Persian_RTL-C5A059?style=for-the-badge)

[**Live showcase**](https://saray-restaurant-demo.vercel.app/) ·
[Overview](#overview) ·
[Features](#key-features) ·
[Architecture](#system-architecture) ·
[Data Studio](#data-studio) ·
[Installation](#getting-started) ·
[Testing](#testing) ·
[Developers](#developers)

---

</div>

## Live portfolio showcase

[**Explore Saray on Vercel**](https://saray-restaurant-demo.vercel.app/) · [Original team repository](https://github.com/AmirHossein143/saray-restaurant)

This fork adapts the collaborative Django application for a **read-only public portfolio demo** on Vercel with a separate PostgreSQL database. Browse the responsive Persian site, menu, search, filters and reservation interface. Actual booking submissions, admin and Data Studio access, email notifications and uploads are intentionally disabled in the demo; these features belong to the full application described below. The demo must not be used to make real restaurant reservations.

Local development continues to use SQLite by default. When connected to a PostgreSQL database, settings read `DATABASE_URL` (or `POSTGRES_URL`); the Vercel deployment requires a PostgreSQL connection and production-safe Django settings.

## Overview

Saray is a restaurant website and management platform developed
for a traditional Iranian restaurant located in Baghmisheh,
Tabriz, Iran.

The application combines a customer-facing restaurant website
with administrative tools for managing menus, prices, table
reservations, photographs, and business information.

Rather than relying on static menu pages, the platform uses
a database-driven architecture that allows restaurant staff
to manage content without modifying source code.

The project addresses practical challenges in full-stack
development, localization, relational database management,
input validation, and application deployment.

## Key Features

### Customer Experience

| Feature | Description |
|---|---|
| Responsive Homepage | Hero slideshow, signature dishes, categories, and restaurant information |
| Digital Menu | Database-driven food catalog with categories and prices |
| Live Search | Supports Persian and Arabic character and digit variations |
| Smart Filters | Vegetarian, spicy, and chef's recommendations |
| Dish Details | Interactive dialogs with images and descriptions |
| Table Reservations | Online booking with Jalali dates and time slots |
| Print Layout | Printer-friendly restaurant menu |
| Localization | Persian language and right-to-left interface |
| SEO | Sitemap, robots.txt, and structured restaurant metadata |

### Restaurant Management

| Feature | Description |
|---|---|
| Persian Admin Panel | Localized content and operational management |
| Reservation Dashboard | View and manage daily reservations |
| Menu Management | Create dishes, update prices, and manage categories |
| Availability Control | Mark dishes as available or sold out |
| Product Variants | Manage different dish sizes and prices |
| Media Management | Upload and replace dish photographs |
| Site Configuration | Manage opening hours, contact details, and announcements |
| Data Studio | Dedicated database administration interface |

## Technology Stack

| Layer | Technologies |
|---|---|
| Backend | Python, Django |
| Frontend | HTML, CSS, JavaScript, Django Templates |
| Database | SQLite (local), PostgreSQL (demo), Django ORM |
| Image Processing | Pillow, WebP |
| Localization | Django i18n, Persian RTL, Jalali Calendar |
| Authentication | Django Authentication and Sessions |
| Static Assets | WhiteNoise, locally hosted resources |
| Testing | Django Test Framework, Playwright |
| Deployment | WSGI, Gunicorn-compatible configuration |
| Version Control | Git, GitHub |

## System Architecture

The application follows Django's Model-Template-View
architecture, with separate modules for restaurant content,
reservations, and database administration.

```mermaid
flowchart TD
    U[Restaurant Visitors]
    A[Restaurant Staff]
    S[Superuser]

    U --> WEB[Public Website]
    A --> ADMIN[Persian Django Admin]
    S --> STUDIO[Data Studio]

    WEB --> MENU[Menu Application]
    WEB --> RES[Reservation Application]

    ADMIN --> MENU
    ADMIN --> RES
    STUDIO --> ORM[Django ORM]

    MENU --> ORM
    RES --> ORM

    ORM --> DB[(SQLite Database)]

    MENU --> MEDIA[Images and Static Assets]
    RES --> EMAIL[Optional Email Notifications]

    classDef client fill:#292524,stroke:#D6B36A,color:#FFFFFF
    classDef app fill:#052E16,stroke:#4ADE80,color:#FFFFFF
    classDef data fill:#172554,stroke:#60A5FA,color:#FFFFFF

    class U,A,S client
    class WEB,ADMIN,STUDIO,MENU,RES app
    class ORM,DB,MEDIA,EMAIL data
```

### Application Modules

| Module | Responsibility |
|---|---|
| `saray_menu` | Public pages, menu management, localization, site configuration |
| `reservations` | Booking validation, reservation records, status management |
| `studio` | Superuser database administration and management endpoints |
| `saray_restaurant` | Project settings, URL routing, middleware, and WSGI configuration |

## Database Architecture

The database is managed through Django ORM and migrations.

The main domain entities include restaurant categories,
menu items, dish variants, reservations, and site settings.

```mermaid
erDiagram
    CATEGORY ||--o{ MENU_ITEM : contains
    MENU_ITEM ||--o{ ITEM_VARIANT : offers

    CATEGORY {
        int id
        string name
        string slug
        boolean is_active
    }

    MENU_ITEM {
        int id
        string name
        int price
        boolean is_available
        boolean is_featured
    }

    ITEM_VARIANT {
        int id
        string name
        int price
    }

    RESERVATION {
        int id
        string code
        string name
        string phone
        date date
        time time
        int guests
        string status
    }

    SITE_SETTINGS {
        int id
        string name
        string phone
        string address
        boolean reservations_enabled
    }
```

This diagram represents the core business entities rather
than the complete physical database schema.

### Data Management

- Relational models and foreign-key relationships.
- Database migrations and initial menu seeding.
- Model-level field validation.
- Unique reservation identifiers.
- Indexed reservation date and time fields.
- Configurable restaurant information through a singleton
  settings model.
- Image upload support with fallback photographs.

## Digital Menu

The digital menu is dynamically generated from the database.

Customers can browse categories, search for dishes, apply
dietary filters, and view detailed information without
requiring separate static pages for each menu item.

### Menu Capabilities

- Sticky category navigation.
- Live search.
- Persian and Arabic character normalization.
- Persian and Arabic digit normalization.
- Vegetarian and spicy food filters.
- Chef's recommendations.
- Dish availability indicators.
- Multiple sizes and pricing options.
- Interactive dish detail dialogs.
- Printer-friendly menu presentation.

Restaurant staff can update prices, availability, descriptions,
and photographs through the administrative interface.

## Reservation System

The reservation module provides a localized online booking
workflow with Jalali calendar support.

```mermaid
flowchart TD
    A[Customer Opens Reservation Page]
    A --> B[Select Date and Time]
    B --> C[Enter Guest Information]
    C --> D[Validate Booking Request]

    D --> E{Valid Request?}
    E -->|No| F[Display Validation Errors]
    F --> C

    E -->|Yes| G[Generate Unique Reservation Code]
    G --> H[(Save Reservation)]
    H --> I[Display Confirmation]
    H --> J[Admin Dashboard]
    H --> K[Optional Email Notification]

    J --> L[Staff Updates Booking Status]
```

### Reservation Features

- Jalali date selection.
- Configurable restaurant opening hours.
- Time-slot selection.
- Persian telephone number validation.
- Guest count validation.
- Optional occasion and guest notes.
- Spam protection and rate-limiting mechanisms.
- Unique six-character reservation codes.
- Optional email notifications.
- Administrative booking management.

### Reservation Lifecycle

| Status | Description |
|---|---|
| Pending | Reservation submitted and awaiting confirmation |
| Confirmed | Reservation accepted by restaurant staff |
| Seated | Guests have arrived |
| Cancelled | Reservation has been cancelled |
| No Show | Guests did not arrive |

Reservation code generation uses Python's `secrets` module,
database uniqueness constraints, and transaction-based retries
to handle potential identifier collisions.

## Data Studio

Data Studio is a dedicated, superuser-only database management
interface available at `/studio/`.

It provides a centralized environment for inspecting and
managing application data beyond the standard Django
administrative interface.

### Database Administration Features

| Capability | Description |
|---|---|
| Table Browser | Browse database tables and record counts |
| Search | Find records across supported fields |
| Sorting | Sort records by column |
| Filtering | Apply table-specific filters |
| Pagination | Navigate large result sets |
| Column Visibility | Show or hide selected columns |
| Inline Editing | Double-click supported cells to edit values |
| Record Editor | Create and modify records through a side panel |
| Image Upload | Manage supported image fields |
| Delete Preview | Inspect dependent records before deletion |
| Bulk Delete | Delete multiple selected records |
| CSV Export | Export supported table data |
| Audit History | Record changes using Django LogEntry |

### Access Control

- Restricted to authenticated superusers.
- User, group, permission, and system tables are read-only.
- Password hashes are not displayed.
- Changes are subject to validation.
- Deletion previews identify dependent records.

### Data Studio Endpoints

| Endpoint | Purpose |
|---|---|
| `/studio/` | Database management interface |
| `/studio/api/tables/` | Available tables and metadata |
| `/studio/api/<key>/rows/` | Table records |
| `/studio/api/<key>/rows/<pk>/` | Individual record operations |
| `/studio/api/<key>/rows/<pk>/delete-preview/` | Deletion impact preview |
| `/studio/api/<key>/bulk-delete/` | Bulk record deletion |
| `/studio/api/<key>/options/` | Available field options |
| `/studio/api/<key>/export.csv` | CSV export |

### Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `/` | Search |
| `N` | New record |
| `R` | Refresh |
| `Esc` | Close panel |
| `Ctrl + S` | Save changes |

> Deleting a menu category also deletes its associated dishes.
> Always review the deletion preview before confirming.

## Localization & Accessibility

The application was designed specifically for Persian-speaking
users and the Iranian operating environment.

### Localization

- Persian language interface.
- Right-to-left page layouts.
- Persian administrative interface.
- Jalali calendar integration.
- Persian and Arabic character normalization.
- Local telephone number validation.
- Prices displayed in Iranian Toman.
- Asia/Tehran timezone configuration.

### Locally Hosted Assets

Fonts, icons, scripts, and core frontend assets are served
locally rather than relying on external CDNs.

This design reduces dependencies on third-party frontend
services and improves availability when external services
are inaccessible.

Optional map links and integrations may still require
external connectivity.

### Responsive Design

The application includes responsive layouts for mobile,
tablet, and desktop devices.

Browser smoke tests are provided to check layouts across
viewport widths from 320px to 1440px.

## Security & Validation

The application includes several security-oriented
configuration and validation mechanisms.

| Mechanism | Implementation |
|---|---|
| Authentication | Django authentication and session management |
| Authorization | Superuser-restricted Data Studio |
| CSRF Protection | Django CSRF middleware |
| Input Validation | Django forms and model validators |
| Secret Management | Environment-based production secret key |
| Clickjacking Protection | X-Frame-Options configuration |
| Secure Cookies | Production session and CSRF cookie settings |
| HTTPS | Configurable SSL redirection and HSTS |
| Spam Protection | Reservation submission protection |
| Proxy Awareness | Configurable trusted proxy count |
| Audit History | Django administrative LogEntry records |

These mechanisms provide a security foundation, but do not
constitute an independent security audit or guarantee
production security.

## Getting Started

### Prerequisites

- Python 3.12 or newer.
- Git.
- pip.

### 1. Clone the Repository

```bash
git clone https://github.com/AmirHossein143/saray-restaurant.git
cd saray-restaurant
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

#### Windows — PowerShell

```powershell
.\.venv\Scripts\Activate.ps1
```

#### macOS / Linux

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Initialize the Database

```bash
cd saray_restaurant
python manage.py migrate
```

The migrations initialize the database schema and load
the initial menu data into a new database.

### 5. Create an Administrator

```bash
python manage.py createsuperuser
```

### 6. Start the Development Server

```bash
python manage.py runserver
```

### Application URLs

| Interface | URL |
|---|---|
| Homepage | http://127.0.0.1:8000/ |
| Digital Menu | http://127.0.0.1:8000/menu/ |
| Reservations | http://127.0.0.1:8000/reserve/ |
| Admin Panel | http://127.0.0.1:8000/admin/ |
| Data Studio | http://127.0.0.1:8000/studio/ |
| Photo Credits | http://127.0.0.1:8000/credits/ |

The development server is intended for local development,
not public production deployment.

## Project Structure

```text
saray-restaurant/
│
├── docs/
│   └── menu.xlsx
│
├── scripts/
│   └── browser_smoke.py
│
├── saray_restaurant/
│   ├── manage.py
│   ├── locale/
│   │
│   ├── saray_restaurant/
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── wsgi.py
│   │
│   ├── saray_menu/
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── admin.py
│   │   ├── urls.py
│   │   ├── jalali.py
│   │   ├── migrations/
│   │   ├── management/
│   │   ├── data/
│   │   ├── templates/
│   │   ├── static/
│   │   └── tests/
│   │
│   ├── reservations/
│   └── studio/
│
├── requirements.txt
├── requirements-test.txt
├── .gitignore
└── README.md
```

The tree highlights the main source files and directories.

## Managing Restaurant Content

Daily restaurant operations can be managed through the
Persian Django admin panel.

| Task | Admin Section |
|---|---|
| Update prices | غذاها |
| Mark dishes unavailable | غذاها |
| Feature a dish | غذاها |
| Upload dish photographs | Individual dish editor |
| Manage sizes and variants | اندازه‌ها / انواع |
| Update contact information | تنظیمات سایت |
| Change opening hours | تنظیمات سایت |
| Manage social links | تنظیمات سایت |
| Enable or disable reservations | تنظیمات سایت |
| Publish announcements | تنظیمات سایت |
| Manage customer bookings | رزروها |

### Menu Data Import

The original restaurant menu is available in:

[`docs/menu.xlsx`](docs/menu.xlsx)

The spreadsheet was converted into a JSON seed file:

```text
saray_restaurant/saray_menu/data/menu_seed.json
```

To reload the original menu:

```bash
python manage.py import_menu
```

> [!WARNING]
> Importing the seed menu again overwrites existing prices
> and text changed through the administrative interface.
> Back up the database before performing a reset.

### Map Configuration

Restaurant coordinates can be configured through site settings
to enable an embedded map.

When coordinates are unavailable, the website provides
address-search links for supported map services.

## Testing

The repository includes Django tests and Playwright-based
browser smoke checks.

### Django System Checks

From the directory containing `manage.py`:

```bash
python manage.py check
```

### Automated Django Tests

```bash
python manage.py test
```

### Browser Testing

From the repository root, with the virtual environment active:

```bash
python -m pip install -r requirements-test.txt
python -m playwright install firefox
```

Start the Django development server in a separate terminal.

Then, from the repository root:

```bash
python scripts/browser_smoke.py --base-url http://127.0.0.1:8000
```

### Browser Test Coverage

The browser checks are designed to verify:

- Responsive layouts from 320px to 1440px.
- Absence of unintended horizontal scrolling.
- Broken image detection.
- JavaScript error detection.
- Mobile navigation.
- Menu search and filters.
- Dish detail dialogs.
- Reservation form validation.

Generated screenshots are stored in:

```text
.test-output/
```

To include reservation submission:

```bash
python scripts/browser_smoke.py \
  --base-url http://127.0.0.1:8000 \
  --submit-reservation
```

> [!IMPORTANT]
> The submission option creates a reservation record.
> Run it against a development or test database.

The presence of automated tests does not imply that every
test has passed on every supported environment.

## Deployment

The application supports environment-based production
configuration and WSGI deployment.

### Environment Variables

| Variable | Purpose |
|---|---|
| `DJANGO_DEBUG` | Set to `0` in production |
| `DJANGO_SECRET_KEY` | Required production secret |
| `DJANGO_ALLOWED_HOSTS` | Allowed domain names |
| `DJANGO_CSRF_TRUSTED_ORIGINS` | Trusted HTTPS origins |
| `DJANGO_SQLITE_PATH` | Optional local SQLite database location |
| `DATABASE_URL` / `POSTGRES_URL` | Separate PostgreSQL connection for cloud deployment |
| `SARAY_PORTFOLIO_DEMO` | Read-only showcase mode; defaults to enabled on Vercel |
| `DJANGO_ADMIN_USER` | Optional administrator username |
| `DJANGO_ADMIN_PASSWORD` | Optional administrator password |
| `DJANGO_SECURE_SSL_REDIRECT` | HTTPS redirection |
| `DJANGO_HSTS_SECONDS` | HSTS configuration |
| `DJANGO_TRUSTED_PROXY_COUNT` | Number of trusted reverse proxies |
| `DJANGO_SERVE_MEDIA` | Enable Django media serving when required |
| `RESERVATION_NOTIFY_EMAIL` | Optional booking notification recipient |
| `DJANGO_EMAIL_*` | SMTP and email configuration |

Production credentials must be stored securely outside
version control.

### Production Preparation

From the directory containing `manage.py`:

```bash
python manage.py migrate
python manage.py collectstatic --noinput
python manage.py check --deploy
```

### WSGI Server

For Linux-based deployment, Gunicorn can be installed
separately:

```bash
python -m pip install gunicorn
gunicorn saray_restaurant.wsgi:application
```

A reverse proxy such as Nginx or Caddy can be configured
for HTTPS termination and media delivery.

Static files are served through WhiteNoise when production
settings are enabled.

### Deployment Architecture

```mermaid
flowchart LR
    A[Web Browser] -->|HTTPS| B[Reverse Proxy]
    B --> C[WSGI Server]
    C --> D[Django Application]
    D --> E[(SQLite)]
    D --> F[Media Storage]
    D --> G[WhiteNoise Static Assets]
    D --> H[Optional SMTP Service]
```

This diagram illustrates a suggested deployment topology,
not a claim that the application is currently hosted
using this exact configuration.

## Backup & Maintenance

Persistent application data includes:

- SQLite database.
- Uploaded dish photographs.
- Reservation records.
- Administrative content changes.
- Restaurant configuration.

Back up the database and media directory regularly.

Before public deployment, verify that database files,
customer information, credentials, and private uploads
are excluded from version control.

## Technical Challenges

### Persian Localization

Supporting Persian text requires more than translating
interface labels.

The application addresses RTL layouts, Persian and Arabic
character variations, localized telephone numbers,
calendar conversion, and regional formatting conventions.

### Dynamic Content Management

Restaurant menus change frequently.

Database-driven content allows restaurant staff to update
prices, photographs, availability, and business information
without modifying application source code.

### Reservation Data Integrity

The reservation system uses field validation, unique
identifiers, database indexes, and transaction-based
identifier creation to support consistent booking records.

### Database Administration

Data Studio provides a unified interface for inspecting
and modifying supported database records while preserving
validation and administrative history.

### External Dependency Reduction

Locally hosted frontend resources reduce reliance on
external font, script, and icon delivery services.

## Known Limitations

- SQLite is suitable for smaller deployments, but higher
  concurrent write workloads may require PostgreSQL.
- The default local-memory cache is process-local.
  Multi-worker deployments may require shared caching
  for consistent rate limiting.
- Formal load-testing results have not been published.
- Independent penetration testing has not been documented.
- Some photographs are illustrative stock images rather
  than photographs of the restaurant's actual dishes.
- Production availability depends on hosting, network
  configuration, and operational maintenance.

## Future Improvements

Potential enhancements for future development:

- [x] PostgreSQL configuration for the portfolio deployment
- [ ] Redis-backed shared caching
- [ ] Docker-based deployment
- [ ] Automated CI testing with GitHub Actions
- [ ] Reservation capacity management
- [ ] Automated backup and recovery workflows
- [ ] Structured application monitoring
- [ ] Performance and load testing
- [ ] Expanded security testing
- [ ] Restaurant analytics dashboard
- [x] Read-only public demonstration environment
- [ ] Additional accessibility testing

These items represent proposed improvements rather than
currently implemented features.

## Developers

Saray Restaurant is a collaborative software development
project.

<table align="center">
<tr>
<td align="center" width="50%">
<a href="https://github.com/sina-rezghian">
<img src="https://github.com/sina-rezghian.png" width="100" alt="Sina Rezghian"/>
<br/>
<strong>Sina Rezghian</strong>
</a>
<br/>
Co-developer
<br/><br/>
<a href="https://github.com/sina-rezghian">
<img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github"/>
</a>
<a href="https://sina-rezghian.github.io/">
<img src="https://img.shields.io/badge/Portfolio-84CC16?style=flat-square"/>
</a>
<a href="https://www.linkedin.com/in/sina-rezghian-7637b1191/">
<img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin"/>
</a>
</td>
<td align="center" width="50%">
<a href="https://github.com/AmirHossein143">
<img src="https://github.com/AmirHossein143.png" width="100" alt="AmirHossein"/>
<br/>
<strong>AmirHossein</strong>
</a>
<br/>
Co-developer
<br/><br/>
<a href="https://github.com/AmirHossein143">
<img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github"/>
</a>
</td>
</tr>
</table>

The project evolved through collaborative development,
including frontend implementation, menu data preparation,
interface refinements, and subsequent Django application
development.

Individual contributions can be explored through the
repository's commit history.

## Photo Credits

Illustrative photographs are sourced from Wikimedia Commons.

Individual image credits and applicable licenses are
available through the website's `/credits/` page.

Restaurant staff can replace illustrative photographs
with original images through the admin panel.

## License

A software license has not yet been specified in this
repository.

Third-party assets remain subject to their respective
licenses and attribution requirements.

## References

- [Django Documentation](https://docs.djangoproject.com/)
- [Python Documentation](https://docs.python.org/3/)
- [SQLite Documentation](https://www.sqlite.org/docs.html)
- [Playwright for Python](https://playwright.dev/python/)
- [WhiteNoise Documentation](https://whitenoise.readthedocs.io/)
- [Pillow Documentation](https://pillow.readthedocs.io/)

---

<div align="center">

### SARAY — رستوران سارای

**Traditional hospitality. Modern software engineering.**

Built collaboratively with Python and Django.

⭐ If you find this project interesting, consider starring the repository.

</div>
