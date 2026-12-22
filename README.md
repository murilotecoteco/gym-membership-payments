
https://github.com/user-attachments/assets/83cca5b5-fa08-4273-a5f6-003ae9e02d14
# Gym Membership Payments

[![CI](https://github.com/murilotecoteco/gym-membership-payments/actions/workflows/ci.yml/badge.svg)](https://github.com/murilotecoteco/gym-membership-payments/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

A full-stack demo of recurring gym memberships: users sign up, subscribe through Stripe Checkout and manage their plan in the Stripe Billing Portal. Signed webhooks keep subscription state in sync with Supabase.

**[Live demo](https://academia-com-pagamentos.onrender.com)** · **[Source code](https://github.com/murilotecoteco/gym-membership-payments)**

> Educational project using fictitious data and Stripe **test mode**. It is not production-ready and must not store real personal or financial data. The user interface is in Brazilian Portuguese.

## VIDEO 

https://github.com/user-attachments/assets/979ed269-b690-4321-af5c-c1ff49072bed

## Features










- Sign-up, login and password recovery with Supabase Auth
- Monthly, quarterly, semiannual and annual plans
- Subscription checkout with Stripe Checkout
- Self-service card, invoice and cancellation management with Stripe Billing Portal
- "My account" page with plan status and next billing or end date
- Webhook handling for activation, updates, cancellation and failed payments

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | HTML, CSS, vanilla JavaScript |
| Backend | Node.js, Express 5 |
| Auth and database | Supabase (PostgreSQL) |
| Payments | Stripe |
| Validation and security | Zod, Helmet, express-rate-limit |
| Logging | Pino |
| Testing and CI | Jest, Supertest, GitHub Actions |
| Hosting | Render |

## How it works

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Express API
    participant St as Stripe
    participant DB as Supabase
    B->>S: POST /create-checkout-session (JWT, plan_id)
    S->>DB: Validate JWT
    S->>St: Create Checkout Session
    S-->>B: Checkout URL
    B->>St: Pay
    St->>S: Signed webhook
    S->>DB: Upsert payment and subscription
```

### Design decisions

- **Webhooks are the source of truth.** The success page redirect is not treated as proof of payment.
- **The client never sends a price.** It sends a `plan_id`, checked against a server-side allowlist.
- **Identity comes from the verified JWT**, not from a `user_id` in the request body.
- **Redelivered events are safe.** Payments are upserted by `session_id` and subscriptions by `user_id`.
- **Out-of-order events are handled.** On `customer.subscription.updated`, the server fetches the current subscription from Stripe instead of trusting the event snapshot.
- **Failures trigger retries.** Failed subscription writes return HTTP 500, so Stripe redelivers the event.

## API

| Method | Route | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/create-checkout-session` | JWT | Starts checkout. Body: `{ "plan_id": "mensal" }` |
| `GET` | `/minha-assinatura` | JWT | Returns the user's subscription |
| `POST` | `/create-portal-session` | JWT | Opens the Billing Portal |
| `POST` | `/webhook` | Stripe signature | Receives Stripe events |

Plan IDs are `mensal` (monthly), `trimestral` (quarterly), `semestral` (semiannual) and `anual` (annual). Checkout and portal routes are limited to 10 requests per minute per IP.

## Getting started

### Prerequisites

- Node.js 20+
- A Supabase project
- A Stripe account in test mode
- [Stripe CLI](https://docs.stripe.com/stripe-cli) for local webhooks

### 1. Install

```bash
git clone https://github.com/murilotecoteco/gym-membership-payments.git
cd gym-membership-payments
npm install
cp .env.example .env
```

### 2. Set up Supabase

Run this in the SQL editor. The unique constraints on `session_id` and `user_id` are required by the upserts in `server.js`:

```sql
create table payments (
  id         uuid primary key default gen_random_uuid(),
  session_id text unique,
  email      text,
  amount     integer,
  created_at timestamp default now(),
  status     text,
  user_id    uuid
);

create table subscriptions (
  id                     uuid primary key default gen_random_uuid(),
  user_id                uuid unique,
  status                 text,
  updated_at             timestamp default now(),
  plan                   text,
  stripe_session_id      text,
  stripe_subscription_id text,
  stripe_customer_id     text,
  current_period_start   timestamptz,
  current_period_end     timestamptz,
  canceled_at            timestamptz,
  cancel_at_period_end   boolean not null default false
);

-- Writes happen only on the server (the service role bypasses RLS).
alter table payments enable row level security;
alter table subscriptions enable row level security;

create policy "User can view own payments" on payments
  for select to authenticated using (auth.uid() = user_id);

create policy "User can view own subscription" on subscriptions
  for select to authenticated using (auth.uid() = user_id);
```

Then:

1. Replace the project URL and anon key in `public/supabase.js` with your own. They must belong to the same project as `SUPABASE_URL`.
2. Add `http://localhost:3000/redefinir-senha.html` under **Authentication > URL Configuration > Redirect URLs**.

### 3. Set up Stripe

1. Create one recurring price for each plan and copy the price IDs into `.env`.
2. Enable the Customer Portal in the Dashboard.
3. Forward webhooks and copy the printed `whsec_...` value into `.env`:

```bash
stripe listen --forward-to localhost:3000/webhook
```

For a deployed app, register `https://<your-domain>/webhook` with these events:

- `checkout.session.completed`
- `customer.subscription.updated`
- `customer.subscription.deleted`
- `invoice.payment_failed`

### 4. Run

```bash
npm start
```

Open `http://localhost:3000`.

### Test cards

Use any future expiry date and any valid CVC. See [Stripe's testing docs](https://docs.stripe.com/testing) for more scenarios.

| Scenario | Number |
| --- | --- |
| Successful payment (Visa) | `4242 4242 4242 4242` |
| Successful payment (Mastercard) | `5555 5555 5555 4444` |
| Declined payment | `4000 0000 0000 0002` |

## Testing

```bash
npm test
```

Tests run offline with mocked Stripe and Supabase clients, so no credentials are needed. They cover authentication, plan validation, webhook signature rejection, error responses and utility functions. The success paths of the webhook handlers are not covered yet.

## Project structure

```text
├── public/              # Static frontend
├── tests/               # Unit and integration tests, Supabase mock
├── __mocks__/           # Stripe mock
├── server.js            # Express API and webhook handlers
├── supabaseClient.js    # Server-side Supabase client
├── utils.js             # Shared helpers
├── .env.example
└── .github/workflows/   # CI
```

## Limitations

- Not prepared for real payments: no monitoring, alerting, backups, anti-fraud controls or incident process.
- Free hosting and database tiers may sleep or pause after inactivity, so the first request to the live demo can be slow.

## Roadmap

- [ ] Tests for webhook handler success paths
- [ ] Admin dashboard
- [ ] Payment history page

## License

[MIT](LICENSE)
