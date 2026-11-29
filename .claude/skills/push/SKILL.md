---
name: push
description: Push changes to remote. Use this whenever the user wants to push, deploy, or publish changes.
argument-hint: [commit message]
---

Use the project's push script to commit and deploy changes. Site code is committed and pushed with git (GitHub and leomancini.net); the `projects/` folder is not a git repo and is mirrored to leomancini.net with rsync (`tools/sync-projects push`), which also deletes files on the server that were removed locally. To preview what a push would change in `projects/`, run `./tools/sync-projects push --dry-run`.

Run: `./push "$ARGUMENTS"`

If no commit message argument is provided, generate a short commit message based on the changes made and pass it as the argument.

The push script first runs `tools/compress-media`, which compresses media under `projects/*/screenshots/` that it has not processed before, so there is no need to compress anything by hand before pushing:
- Images are lossless (pixels never change) and run several at a time: PNG with oxipng, JPG/JPEG with jpegtran (EXIF kept); HDR photos with a gain map are left untouched, since jpegtran would strip it, GIF with gifsicle.
- MP4/MOV/M4V videos are re-encoded to H.264 at CRF 18 (visually lossless), keeping the file name, resolution and frame rate. A video is only replaced if the result is at least 10% smaller. Videos already encoded by x264 at CRF 17 or higher, and HDR or 10-bit videos, are skipped without encoding.
- Each processed file is recorded in `tools/.compress-done` (size, mtime, path), so no file is compressed twice and an interrupted run resumes where it stopped. Only files newer than the fixed baseline `tools/.compress-stamp` are considered.
- Only one compression run works at a time; a second push waits for the first.
- To compress older files that predate the baseline, pass them explicitly: `tools/compress-media projects/<name>/screenshots/*`.

Resizing (2300px long edge, or 851×1677 for framed phone screenshots) is still a manual step.

If the projects sync fails, do not retry it right away: the server's disk stalls under load, so check with the user before running `./tools/sync-projects push` again.
