Commit changed files following the project's Conventional Commits convention, in small atomic commits.

Run `git status` and `git diff` to see what changed. Show the user which files changed.

**Prefer atomic commits.** If the working tree contains more than one logical change (e.g. a feature plus an unrelated fix plus a readme tweak), do not blindly `git add -A`. Propose a split into multiple commits — group files/hunks by logical change — and ask the user to confirm the grouping before staging.

Run lint on the changed code: `npm run lint`. Show the output. If there are errors, ask the user before auto-fixing; do not commit with lint errors unresolved.

For each commit, construct a Conventional Commits message:

- Format: `type: description` where type ∈ `feat | fix | chore | refactor | test | docs | style`.
- Imperative mood, present tense: "add", not "added".
- Concise description of what the commit does (e.g. `feat: add faction score counter`).
- If the user gave a type/description in $ARGUMENTS, use it; otherwise infer from the diff and confirm with the user.

Stage the relevant files (`git add <files>`, not `-A` when splitting) and run `git commit -m "<message>"`.

Confirm each commit and show the final message(s) used. Do not push unless the user asks.
