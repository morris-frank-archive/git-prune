# Working agreement

1. **One file is the tool.** `git-prune.sh` stays a single standalone bash script with no sourced
   helpers; the formula installs it as `git-prune`.
2. **bash 3.2.** It must run on macOS's stock bash: no associative arrays, no `mapfile`.
3. **Never lose work silently.** Only merged/closed PRs, gone upstreams and clean, already-merged
   detached worktrees go without asking; locked worktrees always ask.
4. **The formula is HEAD-only.** Don't add release tarballs or a version bump workflow unless asked.

Done means `mise run check` is green (shfmt, shellcheck, gitleaks) and `./git-prune.sh -n` runs
in a repo. Commit straight to `main` with Conventional Commits.
