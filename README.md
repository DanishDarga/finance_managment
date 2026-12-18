# FinanceFlow

FinanceFlow is a Node.js and Express personal finance dashboard for tracking income and expenses, reviewing monthly trends, managing savings goals, and resetting account data.

## Features

- Local email/password authentication
- Optional Google OAuth login
- Income and expense management
- Dashboard totals and monthly charts
- Savings goal tracking
- MongoDB-backed sessions

## Tech Stack

- Node.js 20.19+
- Express 5
- MongoDB and Mongoose
- Passport.js
- EJS and Bootstrap

## Getting Started

### Prerequisites

- Node.js 18 or newer
- A MongoDB database (local or MongoDB Atlas)
- A Google OAuth app if Google login is required

### Installation

```bash
npm install
cp .env.example .env
```

Edit `.env` and provide a MongoDB connection string and a strong session secret.

Generate a session secret with:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### Run Locally

```bash
npm run dev
```

Open `http://localhost:3000`.

For a production-style start:

```bash
npm start
```

## Environment Variables

| Variable | Required | Description |
| --- | --- | --- |
| `DB_URL` | Yes | MongoDB connection string |
| `SESSION_SECRET` | Yes | Secret used to sign sessions |
| `PORT` | No | HTTP port; defaults to `3000` |
| `NODE_ENV` | No | Set to `production` for secure cookies |
| `GOOGLE_CLIENT_ID` | For Google login | Google OAuth client ID |
| `GOOGLE_CLIENT_SECRET` | For Google login | Google OAuth client secret |
| `GOOGLE_CALLBACK_URL` | For Google login | OAuth callback URL |

## Google OAuth Setup

1. Create an OAuth 2.0 client in Google Cloud Console.
2. Add `http://localhost:3000/auth/google/callback` as an authorized redirect URI for local development.
3. Add the client ID and secret to `.env`.
4. Use the deployed callback URL in production.

Never commit `.env` or real credentials.

## Testing

```bash
npm test
```

## License

This project is licensed under the ISC License. See [LICENSE](LICENSE).
