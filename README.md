# Finova

A personal finance manager for accounts, categories and transactions. Built with Next.js, Prisma and MongoDB.

[Open the live site](https://finova-hazel.vercel.app)

## Quick start (local)

1. Install dependencies

```bash
npm install
```

2. Copy the example env and update values

```powershell
copy .env.example .env
# then open .env and set DATABASE_URL and NEXTAUTH_SECRET
```

3. Generate Prisma client (postinstall normally runs this automatically):

```bash
npm run postinstall
```

4. Seed demo data (creates demo users, accounts, categories, transactions)

```bash
npm run seed
```

5. Start the dev server:

```bash
npm run dev
```

Open http://localhost:3000 and sign in using demo credentials below.

## Demo users

The seeder creates the following demo accounts:

- Demo user

  - Email: demo@finova.test
  - Password: demopassword

- Admin user
  - Email: admin@finova.test
  - Password: adminpassword

These are for local/demo use only. Do not use these credentials in production.

## Seeder

- Seeder file: `prisma/seed.js`
- Seed data: `prisma/seed-data.json`

The seeder is idempotent for existing users (it will skip users with the same email).

To re-seed from scratch: drop your development DB (Mongo) and run `npm run seed` again.

## Environment variables

Copy `.env.example` to `.env` and set at minimum:

- DATABASE_URL — MongoDB connection string
- NEXTAUTH_SECRET — secure random string for NextAuth

## Troubleshooting

- If `npm run seed` errors about Prisma Client, run `npx prisma generate` and ensure `.env` is set.
- The seeder uses `bcryptjs` (already in dependencies) for hashing demo passwords.
