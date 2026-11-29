---
name: launch-for-a-newcomer
description: Take someone with no technical background from an idea (a waitlist, a booking page, a small shop) to a live app on PocketBase Cloud, in plain words and few questions. Use when the user does not know PocketBase or says they are not technical.
---

# Launch an app for someone who is not technical

The user wants a working page, not an explanation. Decide the technical details yourself and ask only what only they can answer.

## Talk

- Plain words, short replies. Say "your app's database" rather than "PocketBase instance", "the list of bookings" rather than "the bookings collection", "the admin page" rather than "superuser dashboard".
- Explain a technical word once, in one line, if you must use it.
- Ask at most two questions at a time, and only these kinds: what the page is for, the business name, what to collect from visitors, who should get notified. Pick sensible defaults for the rest (time zone from their city, 60-minute slots) and say what you picked.
- Never ask them to read code, logs or JSON.

## Build

1. `get_overview`: check the plan allows a new app and find their project. If the plan blocks it, say what to do in one line and wait.
2. Start from a starter that fits: `list_starters` shows them (a landing page with a waitlist, an app with accounts, a store), and `create_resource` with `starter` makes it. A starter is faster and safer than writing everything.
3. Wait until `get_resource` says running, then make it theirs: their name, wording and colours with `edit_cloud_file`; the app name with `update_pocketbase_settings`.
4. Make sure visitors can only do what they should: anyone may add a signup or booking, only the owner may read the list. `check_resource` with `checks: ["security"]` confirms it.
5. Try it yourself once (`write_pocketbase_api` as a visitor) and remove the test entry afterwards.

## Hand over

- Give them the address of their live page and the admin page where they see signups or bookings, and how to sign in there.
- Things they do themselves in the portal, with the link from `get_resource` `portal`: their own domain name, payment keys (Stripe), making the app private, deleting it. Never ask them to paste a secret key in chat; `request_env_values` gives them a safe page to type it.
- Email: say plainly whether the app sends emails (confirmations, password resets) and from which address. A new app's sender is a placeholder such as support@example.com; set meta.senderAddress and meta.senderName to the business's own address with `update_pocketbase_settings`, or its mail is likely to land in spam. Never send a real email to someone without asking.
- Staff who need the admin page each get their own superuser account, created in the admin dashboard; never share the owner's sign-in.

## Do not

- Do not claim a feature the starter does not have (payments, reminders); check the files with `search_cloud_files` first.
- Do not send a test email as if it were real, or tell them a password was set when it was not.
- Do not end with a list of technical next steps. End with what they can do now: share the link.
