# BUILD-PROMPT.md — Driving the KaysRecipes Build with Claude Code

> A copy-paste playbook for building KaysRecipes end-to-end using **Claude Code** (the CLI).
> Use it alongside `CLAUDE.md` (which lives at the repo root and gets loaded automatically every session).

---

## 0. One-time setup

Install Claude Code (requires Node 18+):

```bash
npm install -g @anthropic-ai/claude-code
claude --version
```

Sign in:

```bash
claude          # then run /login on first launch
```

If she'd like a clean way to update later: `claude update` (or `npm i -g @anthropic-ai/claude-code` again).

Also confirm she has:
- Node 20 LTS, Git, GitHub CLI (`gh`)
- A GitHub account, a Supabase account, a Vercel account
- A new empty GitHub repo named `kaysrecipes`

---

## 1. How to use this file

Each phase below is a chunk of work. The pattern is:

1. **Open Claude Code in the project root** (`cd kaysrecipes && claude`).
2. **Paste the prompt.** Read what Claude proposes; if it's a multi-file change it should plan first.
3. **Approve / modify the plan.** Don't accept edits blindly.
4. **Let it run** the tools it needs (file edits, npm commands, git commands).
5. **Verify locally** — run the app, click around.
6. **Commit** with a conventional message and push.
7. **Open a PR**, watch CI, merge.

