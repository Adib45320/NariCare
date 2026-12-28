# NariCare (নারীCare)

A web app for monthly delivery of sanitary pads in Bangladesh. Customers pick a brand, quantity and delivery date, subscribe, and manage it from a dashboard. It also has a simple period tracker.

## What it does

**For customers**
- Order once or subscribe monthly
- Pay by bKash or Nagad with a transaction ID, or choose cash on delivery
- Change products, delivery date or address from the dashboard
- Log period dates and see an estimate of the next one

**For admins**
- See users, orders and subscriptions
- Check payments and update subscription status
- Manage products and stock

## How the period estimate works

It is the last start date plus the cycle length, or 28 days if none is given. There is no AI in it, and it isn't medical advice.

## Who can see what

Access is enforced in the database with Supabase row level security. Customers can only read their own profile, cycle dates, orders and subscriptions. Admin access comes from a separate roles table. The rules are in [`supabase/`](supabase).

## Built with

- React, TypeScript and Vite
- Tailwind CSS and shadcn/ui
- Supabase for sign-in, the Postgres database and access rules

## Run it

You need Node 18 or newer and a Supabase project.

```bash
npm install
npm run dev
```

1. Run `supabase/combined_migrations.sql` in your project's SQL editor.
2. Put your project's values in `.env`: `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY` and `VITE_SUPABASE_PROJECT_ID`.

## Not done yet

- Reminders. The preferred payment date is saved, but nothing is sent.
- A payment gateway. An admin checks bKash and Nagad payments by hand, and card payments aren't connected.

## Author

Adib Syed, BSc CSE student at AIUB, Dhaka. Built with help from AI coding tools.
