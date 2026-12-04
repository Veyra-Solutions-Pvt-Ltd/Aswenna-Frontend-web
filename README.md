<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/aswenna-logo-white.png">
    <img src=".github/assets/aswenna-logo.png" alt="Aswenna" width="280">
  </picture>
</p>

# Aswenna Web Dashboard

The web dashboard for **Aswenna**, an agriculture intelligence platform for Sri Lankan smallholdings, built by **Veyra Solutions**.

Aswenna brings together soil intelligence, hyperlocal weather, crop recommendations and market data, in Sinhala, Tamil and English.

Website: https://aswenna.veyra.lk

> **Status:** early development. The project setup and quality checks are in place; product features are not built yet.

## Tech stack

| Area            | Tool                                |
| --------------- | ----------------------------------- |
| UI              | React 19, TypeScript                |
| Styling         | Tailwind CSS 4                      |
| Build           | Vite                                |
| Tests           | Vitest                              |
| Quality         | ESLint, Prettier, Husky, commitlint |
| Package manager | pnpm                                |

## Getting started

You need Node.js 24 (see `.nvmrc`) and pnpm (the version is set in `package.json`).

```bash
git clone https://github.com/Veyra-Solutions-Pvt-Ltd/Aswenna-Frontend-web.git
cd Aswenna-Frontend-web
pnpm install
pnpm dev
```

The app runs at http://localhost:5173.

On macOS, keep the project on an APFS drive. Other formats create `._` files that break linting.

## Scripts

| Command          | What it does                        |
| ---------------- | ----------------------------------- |
| `pnpm dev`       | Start the development server        |
| `pnpm build`     | Type check and build for production |
| `pnpm preview`   | Preview the production build        |
| `pnpm lint`      | Run ESLint                          |
| `pnpm typecheck` | Check TypeScript types              |
| `pnpm test`      | Run tests                           |

## Project structure

```
src/
  app/            App setup, routing and providers
  features/       One folder per feature, such as auth
  components/ui/  Shared UI components
  lib/            API client and utilities
  types/          Shared TypeScript types
```

Some of these folders appear once their first files are added.

## How to contribute

Nobody pushes directly to `main`. Every change goes through a pull request.

1. Update your local `main`:
   ```bash
   git switch main
   git pull
   ```
2. Create a branch, such as `feat/login-form`, `fix/chart-error` or `docs/setup`:
   ```bash
   git switch -c feat/login-form
   ```
3. Make your changes and run the checks:
   ```bash
   pnpm lint && pnpm typecheck && pnpm test && pnpm build
   ```
4. Commit and push:
   ```bash
   git add .
   git commit -m "feat(auth): add login form"
   git push -u origin feat/login-form
   ```
5. Open a pull request to `main` and fill in the template.
6. Get approval, then **squash and merge**.

### Commit messages

Format: `type(scope): short description`. The scope is optional.

| Type       | Use for                                  |
| ---------- | ---------------------------------------- |
| `feat`     | New feature                              |
| `fix`      | Bug fix                                  |
| `docs`     | Documentation                            |
| `style`    | Formatting only                          |
| `refactor` | Restructuring without changing behaviour |
| `test`     | Tests                                    |
| `chore`    | Maintenance                              |
| `ci`       | Workflow changes                         |
| `build`    | Build configuration                      |
| `perf`     | Performance                              |

Start the description in lowercase, write it as an instruction ("add", not "added") and leave off the full stop. Use the same format for pull request titles.

### Pull request rules

- Required checks: `lint`, `typecheck`, `test`, `build` and `dependency-review`.
- One approval from a code owner is required. Maintainers may bypass the approval, but not the checks.
- All review conversations must be resolved.
- Your branch must be up to date with `main`.
- Keep pull requests small and focused on one thing.

### Using AI tools

AI assistance is allowed. You are responsible for what you submit.

- Read and understand every changed line before opening a pull request.
- Check that any suggested package is real, maintained and needed.
- Never paste secrets or private data into an AI tool.
- Remove AI attribution lines from commit messages and pull requests.

## Security

- Never commit `.env` files, keys or passwords. This repository is public.
- Variables starting with `VITE_` are visible to everyone in the browser. Do not put secrets in them.
- If a secret is committed, tell a maintainer immediately so it can be revoked.
- Do not report vulnerabilities in public issues. Contact a maintainer privately.

## Maintainers

- [@Danidu2Herath](https://github.com/Danidu2Herath)
- [@Thevindu-Senanayake](https://github.com/Thevindu-Senanayake)

## License

Copyright 2026 Veyra Solutions. All rights reserved.

The source is public for viewing. No permission is granted to use, copy, modify or distribute it without written consent from Veyra Solutions.
