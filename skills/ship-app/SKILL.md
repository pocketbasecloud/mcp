---
name: ship-app
description: Put a site or app change online on PocketBase Cloud and check it really is live. Use when publishing a static site to an instance's pb_public, deploying a website or service, or taking a change from a preview to live.
---

# Ship an app or a change

## 1. Pick where it goes

| What the user has | Where it goes |
|---|---|
| A small built site: up to 100 files, 1,000,000 characters each, 4,000,000 in all | The instance's `pb_public` with `write_cloud_files` |
| A bigger built site | `create_upload_link`, which the user opens to upload |
| Code with a build step or a server (`package.json` start script, `server.js`, a Python app) | A website or service: `deploy_resource` detects the kind. The website or service is created in the portal first; `create_resource` makes only PocketBase instances |
| A change to something already live with real users | A preview first (below) |

## 2. Change through a preview when live has users

1. Reuse a preview from `list_previews`, or `create_preview`. It answers once the copy is ready, usually within half a minute; edit only after it says ready.
2. Make the change on the preview: `edit_cloud_file` for a small edit, `write_cloud_files` for several files. Data written on the preview does not ship (see the change-schema skill for data changes).
3. Send the user the preview's link and wait for them to say it looks right.
4. `diff_preview` shows exactly what ships, and `check_resource` catches risky rules before it does.
5. With the user's approval, `ship_preview`. The preview closes once shipped unless it is a permanent environment; do not tell the user it is still there. `get_deployment` with the returned id shows progress.

## 3. Writing files

- Files you send are written; every other file stays. For a site already there, read it with `list_cloud_files` and `read_cloud_file` and send only what changes; delete files that are gone.
- Check that every file a page links to exists: `pb_public` answers any missing path with `index.html` and status 200, so a missing stylesheet does not show as an error.
- A route a hook registers answers before `pb_public`: if `pb_hooks` serves `/` (many starters render their home page from `pb_hooks/views`), change that view, not `pb_public/index.html`. `search_cloud_files` for the text on the page finds the file that renders it.
- List the files you will overwrite or delete and ask before changing anything.

## 4. Check it is live

Do not stop at "deployment succeeded":

- Read the live page back (`read_pocketbase_api` with path `/` for an instance's site) and confirm the new text or style is there.
- For a website or service, `get_deployment` until `success`, then open its address.
- Give the user the address and ask them to open it with the browser console open, so they see any file that failed to load.

If something broke, `restore_revision` with the revision before the change undoes the files.
