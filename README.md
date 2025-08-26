# FloorPro (Next.js 14 + Supabase)

## Prereqs
- Node 18+ and PNPM or NPM
- A Supabase project (copy your Project URL + anon key)

## Setup
1. Create the project
   ```bash
   npx create-next-app@latest floorpro --ts --eslint --tailwind --app --import-alias "@/*"
   cd floorpro
   ```
2. Install deps
   ```bash
   npm i @supabase/supabase-js @supabase/ssr clsx
   ```
3. Copy these files into your repo (overwriting existing as needed).
4. Env vars
   - Copy `.env.example` → `.env.local` and fill values.
5. Supabase DB: open SQL editor and run the SQL below.
6. Run dev
   ```bash
   npm run dev
   # open http://localhost:3000
   ```
7. Sign in
   - Use your email on `/login` to receive a magic link → redirects to `/leads`.
8. Create your first lead on `/leads`.

## Deploy
- Push to GitHub → import repo into Vercel → set env vars → deploy.

## SQL (paste into Supabase SQL editor)
```sql
create extension if not exists pgcrypto;

create table if not exists public.profiles (
  id uuid primary key references auth.users(id) on delete cascade,
  full_name text,
  created_at timestamptz default now()
);

create table if not exists public.leads (
  id uuid primary key default gen_random_uuid(),
  created_at timestamptz not null default now(),
  customer_name text not null,
  phone text,
  source text,
  status text not null default 'new',
  created_by uuid not null references auth.users(id) on delete cascade
);

alter table public.profiles enable row level security;
alter table public.leads enable row level security;

create policy "profiles_self" on public.profiles
  for all using (auth.uid() = id) with check (auth.uid() = id);

create policy "leads_select_own" on public.leads
  for select using (auth.uid() = created_by);
create policy "leads_insert_own" on public.leads
  for insert with check (auth.uid() = created_by);
create policy "leads_update_own" on public.leads
  for update using (auth.uid() = created_by) with check (auth.uid() = created_by);
create policy "leads_delete_own" on public.leads
  for delete using (auth.uid() = created_by);
```
