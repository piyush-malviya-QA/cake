# Cakeifyy

Cakeifyy is a billing and stock app for a bakery. Staff can make bills, track stock and look up customers. The owner can see sales and profit and manage the team

It runs in the browser and you can install it on a phone or tablet. The live site is https://cakeifyy.vercel.app and it needs a login

## Features

1. **Billing** with product search, categories, discount and delivery charge
2. **Customer lookup** by mobile number while billing
3. **Receipts** you can print on 80mm paper or send on WhatsApp
4. **Stock** that goes down after each sale. A sale is stopped if there is not enough stock
5. **Order history** with receipts
6. **Insights** for daily sales, monthly profit and top products
7. **Team** page to add staff and see an activity log
8. **Shop settings** for the shop name, address and phone

## Who can do what

| Action | Admin | Cashier |
| --- | --- | --- |
| Make bills and see orders | Yes | Yes |
| Add and edit customers | Yes | Yes |
| See stock | Yes | Yes |
| Change products and categories | Yes | No |
| Delete orders | Yes | No |
| See Insights and Team | Yes | No |

Each shop sees only its own data. Supabase row level security checks this in the database

## Tech stack

| Part | Tool |
| --- | --- |
| App | Next.js 16, React 19 and TypeScript |
| Styling | Tailwind CSS 4 |
| Login and database | Supabase |
| Charts | Recharts |
| Offline queue | IndexedDB |

## Run it on your computer

You need Node.js 20.9 or newer and a Supabase project

```bash
git clone https://github.com/piyush-malviya-QA/cake.git
cd cake
npm install
```

Make a `.env.local` file. Git ignores this file

```
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
```

> `SUPABASE_SERVICE_ROLE_KEY` is a secret and gives full access to your data. Never commit it and never add `NEXT_PUBLIC_` to its name

Set up the database and the first admin with the [setup guide](docs/SETUP.md). Then start the app

```bash
npm run dev
```

Open http://localhost:3000

## Commands

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the app locally |
| `npm run build` | Make a production build |
| `npm start` | Run the production build |
| `npm run lint` | Check the code |

## Folders

| Path | What is inside |
| --- | --- |
| `src/app/` | Pages and API routes |
| `src/features/` | Billing, stock, customers, orders, insights and team |
| `src/components/` | Shared UI parts |
| `src/hooks/` | Data hooks |
| `src/lib/supabase/` | Supabase clients |
| `src/lib/sync/` | Offline queue |
| `supabase/` | Database schema, sample data and admin script |

## Known limits

1. Billing needs internet. Only changes to products, categories and customers wait in a queue when you are offline
2. Order history loads the latest 100 orders
3. There are no automated tests yet
4. `npm run lint` shows 5 errors that still need a fix

## License

No license has been added yet, so all rights are reserved
