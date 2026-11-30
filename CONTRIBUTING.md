# Contributing to HerWay

Thanks for your interest in improving HerWay. Contributions that improve safety, accessibility, reliability, privacy, and ease of use are welcome.

## Before you start

1. Read the [README](README.md) for project setup and Supabase configuration.
2. Check the open issues and pull requests to avoid duplicating work. For a larger change, open an issue first to discuss the approach.
3. Keep changes focused and explain any user-facing behavior or data-handling changes.

## Local setup

The app uses Expo SDK 57, React Native, Expo Router, and Supabase. Install dependencies and configure your own local environment:

```sh
npm ci
cp .env.example .env
```

Set your own Supabase project URL and anon key in `.env`. Follow the README's Supabase setup steps if your change depends on database tables, storage, or Edge Functions. `.env` is ignored by Git; do not add it or any secret values to a commit.

Use Expo's compatibility-aware installer when adding a package:

```sh
npx expo install <package-name>
```

## Branches

Start from the latest `main` and create a focused branch:

```sh
git switch main
git pull --ff-only
git switch -c feature/short-description
```

Use `feature/`, `fix/`, `docs/`, or `chore/` as the branch prefix. Submit changes to `main` through a pull request; do not push directly to `main`.

## Implementation guidance

- Keep screens and routes in `app/`; put reusable components, hooks, and utilities in `src/`.
- Prioritize mobile-first layouts and behavior that works on iOS, Android, and web.
- Do not edit generated `ios/` or `android/` folders by hand. Configure native behavior through `app.json` or config plugins.
- Follow the existing TypeScript and component patterns. Keep permissions and user-facing errors clear.
- For location, SOS, trip sharing, photos, or other sensitive data, collect only what the feature needs and preserve the existing access controls and privacy behavior.
- Do not put real login credentials, OTPs, private keys, Supabase service-role keys, or provider secrets in source files, examples, screenshots, issues, or pull requests. Use your own local `.env` and Supabase dashboard secrets.
- Add or update Supabase migrations for schema or policy changes. Keep migrations ordered and describe any dashboard setup needed in the README.

## Before opening a pull request

Run the checks from the repository root:

```sh
npx tsc --noEmit
npx expo lint
```

Then confirm the app still starts for the platform your change affects. Include the platform and steps you checked in the pull request. If you could not run a check, say so and explain why.

## Pull request checklist

- [ ] The pull request has a clear summary and explains why the change is needed.
- [ ] The change is scoped to one feature, fix, documentation update, or maintenance task.
- [ ] Screenshots or a short recording are attached for visible UI changes.
- [ ] Database, permissions, environment, and setup changes are documented.
- [ ] No credentials, personal data, or unrelated local changes are included.
- [ ] TypeScript and lint checks have been run, with results reported.

## Review and conduct

Be respectful and constructive in issues and reviews. Reviewers may ask for changes to protect user privacy, safety, accessibility, or cross-platform behavior. Please keep discussion focused on the work and be open to feedback.
