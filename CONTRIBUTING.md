# Contributing to Aswenna Web Dashboard

Everything you need to go from a new laptop to a merged pull request.

## Contents

1. [Before you start](#1-before-you-start)
2. [Setup](#2-setup)
3. [Project structure](#3-project-structure)
4. [Daily workflow](#4-daily-workflow)
5. [Commits and branches](#5-commits-and-branches)
6. [Pull requests](#6-pull-requests)
7. [Repository rules](#7-repository-rules)
8. [CI pipeline](#8-ci-pipeline)
9. [Code standards](#9-code-standards)
10. [Using AI tools](#10-using-ai-tools)
11. [Dependencies](#11-dependencies)
12. [Security](#12-security)
13. [Troubleshooting](#13-troubleshooting)

## 1. Before you start

You need:

- A GitHub account added to the Veyra Solutions organization, with two factor authentication on
- Write access to this repository (ask a maintainer)
- Git
- Node.js 24
- pnpm (the exact version is set in `package.json`)
- A code editor. In VS Code, the ESLint, Prettier and Tailwind CSS IntelliSense extensions help.

## 2. Setup

```bash
git clone https://github.com/Veyra-Solutions-Pvt-Ltd/Aswenna-Frontend-web.git
cd Aswenna-Frontend-web
npm install -g pnpm
pnpm install
pnpm dev
```

Open http://localhost:5173.

Set your Git identity once, using an email verified on your GitHub account:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

`pnpm install` also sets up the Git hooks. On macOS, keep the project on an APFS drive (see [Troubleshooting](#13-troubleshooting)).

### Scripts

| Command          | What it does                        |
| ---------------- | ----------------------------------- |
| `pnpm dev`       | Start the development server        |
| `pnpm build`     | Type check and build for production |
| `pnpm preview`   | Preview the production build        |
| `pnpm lint`      | Run ESLint                          |
| `pnpm typecheck` | Check TypeScript types              |
| `pnpm test`      | Run tests                           |

## 3. Project structure

```
src/
  app/            App setup, routing and providers
  features/       One folder per feature, such as auth
  components/ui/  Shared UI components
  lib/            API client and utilities
  types/          Shared TypeScript types
```

Folders appear once their first files are added. Code used by one feature stays in that feature's folder. Move it to a shared folder when a second feature needs it.

## 4. Daily workflow

1. Pick a task and tell the team, so two people do not work on the same thing.
2. Update `main`:
   ```bash
   git switch main
   git pull
   ```
3. Create a branch **before** changing anything:
   ```bash
   git switch -c feat/login-form
   ```
4. Make your changes in small steps.
5. Run the checks:
   ```bash
   pnpm lint && pnpm typecheck && pnpm test && pnpm build
   ```
6. Check your branch and files, then commit and push:
   ```bash
   git branch --show-current
   git status
   git add .
   git commit -m "feat(auth): add login form"
   git push -u origin feat/login-form
   ```
7. Open a pull request to `main`.
8. After it is merged:
   ```bash
   git switch main
   git pull
   git branch -D feat/login-form
   ```

## 5. Commits and branches

Branch names follow `type/short-description`, such as `feat/login-form`, `fix/chart-error` or `docs/setup`.

Commit messages follow `type(scope): short description`. The scope is optional.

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

- Start the description in lowercase, with no full stop.
- Write it as an instruction: "add", not "added".
- Keep the first line short. The limit is 100 characters.
- Make each commit do one thing.

### Git hooks

| When                  | What runs                           |
| --------------------- | ----------------------------------- |
| Before a commit       | ESLint and Prettier on staged files |
| On the commit message | commitlint checks the format        |

Do not skip hooks with `--no-verify`.

## 6. Pull requests

- One pull request does one thing. Small ones are reviewed faster and break less.
- Write the title in the commit format, because it usually becomes the commit on `main`.
- Fill in the template: what and why, how to test, and the checklist.
- Add screenshots for visible changes.
- Request a review from a code owner.

### Reviewing

- Run the change locally if it affects behaviour.
- Check correctness, readability, security and unnecessary code.
- Be specific and polite. Comment on the code, not the person.
- Resolve a conversation only when it has been addressed.

### Merging

Use **Squash and merge** (rebase is also allowed). Merge commits are not. Delete the branch afterwards.

## 7. Repository rules

GitHub enforces these on `main`.

| Action                              | Team members | Maintainers            |
| ----------------------------------- | ------------ | ---------------------- |
| Push directly to `main`             | No           | No                     |
| Merge without a code owner approval | No           | Yes, on a pull request |
| Merge with failing checks           | No           | No                     |
| Force push or delete `main`         | No           | No                     |

- One approval from a code owner is required. Code owners are listed in `.github/CODEOWNERS`.
- You cannot approve your own pull request.
- New commits dismiss earlier approvals, and someone other than the last person to push must approve.
- All review conversations must be resolved.
- Your branch must be up to date with `main`.
- History stays linear.

Maintainers use the bypass only when needed, and only after all checks pass.

## 8. CI pipeline

The workflow in `.github/workflows/ci.yml` runs on every pull request to `main`.

| Check               | Runs                     | Fails when                                                    |
| ------------------- | ------------------------ | ------------------------------------------------------------- |
| `lint`              | `pnpm lint`              | ESLint reports an error                                       |
| `typecheck`         | `pnpm typecheck`         | There is a type error                                         |
| `test`              | `pnpm test`              | A test fails                                                  |
| `build`             | `pnpm build`             | The production build fails                                    |
| `dependency-review` | GitHub dependency review | A change adds a package with a high or critical vulnerability |

All five must pass. The first four install with `pnpm install --frozen-lockfile`, so commit `pnpm-lock.yaml` whenever dependencies change. The test check also passes when there are no test files, so passing does not mean your change is tested.

If a check fails, open its **Details** link, read the log, run the same command locally, fix it and push again.

There is no automatic deployment yet.

Changes to workflows, rules or code owners need a maintainer's agreement.

## 9. Code standards

- Use TypeScript and avoid `any`.
- Write function components with hooks.
- Style with Tailwind classes.
- Handle loading, empty and error states.
- Use semantic HTML, label form fields and keep everything usable by keyboard.
- Add tests for new logic and bug fixes, named `*.test.ts` or `*.test.tsx`.

## 10. Using AI tools

AI assistance is allowed. You are responsible for what you submit.

- Read and understand every changed line.
- Be ready to explain your code in review.
- Check that any suggested package is real, maintained and needed.
- Never paste secrets or private data into an AI tool.
- Remove AI attribution lines from commits and pull requests. Only team members appear as authors.
- Do not let a tool push, merge or change repository settings on its own.

## 11. Dependencies

- Ask before adding a package, and explain why it is needed.
- Use `pnpm add`. Do not use `npm install` or `yarn` inside the project.
- There are no automatic update pull requests. Check now and then with `pnpm outdated` and `pnpm audit`, and update through a normal pull request.
- Stay on TypeScript 6 until `typescript-eslint` supports TypeScript 7.

## 12. Security

- This repository is **public**. Anyone can read the code and its history.
- Never commit `.env` files, keys or passwords. List new variable names in `.env.example`, without values.
- Variables starting with `VITE_` are visible in the browser. Do not put secrets in them.
- Do not store tokens in `localStorage`.
- Avoid `dangerouslySetInnerHTML`.
- Enforce permissions in the backend. Hiding a button protects nothing.
- If a secret is committed, tell a maintainer at once. It must be revoked, because deleting the file is not enough.
- Do not report vulnerabilities in public issues. Contact a maintainer privately.

## 13. Troubleshooting

| Problem                                    | Fix                                                                                                                       |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| `EACCES` when installing pnpm              | Run `npm config set prefix ~/.npm-global`, add `~/.npm-global/bin` to your `PATH`, then install again. Do not use `sudo`. |
| ESLint errors in files starting with `._`  | Move the project to an APFS drive and clone again.                                                                        |
| Commit message rejected                    | Use `type(scope): short description`.                                                                                     |
| `src refspec ... does not match any`       | The branch does not exist. Check with `git branch`.                                                                       |
| Committed on `main` by mistake, not pushed | `git switch -c your-branch`, then `git branch -f main origin/main`.                                                       |
| Push to `main` rejected                    | This is expected. Push a branch and open a pull request.                                                                  |
| Branch is behind `main`                    | `git fetch`, `git rebase origin/main`, then `git push --force-with-lease`. Only on your own branch.                       |
| `--frozen-lockfile` fails in CI            | Run `pnpm install` and commit `pnpm-lock.yaml`.                                                                           |

## Maintainers

- [@Danidu2Herath](https://github.com/Danidu2Herath)
- [@Thevindu-Senanayake](https://github.com/Thevindu-Senanayake)
