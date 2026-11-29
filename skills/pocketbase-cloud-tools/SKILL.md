---
name: pocketbase-cloud-tools
description: Limits, edge cases and related tools for each PocketBase Cloud tool, beyond its short description. Use when a call is refused, or before a call where a detail matters (size limits, what is kept, what ships, what needs confirm).
---

# PocketBase Cloud tools in detail

Generated from the tool catalog. Each section repeats the tool's description, then what it leaves out.

## get_resource

Without resource, list instances, websites and services with status, domain and region (previews counted, not listed). With resource, one in detail.

With resource: status and reason, domains, version, backup, move, access, env var names (envKeys), an instance's backups and cron jobs (read while it runs), portal links (portal) and, for a website or service, the pbc command that deploys it (cli).

## create_resource

Create a PocketBase instance in project, or in a new project named projectName: empty, or a working app with starter (list_starters). Counts toward the plan.

Websites and services are created in the portal. Status reads creating until it runs; get_resource shows it. It needs confirm because it counts toward the plan.

## restart_resource

Restart an instance or service, or start one stopped by an error. Data, files and env are kept; requests fail for a few seconds.

About 30 seconds later get_resource shows whether it stayed up: status error means it crashed, and get_logs has why.

## get_logs

Recent runtime log lines of an instance or backend, narrowed with since, sinceRevision, contains or errorsOnly; requests: true reads the request log, with filter (https://pocketbase.io/docs/api-rules-and-filters/).

diagnose_resource groups failures over hours instead of listing lines.

## get_deployment

Without id, recent deployments newest first, with status and failure message, narrowed by kind + resource, status or project. With id, one in full with its build log's end.

Statuses: queued, building, deploying, success, failed. With id: error code, build settings, duration and the end of the build log; with id and resource, a deployment of another resource is refused.

## rollback_deployment

Put a resource back on an earlier successful deployment (default the one before live), as a new deployment; an instance's data and schema stay unchanged.

A website or service gets that build; an instance gets that revision's hooks, migrations and public files. pushToGit also restores the source on the linked GitHub branch.

## deploy_resource

Replace an instance's whole pb_hooks or pb_public folder (pb_migrations merges in), or a website's or service's whole source, then build it. Needs confirm.

write_cloud_files changes single files, create_upload_link takes big ones, and a finished Next.js build deploys with the pbc command in get_resource (cli). Without kind, the kind is detected from the files.

## create_upload_link

A portal link where the user drops files too big to send as content (images, video, many files) into an instance's pb_public, pb_hooks or pb_migrations at path.

Nothing changes until they drop them; the upload becomes one revision.

## get_revision

Without number, the file history of an instance or a website's or service's source, newest first, with who made each change. With number, one revision; changes: true shows what it changed.

For a website or service the history also says which revision is building and which is live. With number, the revision's files come a page at a time.

## list_cloud_files

List one folder of an instance's files (pb_hooks, pb_migrations, pb_public) or of a website's or service's source, now or at a revision, a page at a time; glob matches at any depth.

In pb_migrations each file says whether it ran; ran: false lists those that have not. An empty list right after a first deploy can mean the files are still being placed (get_deployment).

## restore_revision

Put an instance's hooks and public files, or a website's or service's source, back to a revision, as a new revision; withSchema also reverts newer migrations. dryRun shows the change.

withSchema refuses to delete data unless deleteData. dryRun also returns the current revision, to pass as baseRevision so a newer change is not overwritten.

## create_preview

Copy an instance, website or service to its own URL to try changes before live; it answers once the copy is ready, or after 45 seconds.

size sets a PocketBase copy's data: small (default), medium or full. lifetime permanent makes a lasting environment like staging. from copies an environment instead of live. If it is still creating after 45 seconds, list_previews shows when it is ready, usually within half a minute.

## list_previews

A resource's previews and permanent environments: status, URL, expiry, behind (source changes not yet brought in) and changed files; preview returns one in detail.

preview returns one with its data and cron settings. drafts: true lists file changes kept from a PocketBase's earlier previews, even discarded ones; create_preview draft reopens one.

## diff_preview

What ship_preview would do to its target (to): files applied, target-only changes kept, source-only files to warn about, conflicts.

conflicts: true returns the conflicting files with base, mine and theirs text. env: true compares env key names (no values) of a website's or service's copy with live.

## ship_preview

Apply only what a preview changed (hooks, migrations, public files or a build) to live or an environment (to). Records written on the preview are not shipped, nor settings like the app name.

The target keeps its own data, env and newer changes, runs new migrations and restarts once. Refused while conflicts remain (diff_preview, resolve_conflict). A preview closes once shipped; a permanent environment stays.

## update_preview

Bring the source's (live or an environment) newer files and migrations into a preview, keeping its own changes and data; same-line edits become conflicts for resolve_conflict.

Needed when list_previews shows behind above 0. keys instead copies those env values from live to a website's or service's copy.

## resolve_conflict

Settle one conflicting preview file: mine keeps the preview's version, theirs takes the target's (deleting the file if the target did), content saves the given text.

content can combine both changes. Shipping waits until no conflict is left.

## read_cloud_file

Read one file of an instance or a website's or service's source, now or at a revision: text up to 1 MB, 40,000 characters at a time (nextStart), larger or binary files as a link.

The returned revision is the baseRevision to pass to a write, so a newer change is not overwritten.

## search_cloud_files

Find a literal phrase in the text files of an instance or of a website's or service's source, like grep: each match with its path, line number and line.

glob narrows the files; truncated means narrow it and search again. A search that looked at no files says so.

## write_cloud_files

Create, overwrite, rename or delete named files of an instance or a website's or service's source, as one revision that goes live at once; other files are kept. Deleting needs confirm.

Instance folders: pb_hooks, pb_migrations, pb_public. Websites and services are built after the write. With baseRevision a newer change is never overwritten.

## edit_cloud_file

Replace oldText (unique in the file, or replaceAll) with newText in one text file of an instance or a website's or service's source; it goes live as one revision.

Websites and services are then built. With baseRevision it is refused if the file changed since. A migration that already ran never runs again; change the schema with a new migration.

## request_env_values

A portal link where the user types environment values, so secrets never pass through the chat. Up to 20 keys.

A blank key keeps its value, so it also rotates keys. Nothing changes until they save; redeploy afterwards for a website or service to read them.

## get_collection

Without collection, list an instance's collections; with collection, one in full: its id, fields with every option, API rules and indexes.

apply_collections replaces each field it is sent, options included, so send a field whole.

## list_records

Read a collection's records, up to 50 a page, by filter and sort (https://pocketbase.io/docs/api-rules-and-filters/) or id; count: true counts instead.

Filter example: "status = 'paid'"; sort example: "-created". fields picks columns; users' emails are left out unless fields names email.

## check_resource

Check an instance's security (risky API rules, public files, secrets in public build env) or performance (slow requests, missing indexes); findings come with fixes.

security: rules that let anyone change or delete records, public lists, unprotected files, and secrets in its project's public build env. performance: slow requests and fields needing an index, with the CREATE INDEX. Findings come most severe first.

## apply_collections

Create or update collections from PocketBase import JSON; unlisted collections and fields stay. dryRun shows changes and refusals first.

A listed field replaces the stored one, so send it whole; a field sent with its id under a new name is renamed. migration with dryRun adds the pb_migrations file. On a preview the change is recorded as a migration that ships.

## update_api_rules

Change who may list, view, create, update or delete a collection's records with PocketBase filter rules (https://pocketbase.io/docs/api-rules-and-filters/); "" lets anyone, null only superusers.

Example rule: "@request.auth.id = author". Only the rules sent change; the answer lists every rule after the change.

## write_records

Create up to 100 records of one collection; mode upsert updates a record whose id exists (unsent fields kept) and creates the rest. On a preview, records never ship.

files fills a single record's file fields. More than 5 records: the first 2 are written alone as a trial, and the rest are sent only if both succeed (stopped says so otherwise; then resend only the records after the first 2, since those 2 may already exist). Failures are listed by position and the rest kept; warnings name values PocketBase stored empty. On live every call needs confirm; on a preview none does, and the records stay there and never ship.

## delete_collection

Delete a collection with its records and files; confirmName repeats its name. restore_backup cannot bring the collection back.

Refused while another collection relates to it. A backup is taken first unless backupFirst is false; restoring that backup into a new instance can bring the collection back.

## remove_fields

Delete fields (columns) from a collection with their data; other fields are kept. restore_backup does not undo the deletion.

A backup is taken first unless backupFirst is false. The instance replays the removal on restart, so only restoring that backup into a new instance brings the fields back.

## restore_backup

Replace all of an instance's data with one of its backups (get_resource lists them); schema changes made since are replayed on restart, so deleted collections and fields stay deleted.

Records and files come back; schema changes made since the backup are replayed on restart. The current data is backed up first unless backupFirst is false.

## read_pocketbase_api

Send one GET to an instance's own routes or Web API (https://pocketbase.io/docs/api-records/) as a visitor, a user or the superuser, to test what a route or API rule returns; the app's code runs.

The superuser may call only the app's own routes. The app's code runs, even on GET, so a route that writes on GET writes here too.

## write_pocketbase_api

Send one POST, PATCH, PUT or DELETE to an instance's own routes or Web API (https://pocketbase.io/docs/api-records/) as a visitor, a user or the superuser; the app's code runs.

It may change data or send email. The superuser may call only the app's own routes. On live every call needs confirm; on a preview only a DELETE or a call as the superuser does.

## create_test_user

Add a verified test user to an auth collection, to act as with read_pocketbase_api or write_pocketbase_api as "user"; no password is taken or returned.

The email is a generated test-…@example.com unless given. delete_record removes it.

## update_pocketbase_settings

Change settings sections; unsent fields are kept, and runtime restarts the instance. smtp and secrets are refused.

Typical: meta.appName, meta.appURL, meta.senderAddress. smtp is managed by PocketBase Cloud and secrets are typed in the admin dashboard; "(set)" keeps a secret.

## send_test_email

Send a sample of an instance's auth email (verification, password-reset or email-change) to an address, to check mail settings and the template; its links do not work.

It goes through the instance's SMTP; with SMTP off the instance has no mail server and nothing is sent. A real password reset is requested with write_pocketbase_api POST /api/collections/<collection>/request-password-reset and body {"email": ...}, which sends a working link.

## search_docs

Search the PocketBase and PocketBase Cloud guide (auth, records, realtime, files, hooks, rules, SDK, pbc CLI) for the current API: recipes (a ref like R-AUTH-02), task guides, tool details and the tools for a task.

Returns whole recipes (a ref like R-AUTH-02 reads one in full), the tools for the task, and the portal page for a task done there. It also finds this server's skills and each tool's details, for clients that do not load skills.

## get_overview

The account in one call: plan (canDeploy, trial days left), projects with resource counts, resources needing attention or mid-deploy, deploys failed in 7 days, and what to do next.

account.canDeploy says whether creating and deploying work now; when it is false, next says what to do about the plan.

## diagnose_resource

Check one resource and say what is wrong: status, recent deploys, runtime log errors, failing requests and 5xx, database reach and custom domain.

Returns a verdict (critical, warning, in_progress while it deploys, incomplete, healthy) with each issue's next step; hours groups failures over a window.

## list_starters

Finished PocketBase apps to start from: blog, waitlist landing page, store, booking, messaging, team workspace, dashboard, app with accounts, and an API for your own frontend.

create_resource with starter makes one, live in about a minute with collections, sample data, hooks and pages.
