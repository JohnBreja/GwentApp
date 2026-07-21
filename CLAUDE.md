# CLAUDE.md

GwentApp — a mobile app for keeping score while playing the physical (paper) version of Gwent (the Witcher 3 card game). The core job is doing the score math a human would otherwise do by hand.

## Tech stack

- React Native 0.86 (bare, `@react-native-community/cli`) + TypeScript
- React 19
- Lint: ESLint (`@react-native/eslint-config`) · Format: Prettier · Tests: Jest
- Target platform for now: Android (iOS project exists but is untested on this machine)

For scripts, dependencies and versions, read `package.json` — don't duplicate them here.

**Not using (deliberate):** TanStack (Query / Router). The user isn't comfortable with it yet, so don't reach for it — use plain React state / navigation for now.

## Running the app (local dev setup)

This machine uses a system-wide Android SDK that isn't in the default RN location, so it needs env vars:

- `ANDROID_HOME=/opt/android-sdk` (also exported from `~/.config/fish/config.fish`)
- Emulator AVD name: `GwentApp_Pixel` (Pixel 6, Android 15)

Typical loop: start the emulator, then `npm run android`. First build is very slow (downloads NDK/CMake); later builds reuse the warm Gradle cache.

## Conventions

_Grows as the app grows — add a rule here once a real pattern exists, not preemptively._

- Components: `PascalCase.tsx`, file name matches the default export.

## Git

Small, atomic commits — one logical change each. Commit often.

**Branch model:**
- `main` — stable. Only receives larger, finished chunks of work.
- `devel` — the integration/development branch. Day-to-day work happens here (or on feature branches off `devel`).
- Feature branches branch off `devel`; a bigger finished chunk merges `devel` → `main`.

- **Branches:** short, descriptive, kebab-case named after the work, e.g. `score-counter`, `fix-round-win`, `readme-setup`. Use the `/branch` command.
- **Commits:** Conventional Commits — `type: description` where type ∈ `feat | fix | chore | refactor | test | docs | style`. Imperative mood ("add", not "added"). E.g. `feat: add faction score counter`. Use the `/commit` command.
- Never push or commit unless asked.

## Working style — learning Claude Code

This project is also a deliberate exercise in learning to work with Claude Code. Beyond shipping the app, the goal is to discover and practise its features.

When a task is a natural fit for a Claude Code feature (Plan Mode, subagents, skills, custom commands, hooks, artifacts, MCP, ...), point it out — briefly — before or while doing it, and offer to use it. Don't force it on every action; only when it's genuinely relevant. The running checklist of features to try lives in the user's Planify app under "A.I. learning".

Communicate with the user in Slovak.
