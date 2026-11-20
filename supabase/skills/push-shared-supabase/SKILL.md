---
name: push-shared-supabase
description: Push migrations or config to a hosted Supabase project that several apps share, from an instance repo that applies the supabase-shared Gradle plugin (gradle-plugins). Use when asked to push, deploy or update the shared Supabase project, to add an app to it, or when verifySharedMigrations fails.
---

# Pushing a shared Supabase project

An instance repo (it applies `id("supabase-shared")` and lists apps in `supabaseShared { app("...") }`) owns one hosted Supabase
project that several apps share, each in its own schema. The plugin merges every app's migrations into one history and pushes it.
Its full guide is `../gradle-plugins/supabase/docs/shared-project.md`; read it before changing the instance.

## Pushing

1. `./gradlew verifySharedMigrations`. Each problem names the app and what to fix. Fix it in that app's repo (its migrations, or
   its `config.toml`), never by loosening the instance, and never with `-- tenant-lint: allow` unless the user agrees.
2. `./gradlew preflightSharedMigrations` rehearses the merged history on a throwaway local stack (needs Docker and the Supabase
   CLI on the machine running it). If it fails, the push would fail the same way.
3. The database URL holds the password. Ask the user to `export SUPABASE_DB_URL=...` in the shell that runs Gradle; never ask them
   to paste it into the conversation, and never write it into a file.
4. `./gradlew pushShared` is a dry run: show the user which migrations it would apply, from which apps, and name the hosted
   project (`supabaseShared.projectRef`). It changes every app's database, so get their explicit go-ahead.
5. `./gradlew pushShared -PsupabaseShared.apply=true` pushes the migrations, then the config. The config push needs `supabase
   login` (or `SUPABASE_ACCESS_TOKEN`) and every `env(...)` variable `config.toml` names; it says which are missing.

## When a push is refused

- "Remote migration versions not found in local migrations directory": an app is missing from `build.gradle.kts`, or an app
  renamed or deleted an applied migration. Find which; never run `supabase migration repair` to get past it.
- A version collision or schema problem from `verifySharedMigrations`: rename the newer migration in its app
  (`supabase migration new`), or fix the app's schema name.

## Adding an app

The app first passes its own `verifySupabaseMigrations` with its schema in its `config.toml` (`[api] schemas`). Then in the
instance: `app("<name>")`, its schema in `supabase/config.toml`'s `[api] schemas`, and its production and preview URLs in
`additional_redirect_urls`. Verify, rehearse, then push as above.
