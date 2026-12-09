---
name: pull
description: Pull latest changes from remote. ALWAYS use this before starting any work on this project and before any push of any kind.
---

Use the project's pull script to fetch the latest site code (git) and project data (rsync from leomancini.net; it never deletes local files or overwrites newer local ones).

Run: `./pull`

Pulling is mandatory before every push: `./push` and `tools/sync-projects push` refuse to run from a copy that has not pulled since the server last changed. See the push skill.
