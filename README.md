# Birer2.el — Product and Admin Management

A small catalogue and administration application for managing second-hand products across heating and home-appliance categories.

## Features

- Product catalogue backed by SQLite
- Category-based product filtering
- Product details and image uploads
- Admin-only management workflows
- Session endpoints for login, logout and session state
- Login-attempt tracking and temporary lockout logic
- Toast notifications and confirmation dialogs

## Data model

The documented SQLite schema includes:

- `users`: administrator account data
- `products`: title, slug, description, price, category, image path and category-specific attributes
- Login-attempt records for tracking failed authentication attempts

## Local setup

The repository's documented scripts are:

```bash
npm install
npm run migrate
npm run seed
npm start
```

The application is configured to serve the frontend and API from the same local origin (the existing documentation uses port `8000`).

## Security notes

- No administrator username or password is published in this README.
- Treat any credentials from earlier documentation or development seeds as compromised if they were ever real or reused; rotate them before use.
- Use a unique administrator password and review the authentication and session configuration before deployment.
- Do not commit local databases, uploaded private files or secrets.

## Project status

A local-business product-management prototype. Check the source and migration scripts for the exact environment requirements before deploying.
