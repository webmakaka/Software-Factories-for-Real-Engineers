# [aihero.dev] Software Factories for Real Engineers [ENG, 2026]

<img src="./img/cover.png" alt="Software Factories for Real Engineers" height="400px" align="right">

**original src:**  
https://github.com/ai-hero-dev/cohort-005-project

<br/>

> The exercise repo for **Software Factories for Real Engineers** (Cohort 005), a cohort-based course from Matt Pocock on building a software factory: agents that explore, implement and review your code, with the checks and feedback loops that keep them honest.

This is a full-stack course platform built with React Router, TypeScript, SQLite, and Drizzle ORM. Throughout this course, you'll put the brakes on first (review, automated checks, feedback loops), then build a factory that runs your agent in GitHub Actions.

Any coding agent that runs in a terminal and uses skills will work. Claude Code is the one used in the videos.


<br/>

## Course Structure

The course works through this codebase in eight sections:

1. **Before We Start**: Repo setup, choosing a model, etc.
2. **Domain Language**: Giving you and your agent a shared vocabulary.
3. **Wayfinder**: Charting a map of the work before you build it.
4. **Review**: Reviewing what your agent produces.
5. **Codebase Design**: Shaping the codebase so agents can work in it.
6. **Feedback Loops**: Automated checks that catch mistakes before you do.
7. **Software Factory Part One**: Running your agent in GitHub Actions.
8. **Software Factory Part Two**: Choosing the infrastructure your factory runs on, and designing the jobs you want it to do.

<br/>

### Signing Up Later

You don't need these yet, but you'll be asked for them along the way. Both have a free option:

- **[Knock](https://knock.app/)**, a free Developer account, when you build notifications. Its keys go in `.env`, which is gitignored.
- **[tldraw](https://www.tldraw.com/)**, for whiteboarding your tasks. Any drawing app will do.

<br/>

## Tech Stack

- **Framework:** [React Router](https://reactrouter.com/) v8 with SSR
- **Language:** TypeScript 5.9
- **Database:** SQLite via [Drizzle ORM](https://orm.drizzle.team/)
- **Styling:** Tailwind CSS 4 + [shadcn/ui](https://ui.shadcn.com/)
- **Testing:** [Vitest](https://vitest.dev/)
- **Build:** [Vite](https://vite.dev/) 7

<br/>

### Prerequisites

```shell
$ node --version   # v22 or later
$ git --version
$ gh auth status
$ jq --version
```


<br/>

## Scripts

| Command                      | Description                                  |
| ---------------------------- | -------------------------------------------- |
| `npm run dev`                | Start the development server                 |
| `npm run build`              | Build for production                         |
| `npm run test`               | Run tests with Vitest                        |
| `npm run test:watch`         | Run tests in watch mode                      |
| `npm run typecheck`          | Type-check the project                       |
| `npm run db:generate`        | Generate a migration from the schema         |
| `npm run db:migrate`         | Run database migrations                      |
| `npm run db:seed`            | Reseed the database (drops and recreates it) |
| `npm run reset <slug>`       | Reset your repo to a lesson checkpoint       |
| `npm run cherry-pick <slug>` | Cherry-pick a lesson's solution              |
| `npm run pull`               | Merge the course repo's latest `main` in     |


<br/>

## Getting Started

```shell
# 1. Clone the course repo
$ git clone https://github.com/webmakaka/Software-Factories-for-Real-Engineers.git
$ cd Software-Factories-for-Real-Engineers
```

<br/>

```shell
# 2. Clean project history
$ git checkout --orphan latest_branch
$ git add -A
$ git commit -m "Initial commit"
$ git branch -D main
$ git branch -m main
$ git push -f origin main
```

<br/>

```shell
# Remove all branches except main and live-run-through
$ git checkout main
$ git branch | grep -vE '^\*|\b(main|live-run-through)\b' | xargs -r git branch -D
$ git fetch origin --prune
$ git branch -r | grep '^  origin/' | grep -vE 'origin/(HEAD|main|live-run-through)$' | sed 's/  origin\///' | xargs -r -n 1 git push origin --delete
```


<br/>

```shell
# 3. Install dependencies
$ npm install

# 4. Run database migrations and seed data
$ npm run db:migrate
$ npm run db:seed

# 5. Start the dev server
$ npm run dev
```

The app will be running at `http://localhost:5173`. Use the floating DevUI panel to switch between users.


