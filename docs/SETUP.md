# Setup guide

Do the steps in the [README](../README.md) first. This guide sets up the database and the first admin

## Set up the database

1. Make a new project in Supabase
2. Open **SQL Editor**
3. Run `supabase/schema.sql` to make the tables and access rules
4. Run `supabase/seed.sql` to add a sample shop and products

Only run the file in `supabase/migrations/` if your database is older than 20 March 2026 and has no `shops` table

## Make the first admin

1. Open `supabase/create-admin.mjs` and change `SUPABASE_URL` to your own project URL
2. Copy the `service_role` key from your Supabase project settings
3. Run this with your own values

```bash
node supabase/create-admin.mjs <service_role_key> <email> <password> "<name>" "The Cakeifyy"
```

The last value is the shop name. Keep it as `The Cakeifyy` to use the sample shop. A new name makes a new shop

Use a strong password. Never write a real login in this repo

## Add more staff

Sign in as an admin, open **Team** and add an employee. Pick Admin or Cashier as the role

## Share your local app for a review

Install `cloudflared` and run this while the app is running

```bash
cloudflared tunnel --url http://localhost:3000
```

It prints a public link. Anyone with the link can open the login page until you press `Ctrl+C`
