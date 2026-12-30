# New Vision — Full-Stack Web Application

![Laravel](https://img.shields.io/badge/Laravel-11-FF2D20?logo=laravel&logoColor=white) ![React](https://img.shields.io/badge/React-UI-61DAFB?logo=react&logoColor=20232A) ![Inertia.js](https://img.shields.io/badge/Inertia.js-Adapter-9553E9) ![Vite](https://img.shields.io/badge/Vite-Build-646CFF?logo=vite&logoColor=white)

New Vision is a full-stack web application built with Laravel, React, and Inertia.js. It brings multiple user-facing and administrative workflows into a single application, including social features, commerce-oriented functionality, and management interfaces.

## Project highlights

- **Social features:** user-facing workflows for community and content interaction.
- **Online store functionality:** product and commerce-oriented application flows.
- **Administration interface:** centralized management screens for application operations.
- **Single application experience:** React pages connected to Laravel through Inertia.js.
- **Interactive UI:** reusable React components and motion-oriented interface elements.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Backend | PHP 8.2+, Laravel 11 |
| Frontend | React, Inertia.js |
| Build tooling | Vite 6 |
| Styling | Tailwind CSS |
| UI and interaction | Headless UI, Heroicons, Framer Motion |
| Additional integrations | Laravel Sanctum, Socialite, Reverb, Twilio SDK |

## Architecture

The application uses Laravel for server-side application logic and routing, with Inertia.js connecting backend routes to React-powered pages.

```text
.
├── app/             # Laravel application code
├── routes/          # Web and application routes
├── resources/
│   └── js/          # React pages and frontend components
├── database/        # Migrations, factories and seeders
└── public/          # Public assets and Vite build output
```

## Getting started

### Requirements

- PHP 8.2+
- Composer
- Node.js and npm
- A database supported by the Laravel configuration

### Install dependencies

```bash
composer install
npm install
```

### Configure the environment

```bash
cp .env.example .env
php artisan key:generate
```

Set the database connection and any required integration credentials in `.env`, then run:

```bash
php artisan migrate
```

### Run locally

```bash
npm run dev
php artisan serve
```

For a production asset bundle:

```bash
npm run build
```


## Application architecture

```mermaid
flowchart LR
    U[User] --> R[React pages]
    R <--> I[Inertia.js]
    I <--> L[Laravel application]
    L --> DB[(Configured database)]
```

## Engineering focus

This project demonstrates full-stack development with Laravel and React, server-driven page composition through Inertia.js, application feature integration, and the construction of administrative and user-facing workflows.

## Project status

A development project. Review the source code and configuration before deploying it to a production environment.

---

Built by [Achraf Fergal](https://github.com/achraf-fergal).
