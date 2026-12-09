---
name: push
description: Push changes to remote. Use this whenever the user wants to push, deploy, or publish changes. ALWAYS pull and dry-run first and get the user's yes on every deletion; a stale push once wiped newer files on the server.
argument-hint: [commit message]
---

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

## How the push works

Use the project's push script to commit and deploy changes. Site code is committed and pushed with git (GitHub and leomancini.net); the `projects/` folder is not a git repo and is mirrored to leomancini.net with rsync (`tools/sync-projects push`), which also deletes files on the server that were removed locally. To preview what a push would change in `projects/`, run `./tools/sync-projects push --dry-run`.

Run, only after steps 1 to 3 above: `./push "$ARGUMENTS"`

If no commit message argument is provided, generate a short commit message based on the changes made and pass it as the argument.

The push script first runs `tools/compress-media`, which compresses media under `projects/*/screenshots/` that it has not processed before, so there is no need to compress anything by hand before pushing:
- Images are lossless (pixels never change) and run several at a time: PNG with oxipng, JPG/JPEG with jpegtran (EXIF kept); HDR photos with a gain map are left untouched, since jpegtran would strip it, GIF with gifsicle.
- MP4/MOV/M4V videos are re-encoded to H.264 at CRF 18 (visually lossless), keeping the file name, resolution and frame rate. A video is only replaced if the result is at least 10% smaller. Videos already encoded by x264 at CRF 17 or higher, and HDR or 10-bit videos, are skipped without encoding.
- Each processed file is recorded in `tools/.compress-done` (size, mtime, path), so no file is compressed twice and an interrupted run resumes where it stopped. Only files newer than the fixed baseline `tools/.compress-stamp` are considered.
- Only one compression run works at a time; a second push waits for the first.
- To compress older files that predate the baseline, pass them explicitly: `tools/compress-media projects/<name>/screenshots/*`.

Resizing (2300px long edge, or 851×1677 for framed phone screenshots) is still a manual step.

If the projects sync fails, do not retry it right away: the server's disk stalls under load, so check with the user before running `./tools/sync-projects push` again.
