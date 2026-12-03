# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Riffit (working name) is a fashion community built on **riffs**: someone posts a look, others post their own interpretations, and the riff network is the product. The full product and architecture spec is [riffit-plan.md](riffit-plan.md). Read the relevant section before building a feature, and don't invent answers to its open questions (§19). Ask instead.

## Status

Phase 1 (invite-only friends beta) is in progress. So far: the database foundation for users (profiles and the 18+ check), RLS, and tests. The Expo app exists as a scaffold in `apps/mobile`. The `process-image` Edge Function strips and resizes photos, but nothing uploads to it yet. **Not started:** posts, image uploads, and riffs; everything after that. Sign-in and onboarding come last in Phase 1 (§17, item 11). Until then, dev builds sign in as seeded test users: read the current user from the session, never from a hard-coded ID. Build phase by phase (§17), extending the schema with new migrations rather than modeling future phases up front. Check §4 "Out of scope" and §20 before adding anything.

## Work in small chunks

Lisa reviews every change, so size work like a team ticket: about 3–5 story points, roughly a day or two of focused work.

- **PR size:** aim for 400 changed lines or fewer. Treat 800 as the ceiling. Generated files (`database.types.ts`), lockfiles, and snapshots don't count toward the limit. Call them out in the PR description instead.
- **Backlog:** [GitHub Issues](https://github.com/LisaMabley/riffit/issues) is the ticket list and the home for open questions that come up while building. Milestones are the spec's phases. Ask new questions in an issue with the `question` label instead of guessing, and record the answer in the spec (or in code, if it's purely technical) before closing it. Create issues for a later phase when that phase starts.
- **Decisions:** when a choice has real alternatives, record it in [docs/decisions/](docs/decisions/) (its README has the format), and update the spec to the current rule with a link to the record. Recorded decisions are binding: to reopen one, ask Lisa first, then write a new record that replaces it.
- **Docs-only changes** (`riffit-plan.md`, `README.md`, `docs/`, this file) commit straight to `main`, with no branch or PR. Code always goes through a PR.
- **Plan first:** before starting a feature, break it into tickets, each one small enough to fit the limit and useful on its own. Propose the list and let Lisa approve it before writing code. If a ticket turns out bigger than expected while you're building it, stop and propose a split. Don't keep going. The feature's parent issue holds the plan:
  - **Done when:** a check someone can make in the running app (for example, "post a look with two photos and see it in the feed"), written before the tickets.
  - **Riskiest first:** order the tickets so the unknown most likely to change the plan gets tried first, the way the image-processing check (#6) came before uploads.
  - **Assumptions and risks:** list each one with the ticket that proves or handles it. An open question is either a product question for Lisa or an assumption an early ticket tests on a device.
  - **Sources:** settle technical questions by reading the docs and code, and link the source for each answer. Hard-to-undo choices (storage, sign-in, navigation, native modules) always get one.
- **Slice vertically:** each PR should be a thin, complete piece, for example one table with its RLS, grants, and pgTAP tests. Avoid layers that don't work yet ("all the migrations now, all the policies later").
- **Tests stay in the same PR as the code they cover**, so `main` never has untested rules. Put them in their own commit if that makes the diff easier to read.
- **Commits inside a PR:** each commit does one thing and leaves the repo passing `pnpm typecheck`, `pnpm lint`, and the relevant tests. Separate refactors and renames from behavior changes.
- **PR description:** what this ticket does, what's left for later tickets, and how to verify it. Include `Closes #N` so the ticket closes when the PR merges.

## Commands

pnpm workspaces + Turborepo. The Supabase CLI is a root devDependency (`pnpm supabase …`). Local Supabase needs Docker, and on Windows Docker Desktop needs WSL 2.

```sh
pnpm install
pnpm typecheck | pnpm lint | pnpm test      # turbo across packages
pnpm format                                 # prettier (supabase/ and *.md are ignored)

pnpm db:start        # local Supabase stack (Studio URL etc. via `pnpm supabase status`)
pnpm db:reset        # re-apply migrations + supabase/seed.sql
pnpm test:db         # all pgTAP tests (supabase test db)
pnpm db:types        # regenerate packages/supabase/src/database.types.ts after changing a migration

pnpm check:functions # deno fmt --check, lint, and check for supabase/functions
pnpm test:functions  # Edge Function tests (deno test)
pnpm supabase functions serve   # serve Edge Functions against the local stack
pnpm test:functions:integration # call the served functions (needs the stack, a fresh db:reset, and serve)

pnpm --filter @riffit/mobile start   # Expo dev server; scan the QR code with Expo Go

# single tests
pnpm --filter @riffit/core exec vitest run src/age.test.ts
pnpm supabase test db supabase/tests/database/00010_profiles.test.sql
```

`supabase/tests/database/00000_helpers.test.sql` installs the `tests.*` helpers and must run before the other test files: a full `pnpm test:db` does this, and the helpers then persist until the next `db:reset`. Run the full suite once after a reset before running a single file.

## Layout

- `supabase/migrations/`: the schema. This is where the product rules live (see below).
- `supabase/tests/database/`: pgTAP, one file per area. Helpers: `tests.create_user`, `tests.create_profile`, `tests.authenticate_as(identifier)`, `tests.authenticate_as_anon`, `tests.authenticate_without_user`, `tests.as_superuser`. Test usernames must satisfy the 3–30 character rule.
- `supabase/seed.sql`: the local test users, the one place they're defined. Their emails must be `<username>@example.test`, and their password is public in this repo. **Never load it into a hosted project.** `supabase db push` skips it, but `supabase db reset --linked` runs it, so a guard at the top raises an exception unless the database has the local stack's development JWT secret. Keep the guard first in the file.
- `supabase/functions/`: Edge Functions, on Deno. Dependencies and formatting live in `supabase/functions/deno.json`. Run Deno through the pnpm scripts, or pass `--config supabase/functions/deno.json`: without it, Deno treats the root `package.json` as its project and rewrites it. Tests live in `supabase/functions/tests/`, and their fixtures in `tests/fixtures/` (its README explains how they're made; never use photos with a real location).
- `apps/mobile`: the Expo app (React Native, Expo Router). Routes live in `src/app/`. Get the signed-in user from `useCurrentUser` in `src/lib/session.ts`. Everything in `src/dev/` must stay out of release builds, so only import it through `src/dev/index.ts`; `pnpm --filter @riffit/mobile check:release` (run in CI) fails if it leaks. See "Expo" below before adding libraries or touching Expo APIs.
- `packages/core`: framework-free domain helpers and zod schemas (username, `isAdult`, limits) that mirror database rules for client-side feedback. **The database is the source of truth.** When a rule or limit changes, change the migration, `packages/core/src/limits.ts`, and both test suites together. `PHOTO_MAX_LONG_SIDE` is enforced by the `process-image` Edge Function, which imports `limits.ts` directly, so keep that file free of imports.
- `packages/supabase`: generated `Database` types for the future app.
- `packages/tsconfig`: shared strict tsconfig. TypeScript is pinned to 6.0 because typescript-eslint doesn't support 7 yet.

## Expo

**Check the docs, not memory.** Expo renames, moves, and removes APIs in every SDK release, so code written from memory is often for an older SDK. Before using an Expo, EAS, or React Native API, read the docs for the installed SDK: take the major version of `expo` in `apps/mobile/package.json` and open `https://docs.expo.dev/versions/v<major>.0.0/`. For anything else, start from https://docs.expo.dev/llms.txt, an index of the docs that also corrects common LLM mistakes. If the Expo skills are available, load `expo-overview` first; it points to the right skill for the task.

**Libraries.**
- Add them with `npx expo install <package>` from `apps/mobile`, not `pnpm add`, so versions match the SDK.
- Prefer Expo's own modules over third-party libraries when one does the job.
- Expo Go only includes its bundled native modules, and Expo Go is the only way to test right now (see below). Before adding a library with native code, check that Expo Go supports it. If it doesn't, stop and ask.
- After installing or upgrading, run `npx expo-doctor` from `apps/mobile` to catch version mismatches and config problems. `npx expo install --fix` repairs mismatched versions.

**Native config.** `ios/` and `android/` are generated from `app.json` (Continuous Native Generation). Never create or edit them by hand; configure native behavior in `app.json` and config plugins.

**Testing on devices.** Lisa has an iPhone and an Android emulator (Android Studio), both running the app in Expo Go. There's no Android phone, and iOS development builds wait on the Apple Developer membership.
- Don't start the dev server. Lisa runs `pnpm --filter @riffit/mobile start` in a separate terminal to scan the QR code.
- After a UI change, check it on the emulator yourself with `agent-device`, without asking. Check what the change promises, including its error and empty states, not just that the screen opens. If the emulator or Expo Go isn't running, ask Lisa instead of starting it.
- Save screenshots of each visual change in `docs/evidence/<issue number>-<short title>/`, named for what they show (`01-post-button-disabled.png`), and list them in your summary. The folder is gitignored, and Lisa deletes the screenshots once the change is approved, so don't delete or overwrite earlier ones.
- For photos on the emulator, use the fixtures in `supabase/functions/tests/fixtures/`, never photos with a real location.
- The emulator doesn't replace the iPhone. When a change depends on iOS or on real hardware (the camera and photo library, VoiceOver, the keyboard, safe areas, how fast it feels), stop and ask Lisa to check it on the iPhone. Say exactly what to look for: which screen, what to tap, and what should happen. Put the same steps in the PR's "how to verify."

## Deploying

Nothing is deployed yet. The hosted Supabase project exists but is empty, and nobody outside development gets the app until sign-in is done (spec §17, item 11).

- Never run commands against the hosted project: `supabase link`, `db push`, `functions deploy`, or anything with `--linked` or `--project-ref`. Lisa does those.
- Never deploy the web version. Running it in a browser (#33) is for local testing only; the web app is Phase 2.
- Don't run EAS builds, submits, or updates.

When the friends beta ships, its ticket writes the real steps here.

## Architecture rules

**Logic placement:** database (constraints, triggers, RLS) first, then Supabase Edge Functions, then a small Hono/Node service only if needed. See the table in spec §16.

**RLS and grants (every migration):**
- Enable RLS on every table in `public`. `00001_schema_guards.test.sql` fails if one is missing.
- Supabase's default privileges grant `anon`/`authenticated` everything on new `public` tables. Each migration therefore `revoke all … from anon, authenticated` and grants back only what's needed, using **column-level grants** for immutable fields (e.g. `grant update (display_name, bio) on public.profiles`).
- Writes that need server-side checks go through `security definer` RPCs (e.g. `complete_onboarding`) with `set search_path = ''` and fully qualified names. Revoke `execute` from `public, anon`.
- Every policy, grant, and trigger ships with pgTAP tests for both the allowed and the denied case.

**18+ and birth dates:** `complete_onboarding(username, display_name, birth_date)` compares the birth date and discards it. Only `profiles.age_confirmed_at` is stored. It is read-only for users (left out of the column update grant) and is visible to other signed-in users, which reveals nothing beyond `created_at`. Never store, return, or log a birth date (keep Postgres parameter logging off). A schema guard test rejects any `birth`/`dob` column. More generally, don't keep personal data we have no use for.

**Non-negotiables from the spec (for upcoming work):**
- One "riffed from" link per post. Riffs outlive their original and show a neutral "Original not available" placeholder (§3).
- Each tag is stored once; private tag assignments live in their own table, readable only by the assigner (admins included).
- EXIF/GPS is stripped on the server.
- Favorites never leak: no notification, count, or list, and no effect on ranking.
- Blocks are bidirectional and enforced in RLS.

## Readability first

Code is read far more often than it's written, and Lisa reviews every line. When readability and brevity pull in different directions, choose readability, in every language here (TypeScript, SQL, Deno).

- **Clear over clever.** Skip one-liners, chained ternaries, dense `reduce` calls, and terse regexes when a few plain statements say the same thing more clearly.
- **Descriptive names.** Name variables, functions, and SQL aliases for what they hold or do (`profile`, not `p`; `isAdult`, not `ok`). Short names are fine only for tiny, conventional scopes such as loop indexes.
- **Name intermediate steps.** Pull complex conditions and expressions into well-named variables or small functions instead of nesting them inline.
- **Explicit over implicit.** Prefer early returns and straightforward `if` blocks over clever control flow, and explicit types at module boundaries.
- **Comments explain why.** Explain the reason behind non-obvious choices, especially in migrations and RLS policies. Don't narrate what the code already says.
- **Repetition is sometimes fine.** Don't build an abstraction just to save a few lines. Extract shared code only when it makes the code easier to follow.
- **Not a reason to pad.** Readable doesn't mean verbose. Remove dead code, needless wrappers, and redundant comments.

## Product language

- "Riff" everywhere (`Riff on this`, `12 riffs`, `riffed from @maya`).
- "Favorite", never "bookmark."
- Applause has no public count.
- The riff count is the one public number, hidden at zero.
- Placeholder and moderation copy stays vague ("Original not available," never "removed for violating rules").
- User-facing copy follows the voice in [docs/voice-and-community.md](docs/voice-and-community.md), which also holds draft copy. In the app, it lives in `apps/mobile/src/copy.ts`, not inline in screens, so it's easy to reword and later translate.
- When unsure whether a feature belongs, apply the guiding question in spec §22.
