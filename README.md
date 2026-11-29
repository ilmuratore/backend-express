<div align="center">

![Backend Express — illustrative library API diagram](assets/banner.svg)

# Backend Express · Biblioteca

**A REST API for library users, books and loans, built with Node.js, Express and PostgreSQL.**

[![Node.js](https://img.shields.io/badge/Node.js-Backend-43853D?logo=nodedotjs&logoColor=white)](package.json)
[![Express](https://img.shields.io/badge/Express-5.2.1-35474E?logo=express&logoColor=white)](package.json)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white)](config/db.js)
[![JWT](https://img.shields.io/badge/Auth-JWT-A57553)](middleware/auth.js)

[Portfolio case study](https://ilmuratore.github.io/portfolio/projects/backend-express/) · [Postman collection](test_postman/collection.json)

</div>

## Overview

**Backend Express** is an educational API for a library-management scenario. It manages registered users, books and loans using a PostgreSQL database, with authentication and role-based authorization handled by middleware.

Requests flow from **routes** to **controllers**, **services** and **database models**, keeping validation and application rules separate from HTTP wiring.

> [!NOTE]
> This is a demonstration backend, not a public production service. The banner is an illustration and not a screenshot. No automated test suite is provided by the current package scripts.

## Features

| Area | Current implementation |
| --- | --- |
| **Accounts** | Registration, login, user records and admin-specific operations. |
| **Authentication** | JWT, password hashing and role-based access middleware. |
| **Books** | CRUD operations, lookup by ISBN and input validation. |
| **Loans** | Issue, list, return and delete book loans; derive the borrower from the authenticated request. |
| **CSV import** | Administrator-only book import through multipart upload. |
| **Security middleware** | Helmet, rate limiting, validation, upload limits and centralized error handling. |
| **Database** | PostgreSQL connection pool; tables initialized before the server starts. |

## Technology stack

**Node.js** · **Express 5** · **PostgreSQL / pg** · **bcrypt** · **jsonwebtoken** · **express-validator** · **Multer** · **Helmet** · **express-rate-limit**

## Architecture

```text
HTTP client / Postman
     │
     ▼
Express entry (index.js)
     │
     ├── Helmet / rate limiting / JSON body
     ├── JWT authentication / authorization
     ▼
routes/ ── controller/ ── services/ ── models/
                                            │
                                            ▼
                                      PostgreSQL (pg)
```

```text
backend-express/
├── config/db.js               # PostgreSQL pool
├── controller/                # HTTP request handling
├── middleware/                # Auth, errors, uploads, validation, seeding
├── models/                    # SQL access
├── routes/                    # Endpoint routing
├── services/                  # Application rules
├── test_postman/              # Manual API collection
├── index.js                   # Server start
├── package.json
└── .env.example
```

## Quick start

Requires Node.js/npm and a running PostgreSQL instance. Create an **isolated development database** named `biblioteca`.

```bash
git clone https://github.com/ilmuratore/backend-express.git
cd backend-express
npm install
```

Copy `.env.example` to `.env` and configure:

| Variable | Purpose |
| --- | --- |
| `PORT` | Express port (example: `3000`) |
| `DB_HOST`, `DB_PORT`, `DB_NAME` | PostgreSQL server and database |
| `DB_USER`, `DB_PASSWORD` | PostgreSQL account |
| `JWT_SECRET` | **Generate a fresh, unpredictable secret for every environment** |
| `JWT_EXPIRES_IN` | Token lifetime, for example `1h` |
| `NODE_ENV` | `development` for optional local admin seeding |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Optional credentials for initial local admin seeding |

> [!WARNING]
> The tracked `.env.example` currently contains a sample JWT secret. **Do not reuse it**. Generate a new secret, keep `.env` untracked, and rotate any secret ever used outside a disposable demo. The admin seeder runs only with `NODE_ENV=development` and valid admin credentials; an empty database needs an administrator created before protected operations can be tested.

Start the server:

```bash
npm start
```

For a configured local setup, request `GET http://localhost:3000/` to check whether the server responds.

### API groups

| Route prefix | Purpose | Access |
| --- | --- | --- |
| `POST /api/utente/registra` | Register | Public, rate-limited |
| `POST /api/utente/login` | Login | Public, rate-limited |
| `/api/utente` | User management | JWT, some admin-only |
| `/api/libri` | Book CRUD / ISBN search | JWT, mutations partly admin-only |
| `/api/prestiti` | Issue and return loans | JWT, some admin-only |
| `POST /api/import/importLibri` | Import a CSV file | Admin only |

See [the Postman collection](test_postman/collection.json) for manual request examples.

## Testing and limits

`package.json` currently defines a placeholder `npm test` script that exits with an error; **there is no passing automated test suite to claim**. Use an isolated PostgreSQL database and the Postman collection to inspect endpoint behavior.

The Express application sets a CORS origin for `http://localhost:5173`. Review CORS, authentication, secrets, SQL schema and error handling before deploying to a public environment. The database is initialized at server startup rather than through a dedicated migration system.

## License and author

The package metadata declares **ISC**; no separate `LICENSE` file is currently included.

[Simone Iengo](https://github.com/ilmuratore) · [Portfolio](https://ilmuratore.github.io/portfolio/)
