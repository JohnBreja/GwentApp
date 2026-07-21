Create a new git branch named after the work being done.

If the user has not described the work in $ARGUMENTS, ask them what they're about to work on (a few words).

Turn that into a short, descriptive, kebab-case branch name (e.g. "score counter screen" → `score-counter`, "fix round win calculation" → `fix-round-win`). Keep it concise — a couple of words. No login prefix, no ticket ID.

Run `git checkout -b <branch-name>` from the repo root.

Confirm the branch was created and remind the user that commits on this branch follow Conventional Commits: `type: description` (type ∈ feat | fix | chore | refactor | test | docs | style).
