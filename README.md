# Hybrid Kodr — Subscription & Admin Dashboard (`bypass`)

**Admin & User Portal for Subscription Management**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Next.js](https://img.shields.io/badge/Next.js-App_Router-black.svg)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6.svg)](https://www.typescriptlang.org/)

A full-stack Next.js subscription management dashboard featuring an admin panel (`/dashboard`) and a user portal (`/user`) with Discord OAuth, `iron-session` authentication, bulk subscription actions, resource downloads, tutorials, and activity logs.

---

## Features

- **Admin Dashboard (`/dashboard`)**:
  - Subscription table powered by `@tanstack/react-table` with search, filtering, and statistics cards.
  - Create, edit, and bulk-update/bulk-delete subscriptions (`/api/subscriptions/*`).
  - View audit trail via `/api/activity-logs`.
- **User Portal (`/user`)**:
  - Manage UID (`/api/user/uid`), browse resources (`/api/user/resources`), view tutorials (`/user/tutorials`), and access downloads (`/user/download`).
- **Authentication**:
  - Credential login and Discord OAuth flow (`/api/auth/login`, `/api/auth/discord`, `/api/auth/discord/callback`, `/api/auth/session`, `/api/auth/logout`) secured with `iron-session` and `bcryptjs`.

---

## Requirements

- Node.js 18+
- npm 9+

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/lokeshpkz/bypass.git
   cd bypass
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   Create a `.env` file with your session secret, database settings, and Discord OAuth credentials (never commit `.env`).

4. **Initialize database & run dev server**
   ```bash
   npm run init-db
   npm run dev
   ```

### Useful Scripts

- `npm run build` — Build for production.
- `npm start` — Start the production server.
- `npm run lint` — Run Next.js ESLint checks.
- `npm run format` / `npm run format:check` — Format or verify code with Prettier.

---

## Contributing & Security

- Review [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for contribution guidelines.
- Report any security issues privately using [SECURITY.md](SECURITY.md).

## License

Licensed under the [MIT License](LICENSE).