Useful Claude Code commands inside the session:
- `/init` — bootstrap a starter `CLAUDE.md` (skip this; we already have a good one)
- `/memory` — view or edit memory files
- `/clear` — reset conversation context (use between unrelated phases to keep context clean)
- `/cost` — see token usage for the current session
- Shift-Tab (twice) — toggle **plan mode** (Claude proposes; doesn't write until approved). Use this for big steps.

Rule of thumb: **`/clear` between phases.** Each phase below should start with a clean slate so context stays focused.

---

## 2. Project rules I assume are already in place

Before starting, the repo root should contain:
- `CLAUDE.md` (the project memory file — see the companion file)
- An empty git repo connected to GitHub
- `.gitignore` with `node_modules`, `.next`, `.env.local`, `.vercel`

If it doesn't, do **Phase 1** first.

---

## Phase 1 — Bootstrap the project

> Goal: a working Next.js + Tailwind + TS skeleton, pushed to GitHub, running locally.

**Run before opening Claude Code:**

```bash
npx create-next-app@latest kaysrecipes \
  --typescript --tailwind --app --eslint --src-dir=false --import-alias="@/*"
cd kaysrecipes
git init && git add -A && git commit -m "chore: initial scaffold from create-next-app"
gh repo create kaysrecipes --public --source=. --remote=origin --push
```

Now drop `CLAUDE.md` into the repo root, commit it:

```bash
git add CLAUDE.md
git commit -m "docs: add CLAUDE.md project memory"
git push
```

Open Claude Code:

```bash
claude
```

**Prompt 1.1 — verify the scaffold and lock in conventions:**

> Read `CLAUDE.md` and the current state of the project. Then:
>
> 1. Confirm the folder structure matches the layout described in `CLAUDE.md`. If not, propose a migration plan.
> 2. Add `zod` and `@supabase/supabase-js` and `@supabase/ssr` to dependencies.
> 3. Create empty placeholder files for the folders described in `CLAUDE.md` so the structure is visible: `lib/supabase/{client,server,middleware}.ts`, `lib/recipes/{queries,mutations}.ts`, `lib/validators.ts`, `types/database.ts`. Each file should contain a one-line comment describing what goes in it. Don't implement anything yet.
> 4. Update `tsconfig.json` if needed to enforce `strict: true`.
> 5. Add `.env.local.example` with the four variables we'll need (commented).
> 6. Show me what you plan to do, then do it. Make one commit per logical step using Conventional Commits.

After: `npm run dev`, see the default page, push, open a PR if you've been on a branch (or commit straight to `main` for this bootstrap step — your call).

---

## Phase 2 — Supabase: schema, RLS, types

> Goal: a Supabase project with the schema, RLS policies, storage bucket, and generated TS types.

**Do this in the Supabase dashboard yourself first** (Claude Code can't reach Supabase for you):

1. In Supabase → SQL editor → paste and run the SQL block from the bottom of this file (Appendix A).
2. Storage → New bucket → name `recipe-images`, public read.
3. Settings → API → copy the **Project URL**, **anon key**, **service role key** into `.env.local`:

```bash
NEXT_PUBLIC_SUPABASE_URL=https://YOUR-PROJECT.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=...
SUPABASE_SERVICE_ROLE_KEY=...
SUPABASE_PROJECT_REF=YOUR-PROJECT
```

Now back in Claude Code:

**Prompt 2.1 — generate types and wire up clients:**

> We just created the Supabase schema (recipes, ingredients, steps, profiles) with RLS enabled and a public-read `recipe-images` storage bucket.
>
> Please:
> 1. Add a script to `package.json` called `db:types` that runs `npx supabase gen types typescript --project-id $SUPABASE_PROJECT_REF --schema public > types/database.ts`. Note we read the project ref from the env.
> 2. Run the script for me. If the supabase CLI isn't installed, install it as a dev dependency.
> 3. Implement `lib/supabase/client.ts` (browser client using `@supabase/ssr`'s `createBrowserClient`).
> 4. Implement `lib/supabase/server.ts` (server client using `createServerClient` with `cookies()` from `next/headers`).
> 5. Implement `lib/supabase/middleware.ts` and the root `middleware.ts` to refresh sessions on every request, per the Supabase + Next.js App Router guide.
> 6. Each client must be typed with the generated `Database` type.
>
> Plan first, then execute. Run typecheck after.

**Prompt 2.2 — auth pages:**

> Create sign-in, sign-up, and sign-out flows using Supabase Auth (email + password).
>
> - Routes: `/sign-in`, `/sign-up`, and a server action for sign-out.
> - Use Server Actions for the form submissions (no client-side fetch).
> - On successful sign-up, also insert a `profiles` row with the user's id and a `display_name` collected from the form.
> - Use Tailwind, mobile-first, food-y palette per `CLAUDE.md`.
> - Include the Java analog comment for any non-obvious React/Next idiom.
>
> Plan first.

Verify: spin up `npm run dev`, sign up, see the user appear in Supabase → Authentication → Users, and a matching row in `profiles`.

---

## Phase 3 — Recipes: lib, API, pages

> Goal: list, detail, create, edit, delete — working end-to-end with image upload.

`/clear` the conversation before starting, then:

**Prompt 3.1 — service layer:**

> Implement `lib/recipes/queries.ts` and `lib/recipes/mutations.ts`. These are the service layer — all business logic lives here, route handlers stay thin.
>
> Functions to implement:
> - `listRecipes(supabase, opts?: { search?: string; limit?: number })`
> - `getRecipe(supabase, id)` — returns recipe with nested ingredients (sorted) and steps (sorted)
> - `createRecipe(supabase, authorId, data)` — inserts recipe + ingredients + steps in a single transaction-like flow; if any insert fails, roll back by deleting the recipe
> - `updateRecipe(supabase, id, data)` — relies on RLS to enforce ownership; replaces ingredients and steps wholesale
> - `deleteRecipe(supabase, id)` — relies on RLS + cascade
>
> Also add zod schemas in `lib/validators.ts` for `CreateRecipeSchema` and `UpdateRecipeSchema`. Derive the input types from the schemas.
>
> Plan, then execute. Run typecheck.

**Prompt 3.2 — API routes:**

> Implement `app/api/recipes/route.ts` (GET list, POST create) and `app/api/recipes/[id]/route.ts` (GET, PUT, DELETE).
>
> Each handler must:
> 1. Get the supabase server client
> 2. For mutations: check `supabase.auth.getUser()`, return 401 if no user
> 3. Validate input with the relevant zod schema, return 400 with `error.flatten()` on failure
> 4. Call the lib function
> 5. Return JSON with the right status code
>
> No business logic in the route handlers.

**Prompt 3.3 — pages:**

> Build the pages:
>
> - `app/(public)/page.tsx` — homepage: grid of `RecipeCard` components, server-rendered, with a search input that uses a URL query param (`?q=`).
> - `app/(public)/recipes/[id]/page.tsx` — detail page: image, title, author display name, prep time, ingredients list, steps list. Server-rendered.
> - `app/(auth)/dashboard/page.tsx` — list of my own recipes with edit/delete actions.
> - `app/(auth)/recipes/new/page.tsx` — create form. Use a Server Action that calls `createRecipe`.
> - `app/(auth)/recipes/[id]/edit/page.tsx` — edit form, prefilled.
>
> Components:
> - `components/recipes/RecipeCard.tsx`
> - `components/recipes/RecipeForm.tsx` — handles both create and edit; dynamic ingredient/step rows (this is the one place a small client component is justified — explain why with a comment).
> - `components/ui/{Button,Input,Textarea,Label}.tsx` — minimal Tailwind primitives.
>
> Use `next/image` and `next/link` everywhere. Mobile-first. Loading and error UIs via `loading.tsx` and `error.tsx`.
>
> Plan first. After implementation, run lint, typecheck, and tell me which routes I should manually test.

**Prompt 3.4 — image upload:**

> Add image upload to the create and edit forms.
>
> - Upload happens client-side directly to Supabase Storage (`recipe-images` bucket) using the browser client, with the path `${userId}/${recipeId-or-temp-uuid}/${filename}`.
> - On successful upload, store the **public URL** in `recipes.image_url`.
> - On the create flow, since we don't have a recipe id yet, upload to a temp path and rename / move on submit (or just use a uuid as the path and store that path).
> - Add a small client component `components/recipes/ImageUploader.tsx` for this. Show a preview before submit.
>
> Walk me through your approach before writing code — there's a trade-off here and I want to understand it.

---

## Phase 4 — Deploy & CI

> Goal: live on Vercel with a CI pipeline on every PR.

**Prompt 4.1 — CI workflow:**

> Add a GitHub Actions workflow at `.github/workflows/ci.yml` that runs on every PR and push to `main`:
>
> - Checkout, setup Node 20, npm ci
> - `npm run lint`
> - `npx tsc --noEmit`
> - `npm run build` (skip if it would require Supabase env vars at build time — if so, mock them or arrange for the build to not need them)
>
> Don't add any deploy step — Vercel handles deploys via its GitHub integration.

Then **deploy via the Vercel UI** (Claude Code can't auth Vercel for you):

1. vercel.com → Import Git Repository → pick `kaysrecipes`
2. Framework: Next.js (auto-detected)
3. Add the four env vars from `.env.local` (set `NEXT_PUBLIC_*` and `SUPABASE_SERVICE_ROLE_KEY` and `SUPABASE_PROJECT_REF` — pick which environments: production + preview + development)
4. Deploy

Verify the live URL works. Sign up on production. Create a recipe. See it on the homepage.

**Prompt 4.2 — README:**

> Update `README.md` with: project description, screenshots placeholders, local setup steps (clone, env, install, dev), tech stack, link to live site, link to `CLAUDE.md`, and a one-paragraph "what I learned" section that I'll fill in.

---

## Phase 5 — Polish (pick any)

`/clear` between these. Each is its own self-contained prompt.

**Prompt 5.1 — tests:**

> Add Vitest for unit tests of `lib/recipes/*` (mock the supabase client) and Playwright for one E2E test that signs up, creates a recipe, and verifies it shows on the homepage. Wire both into the CI workflow.

**Prompt 5.2 — full-text search:**

> Replace the simple `ilike` title search with Postgres full-text search using a `tsvector` column on `recipes` updated via trigger. Update `listRecipes` to use it. Provide the SQL migration in a file under `supabase/migrations/` and tell me how to apply it.

**Prompt 5.3 — likes:**

> Add a `recipe_likes` table (composite PK on `user_id`, `recipe_id`), with RLS so users can only insert/delete their own likes and reads are public. Add a heart button on `RecipeCard` and the detail page. Show like counts. Use a Server Action for the toggle.

**Prompt 5.4 — AI recipe suggester:**

> Add a `/suggest` page where a signed-in user can type ingredients they have on hand and get recipe ideas. Call the Anthropic API server-side from a route handler. Read `ANTHROPIC_API_KEY` from env. Stream the response. Don't store anything.

---

## 3. Anti-patterns to push back on

If Claude Code suggests any of these, decline and ask why:

- **A new dependency for something Next.js or Supabase already does.** Almost always avoidable.
- **Disabling RLS** "to make the query work." That means the policy is wrong; fix the policy.
- **`useEffect` for initial data fetching** in a page component. A Server Component is the right answer 95% of the time.
- **Any `any`.** Narrow `unknown` or fix the upstream type.
- **Logic inside `route.ts`.** Move it to `lib/`.
- **A monster PR.** Split it.

---

## 4. Daily rhythm with Claude Code

1. `git pull origin main`, `git checkout -b feat/<thing>`
2. `claude` in repo root → paste a focused prompt for *one* outcome
3. Plan mode (Shift-Tab twice) for anything > a few files
4. Approve plan → let it work → review the diff
5. `npm run dev`, click around
6. `git status`, commit with a conventional message
7. Push, `gh pr create --fill`, watch CI, merge
8. End of session: ask Claude *"Summarize what we did and what's still TODO. Add anything important to remember to a `LEARNINGS.md`."*

That `LEARNINGS.md` is the artifact she'll value most six months from now.

---

## Appendix A — Supabase schema SQL

Run this once in Supabase → SQL editor. (Same as the schema in the plan doc.)

```sql
-- profiles: one row per auth.users row
create table profiles (
  id uuid primary key references auth.users on delete cascade,
  display_name text not null,
  created_at timestamptz default now()
);

create table recipes (
  id uuid primary key default gen_random_uuid(),
  author_id uuid not null references profiles(id) on delete cascade,
  title text not null,
  description text,
  prep_minutes int,
  image_url text,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

create table ingredients (
  id uuid primary key default gen_random_uuid(),
  recipe_id uuid not null references recipes(id) on delete cascade,
  name text not null,
  quantity numeric,
  unit text,
  sort_order int not null default 0
);

create table steps (
  id uuid primary key default gen_random_uuid(),
  recipe_id uuid not null references recipes(id) on delete cascade,
  step_number int not null,
  instruction text not null
);

-- Row Level Security
alter table profiles    enable row level security;
alter table recipes     enable row level security;
alter table ingredients enable row level security;
alter table steps       enable row level security;

create policy "recipes are public"     on recipes     for select using (true);
create policy "ingredients are public" on ingredients for select using (true);
create policy "steps are public"       on steps       for select using (true);
create policy "profiles are public"    on profiles    for select using (true);

create policy "authors insert own recipes" on recipes
  for insert with check (auth.uid() = author_id);
create policy "authors update own recipes" on recipes
  for update using (auth.uid() = author_id);
create policy "authors delete own recipes" on recipes
  for delete using (auth.uid() = author_id);

create policy "authors write own ingredients" on ingredients
  for all using (
    exists (select 1 from recipes r where r.id = recipe_id and r.author_id = auth.uid())
  );
create policy "authors write own steps" on steps
  for all using (
    exists (select 1 from recipes r where r.id = recipe_id and r.author_id = auth.uid())
  );

-- Storage bucket policies (run after creating the recipe-images bucket via UI)
create policy "recipe images are public"
  on storage.objects for select
  using (bucket_id = 'recipe-images');

create policy "authenticated users can upload recipe images"
  on storage.objects for insert
  with check (bucket_id = 'recipe-images' and auth.role() = 'authenticated');

create policy "users can update own recipe images"
  on storage.objects for update
  using (bucket_id = 'recipe-images' and owner = auth.uid());

create policy "users can delete own recipe images"
  on storage.objects for delete
  using (bucket_id = 'recipe-images' and owner = auth.uid());
```
