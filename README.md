# SpendAI: AI-Powered Expense Tracker

SpendAI is a full-stack personal finance app. Log expenses in plain English, track every account and card in one place, and ask an AI assistant questions about your spending.

**Live demo:** https://ai-expense-tracker-fe-zeta.vercel.app

> The first load can take about a minute while the free backend wakes up.

> **Example:** type *"I spent 200 rs on Blinkit"* and SpendAI parses the amount, merchant and category and records the transaction for you.

## Screenshots

| Landing Page | Dashboard |
| :---: | :---: |
| ![Landing Page](./extras/screenshots/ai-expense-tracker-01.png) | ![Dashboard](./extras/screenshots/ai-expense-tracker-02.png) |

## Features

- **Natural-language logging**: add transactions by typing a sentence instead of filling a form.
- **Dashboard**: live balance, monthly spending trend, category breakdown and recent transactions.
- **AI assistant**: chat about your finances ("Where did I spend most?", "What is my daily burn?").
- **AI insights**: automatically generated observations about your spending.
- **Accounts and cards**: manage bank accounts, debit and credit cards, and a cash balance separately.
- **Transactions**: income, expense and transfers, with filtering and pagination.
- **Onboarding flow**: set preferences, cash balance and accounts on first login.
- **Responsive dark UI**: desktop sidebar and a mobile navigation drawer.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 16 (App Router) |
| UI | React 19, Tailwind CSS 4, Lucide icons |
| Language | TypeScript |
| State | Zustand |
| Forms and validation | React Hook Form, Zod |
| Backend | Spring Boot, PostgreSQL, Flyway, JWT (see the backend repo) |
| AI | Groq API through Spring AI |

## Prerequisites

- **Node.js 20.9 or newer** and npm
- The **SpendAI backend** running locally or deployed:
  [ai-expense-tracker-be](https://github.com/PawanPawar0101/ai-expense-tracker-be)

## Getting Started

### 1. Clone and install

```bash
git clone https://github.com/PawanPawar0101/ai-expense-tracker-fe.git
cd ai-expense-tracker-fe
npm install
```

### 2. Configure the environment

Create a `.env.local` file in the project root:

```env
NEXT_PUBLIC_API_URL=http://localhost:8080/api
```

If you leave this out, the app falls back to `http://localhost:8080/api`.

### 3. Start the backend

Follow the setup steps in the backend README. The API must be reachable at the URL above.

### 4. Run the app

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000), register an account and complete onboarding.

> The backend only allows requests from `http://localhost:3000` by default (CORS), so keep the dev server on that port.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm start` | Run the production build |
| `npm run lint` | Run ESLint |

## Project Structure

```
app/           Routes: auth, onboarding, dashboard (transactions, analytics, settings)
components/    UI components grouped by feature
service/       API client and per-feature service modules
store/         Zustand stores (auth, dashboard)
types/         TypeScript DTOs
validations/   Zod schemas
proxy.ts       Route protection and redirects based on auth state
```

## Deployment

The frontend is deployed on [Vercel](https://vercel.com). Set one environment variable in the project settings:

```env
NEXT_PUBLIC_API_URL=https://ai-expense-tracker-be-qz4q.onrender.com/api
```

The backend runs on [Render](https://render.com) with a [Neon](https://neon.com) Postgres database. On the backend, set `APP_URL` to the exact URL of the deployed frontend (no trailing slash) so CORS allows it.

## Acknowledgements

Based on the open-source SpendAI tutorial project by Coding Streams.