# Medical MCQ Platform

Production-ready Next.js, TypeScript, Tailwind CSS, Supabase Auth/Storage, PostgreSQL, Prisma application.

## Install

```bash
npm install
cp .env.example .env
npm run db:generate
npm run db:push
npm run db:seed
npm run dev
```

## Build

```bash
npm run build
npm run start
```

## Supabase

Create a Supabase project, copy credentials to `.env`, create a public storage bucket named `question-images`, then run Prisma against the Supabase PostgreSQL connection string.
