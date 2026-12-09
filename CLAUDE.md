# projects-site-generator

Site code lives in git (GitHub and leomancini.net). The `projects/` folder is not in git: it is mirrored to leomancini.net with rsync by `tools/sync-projects`, and a push deletes files on the server that are missing locally.

## NEVER push from a copy that is behind the server

The server (leomancini.net) is the source of truth for `projects/`. On 2026-12-08 a push from a stale copy deleted a whole project and newer screenshots on the server, and replaced newer manifests with old ones. There is no server backup. This must not happen again.

Always run `./pull` first: at the start of any work in this repo, and again before any push of any kind, including a plain `git push`. `./push` now runs `./pull` itself and stops if the pull fails, but do not rely on that: pull before you start editing so you are not working on stale files.

Before ANY push (`./push`, `tools/sync-projects push`, `push-small`, `push-large`, `git push`), in this order:

1. Run `./pull`. Never skip it, even for a "small" change to one project or a code-only git push.
2. Run `./tools/sync-projects push --dry-run` and read the whole output. Do not pipe it through `tail` or `head`.
3. Show the user every line that is not part of the task they asked for: every `*deleting` line, and every changed file in a project you did not touch. Stop and ask. Do not push until they say yes to that exact list.
4. Only then run `./push "message"`. If it lists deletions and stops, that is step 3 again: show the user, and only after their yes re-run with `CONFIRM_DELETES=<count>`.

Hard rules:

- "Update the files", "update the site" or similar is NOT permission to delete or overwrite anything outside the project being worked on.
- If a script says PUSH REFUSED, or git rejects a push, STOP. Tell the user. Do not retry, do not work around it, do not edit or bypass the checks in `push` or `tools/sync-projects`, and do not run rsync, scp or ssh by hand to get the files up.
- Never set `CONFIRM_DELETES` yourself to get past the prompt. It is the user's approval, not a flag.
- If anything looks off (this copy is behind GitHub, files are newer on the server, a deletion you cannot explain), assume this copy is stale and ask.
