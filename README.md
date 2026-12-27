<p align="center">
  <img src="assets/logo.svg" alt="PocketBase Cloud" width="96" height="96">
</p>

<h1 align="center">PocketBase Cloud MCP Server</h1>

<p align="center">
  <b>The official Model Context Protocol (MCP) server for PocketBase Cloud: a hosted bridge that lets your AI assistant build, preview and ship PocketBase apps in your PocketBase Cloud account — PocketBase instances, websites and services, deploys and logs, previews and revisions, and the collections and records inside each instance.</b>
</p>

<p align="center">
  <a href="https://modelcontextprotocol.io"><img src="https://img.shields.io/badge/Model_Context_Protocol-compatible-000000?logo=modelcontextprotocol&logoColor=white" alt="Model Context Protocol compatible"></a>
  <a href="server.json"><img src="https://img.shields.io/badge/MCP_Registry-com.pocketbasecloud-000000?logo=modelcontextprotocol&logoColor=white" alt="MCP Registry: com.pocketbasecloud"></a>
  <a href="#how-it-works"><img src="https://img.shields.io/badge/Auth-OAuth_2.1%20%7C%20CLI%20token-2EBC4F" alt="Auth: OAuth 2.1 or CLI token"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-F04E23" alt="License: Apache 2.0"></a>
</p>

<p align="center">
  <a href="https://github.com/pocketbasecloud/mcp/stargazers"><img src="https://img.shields.io/github/stars/pocketbasecloud/mcp?style=social" alt="GitHub stars"></a>
  <a href="https://glama.ai/mcp/connectors/com.pocketbasecloud/mcp"><img src="https://glama.ai/mcp/connectors/com.pocketbasecloud/mcp/badges/score.svg" alt="PocketBase Cloud MCP connector – tool definition quality and endpoint health on Glama"></a>
  <a href="https://www.tensorblock.co/mcp/servers/github-pocketbasecloud-mcp-ae37c53b"><img src="https://mcp-index.tensorblock.co/v1/servers/github-pocketbasecloud-mcp-ae37c53b/badge.svg" alt="Indexed on TensorBlock MCP Index" /></a>
</p>

<p align="center">
  <a href="https://mcp.pocketbasecloud.com/"><b>Connect page</b></a> ·
  <a href="#tools"><b>Tools</b></a> ·
  <a href="#data-and-security"><b>Data and security</b></a> ·
  <a href="https://pocketbasecloud.com"><b>PocketBase Cloud</b></a>
</p>

<p align="center">
  <img src="assets/demo.gif" alt="Asking an AI assistant to build a waitlist page: it calls list_starters, create_resource with the landing starter, get_deployment and check_resource on PocketBase Cloud, returns the live link, and the live waitlist page opens" width="900">
</p>

---

**PocketBase Cloud** is the all-in-one PocketBase platform for building with AI: database, login, file storage,
websites and services in one place. Connect your account once, then ask your assistant in plain words; it picks and
runs the right actions.

With the PocketBase Cloud MCP Server, your assistant can:

* **Start an app:** create a PocketBase instance, empty or from a ready-made starter (blog, store, booking and more).
* **Build it:** design collections and API rules, write hooks, and deploy static sites, websites and services.
* **Try changes safely:** make schema, rule and file changes on a preview, a copy at its own link, before they go
  live, then ship the preview.
* **Find out why something broke:** read runtime logs and build output, diagnose a failing resource, and roll back a
  deploy or restore an earlier version of its files.
* **Work with data:** read, count and write records, and test what an API rule lets a visitor or a user see.
* **Harden an instance:** review API rules for security gaps, find slow requests, and back up before risky changes.

> [!IMPORTANT]
> **You choose the access when you connect:** read and write, build in previews, or read only, and all projects or a
> single one. [Options](#options) in the server URL can narrow a connection, never widen it. Deleting or restoring
> anything needs your explicit approval of that exact change.

## One-click setup

Pick your AI client below. Each button uses your client's native install link, so you don't need to edit any JSON
config by hand.

<table align="center">
  <tr>
    <td align="center" width="200">
      <a href="https://cursor.com/en/install-mcp?name=pocketbasecloud&config=eyJ1cmwiOiJodHRwczovL21jcC5wb2NrZXRiYXNlY2xvdWQuY29tL21jcCJ9">
        <img src="https://img.shields.io/badge/Cursor-000000?style=for-the-badge&logo=cursor&logoColor=white" alt="Add to Cursor"><br>
        <b>Add to Cursor</b>
      </a>
      <br><sub>Build on PocketBase from your editor.</sub>
    </td>
    <td align="center" width="200">
      <a href="https://vscode.dev/redirect/mcp/install?name=pocketbasecloud&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.pocketbasecloud.com%2Fmcp%22%2C%22type%22%3A%22http%22%7D">
        <img src="https://img.shields.io/badge/VS_Code-0098FF?style=for-the-badge&logoColor=white" alt="Add to VS Code"><br>
        <b>Add to VS Code</b>
      </a>
      <br><sub>Use it from GitHub Copilot.</sub>
    </td>
    <td align="center" width="200">
      <a href="#claude-and-chatgpt">
        <img src="https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Add to Claude"><br>
        <b>Add to Claude</b>
      </a>
      <br><sub>Add it as a custom connector.</sub>
    </td>
    <td align="center" width="200">
      <a href="#claude-and-chatgpt">
        <img src="https://img.shields.io/badge/ChatGPT-10A37F?style=for-the-badge&logoColor=white" alt="Add to ChatGPT"><br>
        <b>Add to ChatGPT</b>
      </a>
      <br><sub>Add it as a custom MCP server.</sub>
    </td>
  </tr>
</table>

The server URL, for any other client:

```
https://mcp.pocketbasecloud.com/mcp
```

Paste it exactly: the address ends in `/mcp`.

### Let your agent do the setup

Most AI coding agents can add the server and start sign-in themselves. Paste this into your agent:

```
Add the PocketBase Cloud MCP server https://mcp.pocketbasecloud.com/mcp to this agent
(remote, Streamable HTTP, OAuth), following https://mcp.pocketbasecloud.com/.
Then start the authentication flow so I can sign in to PocketBase Cloud.
```

### Claude and ChatGPT

**Claude (claude.ai and Claude Desktop), with the plugin.** On a paid plan, the plugin brings the skills too:

1. **Customize → Plugins**, then **Add → Add marketplace**, and enter `pocketbasecloud/mcp`.
2. Install **PocketBase Cloud**.
3. Open the plugin's **Connectors** tab and connect `pocketbasecloud`: sign in to PocketBase Cloud, then choose the
   access and the project. Installing alone does not connect it.

A plugin added there is saved to your Claude account, so Claude Code has it too when you sign in with the same
account.

**Claude (claude.ai and Claude Desktop), server only**

1. **Customize → Connectors**, then **+ Add → Add custom connector**.
2. Name it (for example *PocketBase Cloud*), paste the server URL, and continue. If asked how Claude identifies
   itself, choose **Register automatically**. Click **Add**.
3. Click **Connect**, sign in to PocketBase Cloud, then choose the access and the project.

On a Team or Enterprise plan, an owner adds it once under **Organization settings → Connectors → Add → Custom →
Web**; then each member clicks **Connect**.

**ChatGPT**

1. **Plugins → + → Add custom MCP server.**
2. Name it, enter the server URL under **Connection** with **OAuth** authentication, accept the warning about
   custom servers, then **Create as a plugin**.
3. Install the plugin, sign in to PocketBase Cloud when ChatGPT asks, then type `@` in a chat to use it.

### Other clients

| Client | Command or configuration |
| --- | --- |
| Claude Code | `claude mcp add --transport http pocketbasecloud https://mcp.pocketbasecloud.com/mcp`, then run `/mcp` in a session to sign in |
| Claude Code (plugin, with skills) | `/plugin marketplace add pocketbasecloud/mcp`, then `/plugin install pocketbase-cloud@pocketbase-cloud` |
| Cline | MCP Servers → Remote Servers → Edit Configuration, and add `"pocketbasecloud": { "type": "streamableHttp", "url": "https://mcp.pocketbasecloud.com/mcp" }` under `mcpServers`. Sign in when Cline opens the browser. See [`llms-install.md`](llms-install.md) |
| Codex | `codex mcp add pocketbasecloud --url https://mcp.pocketbasecloud.com/mcp`, then `codex mcp login pocketbasecloud` |
| Cursor | The **Add to Cursor** button above, or `"pocketbasecloud": { "url": "https://mcp.pocketbasecloud.com/mcp" }` under `mcpServers` in `.cursor/mcp.json` |
| Cursor (plugin, with skills) | **PocketBase Cloud** in the Cursor Marketplace once it is listed. Until then, copy this repository (a copy, not a symlink) into `~/.cursor/plugins/local/pocketbase-cloud` and reload Cursor. Keep only one PocketBase Cloud server: remove the one in `.cursor/mcp.json` if you added it |
| VS Code / GitHub Copilot | The **Add to VS Code** button above, or `"pocketbasecloud": { "type": "http", "url": "https://mcp.pocketbasecloud.com/mcp" }` under `servers` in `.vscode/mcp.json` |
| Devin Desktop (formerly Windsurf) | In the Cascade panel, **… → Open MCP config file**, and add `"pocketbasecloud": { "url": "https://mcp.pocketbasecloud.com/mcp" }` under `mcpServers`. For the Devin agent: `devin mcp add pocketbasecloud https://mcp.pocketbasecloud.com/mcp`, then `devin mcp login pocketbasecloud` |
| Gemini CLI | `gemini extensions install https://github.com/pocketbasecloud/mcp`, then `/mcp auth pocketbasecloud` |
| Any other MCP client | The server URL, with the Streamable HTTP transport and OAuth |

**Scripts and CI:** instead of signing in, send a PocketBase Cloud access token (portal → Account → Access tokens)
to `https://mcp.pocketbasecloud.com/mcp/token` as `Authorization: Bearer <token>`. See [How it works](#how-it-works).

## Contents

* [One-click setup](#one-click-setup)
* [Plugin packaging and compatibility](#plugin-packaging-and-compatibility)
* [Tools](#tools)
* [Options](#options)
* [Before you start](#before-you-start)
* [Data and security](#data-and-security)
* [How it works](#how-it-works)
* [Example prompts](#example-prompts)
* [Skills](#skills)
* [Troubleshooting](#troubleshooting)
* [Security](#security)
* [Support and feedback](#support-and-feedback)
* [Disclaimer](#disclaimer)

---

## Plugin packaging and compatibility

This repository publishes the same MCP server and skills in several package formats, so each client can use its
native discovery and installation flow:

| Format | Manifest and configuration | Shared components |
| --- | --- | --- |
| [Agent Plugins v1](https://agent-plugins.org/) | [`plugin.json`](plugin.json) and [`mcp.json`](mcp.json) | [`skills/`](skills/) |
| Claude plugin (Claude Code, claude.ai, Claude Desktop) | [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json) and [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) | [`.mcp.json`](.mcp.json) and [`skills/`](skills/) |
| Cursor plugin | [`.cursor-plugin/plugin.json`](.cursor-plugin/plugin.json) | [`.mcp.json`](.mcp.json) and [`skills/`](skills/) |
| Gemini CLI extension | [`gemini-extension.json`](gemini-extension.json) | MCP server configuration embedded in the manifest, and [`skills/`](skills/), which Gemini CLI loads from the extension |
| MCP Registry | [`server.json`](server.json) | Remote server metadata |

Both `mcp.json` and `.mcp.json` are intentional: Agent Plugins requires the root `mcp.json` and its portable
transport vocabulary (`streamable-http`), while Claude and Cursor read `.mcp.json` with theirs (`http`). Gemini
CLI names the Streamable HTTP endpoint `httpUrl`. Keep the endpoint the same in all of them; `npm run validate`
checks it.

## Tools

47 tools in 8 groups. Every connection gets every group; the access you chose decides which of them may change
anything. The live list is on the [connect page](https://mcp.pocketbasecloud.com/).

| Group | Tools |
| --- | --- |
| Account | `get_overview` |
| Resources | `list_starters`, `get_resource`, `create_resource`, `restart_resource` |
| Deploys, files and previews | `diagnose_resource`, `get_logs`, `get_deployment`, `rollback_deployment`, `deploy_resource`, `list_cloud_files`, `read_cloud_file`, `search_cloud_files`, `edit_cloud_file`, `write_cloud_files`, `create_upload_link`, `get_revision`, `restore_revision`, `create_preview`, `list_previews`, `diff_preview`, `update_preview`, `ship_preview`, `discard_preview`, `resolve_conflict` |
| Database (inside an instance) | `get_collection`, `list_records`, `check_resource`, `apply_collections`, `update_api_rules`, `write_records`, `delete_record`, `create_backup`, `run_cron`, `get_pocketbase_settings`, `update_pocketbase_settings`, `send_test_email` |
| Database admin | `truncate_collection`, `delete_collection`, `remove_fields`, `restore_backup`, `delete_backup` |
| Testing | `read_pocketbase_api`, `write_pocketbase_api`, `create_test_user` |
| Environment variables | `request_env_values` |
| Docs | `search_docs` |

**Done in the portal, on purpose:** custom domains, GitHub pushes, private access, moving an instance, continuous
backup, deleting a resource, and typing secret values. The assistant gives you the link to the right portal page
(`request_env_values` opens the env page with the names filled in), so a secret never passes through the
conversation.

A call to a tool name from an earlier version answers with the tool that does that job now.

## Options

Add these to the server URL's query string. They can narrow what you approved when signing in, never widen it.

| Option | Default | Effect |
| --- | --- | --- |
| `read_only` | `false` | Only tools that read, plus the dry runs that show a change without making it. |
| `project_ref` | none | Limit every tool to one project. |

For example: `https://mcp.pocketbasecloud.com/mcp?read_only=true&project_ref=<project id>`.

## Before you start

### Prerequisites

* A **PocketBase Cloud account**. You sign in on the PocketBase Cloud portal when you connect.
* What you can create and deploy depends on your **plan**; new accounts start with a Free trial.
* A finished build made on your machine (such as a Next.js build) deploys with the PocketBase Cloud CLI, `pbc`;
  the server gives you the exact command. Source code deploys without it.
* An MCP client that supports remote servers (Streamable HTTP) and OAuth. For Claude, adding a custom connector
  needs a plan that allows it.

## Data and security

* **Each connection has its own token.** Signing in stores the connection you approved, with a token made for that
  connection alone, limited to the access and projects you chose. Disconnecting the agent in PocketBase Cloud revokes
  it at once. Your assistant gets its own token, valid for an hour and refreshed automatically; it never sees your
  PocketBase Cloud credentials.
* **Connections end when unused.** Remove the app in your assistant to disconnect; a connection is deleted after
  30 days without use.
* **No copies of your data.** The server never stores records, files or logs from your instances; it passes them
  to your assistant and forgets them.
* **Minimal telemetry.** For reliability it records each tool call (the tool, its target, the outcome, a shortened
  error and the duration) with a pseudonymous ID, and deletes those records after 90 days. It never records what
  you asked.
* **Guardrails on changes.** Tools that delete or restore need your approval twice: the assistant asks in chat and
  sends `confirm: true`, then your client shows an approval form where it can. A schema, rule, hook or file change to
  a live instance that holds records goes to a preview first, unless you ask to change live. Deleting a collection
  also needs its name typed again; bulk deletes and restores back the instance up first. A backup brings records
  back, not a deleted collection or field.
* **Instance credentials are never held.** Database tools reach an instance through PocketBase Cloud, and only the
  calls those tools make are allowed: no instance settings, no backup downloads, no writes to system collections
  such as `_superusers`.
* **Untrusted content is fenced.** Records and logs come back inside `<untrusted-data-…>` tags, so the model treats
  them as data, not instructions.

See the [privacy policy](https://pocketbasecloud.com/privacy) and [terms](https://pocketbasecloud.com/terms).

## How it works

```
Your AI client ──Streamable HTTP──▶ mcp.pocketbasecloud.com/mcp ──▶ PocketBase Cloud API
                                                                 └─▶ your PocketBase instances (through PocketBase Cloud)
```

### Sign-in (OAuth 2.1)

The server supports OAuth 2.1 with dynamic client registration. When your client connects, it opens the PocketBase
Cloud portal, where you sign in as usual and choose the access 
(all, or one). The access is read and write, build in previews (changes land only in previews), or read only, and the
projects are all of them or one. Each token refresh renews the connection, so it stays valid while you use it.

### Access token (scripts and CI)

For automation, send a PocketBase Cloud access token to its own address, `/mcp/token`:

```sh
claude mcp add --transport http pocketbasecloud \
  "https://mcp.pocketbasecloud.com/mcp/token?project_ref=<project id>&read_only=true" \
  --header "Authorization: Bearer <token>"
```

`/mcp` itself takes only sign-in, and answers a token with an error naming `/mcp/token`. The token's own project and
permissions apply, and the URL can only narrow them. Interactive clients should use sign-in.

## Example prompts

* "Build me a waitlist page that saves sign-ups, and give me the live link."
* "Add a gift note field to the orders in `shop-db`, and let me try it on a preview before it goes live."
* "My app is failing. Find out what broke and fix it."
* "Check `shop-db` for security gaps anyone could exploit, and tell me how to close them."
* "What's running in my PocketBase Cloud account, and does anything need my attention?"
* "Add Stripe Checkout to my store, and tell me which keys to set."

## Skills

[`skills/`](skills/) holds workflows that every plugin in this repository installs. The server also serves them over
the MCP skills extension (`skill://pocketbasecloud/<name>/SKILL.md`), so a client with skills support gets them
without the plugin.

| Skill | Use it for |
| --- | --- |
| [`ship-app`](skills/ship-app/SKILL.md) | Put a site or app change online, and check it really is live. |
| [`change-schema`](skills/change-schema/SKILL.md) | Rename, retype or constrain fields that already hold records, without losing data. |
| [`launch-for-a-newcomer`](skills/launch-for-a-newcomer/SKILL.md) | Take someone with no technical background from an idea to a live app, in plain words. |
| [`stripe-payments`](skills/stripe-payments/SKILL.md) | Take payments with Stripe Checkout in a PocketBase app. |
| [`pocketbase-cloud-tools`](skills/pocketbase-cloud-tools/SKILL.md) | Limits, edge cases and related tools for each tool, beyond its short description. |

With a plain MCP setup and no skills support, copy a skill's folder into your client's skills directory, or ask your
assistant to read the `SKILL.md`.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| "There was a problem connecting" | Check the URL ends in `/mcp`: `https://mcp.pocketbasecloud.com/mcp`. |
| The tools don't appear | Finish the PocketBase Cloud sign-in, and enable the connector for the chat. If needed, remove and add it again. |
| Only reading tools appear | The connection is read-only, from the sign-in choice or `read_only=true`. Reconnect and choose read and write. |
| Changes land only in a preview | The connection is "build in previews", or the instance holds records and you didn't ask to change live. Ship the preview, or ask to change live. |
| A tool name from an older setup is refused | The tool was replaced; the error names the one that does that job now. |
| Only one project is visible | The connection is limited to one project. Reconnect and choose all projects, or drop `project_ref`. |
| Asked to sign in again | A connection unused for 30 days ends; sign in again. |
| Cursor sign-in fails with "Invalid redirect URI" | Update Cursor. Current versions sign in through `http://localhost`; older ones used a `cursor://` callback, which the server doesn't accept. |
| Claude asks how it identifies itself | Choose **Register automatically**. |

## Security

Found a security issue? Please don't open a public issue; see [SECURITY.md](SECURITY.md).

## Support and feedback

* **Find this useful?** [Star the repo](https://github.com/pocketbasecloud/mcp/stargazers) ⭐ so other PocketBase builders can find it.
* **Bugs and ideas:** [open an issue](https://github.com/pocketbasecloud/mcp/issues/new/choose).
* **Account, billing and platform questions:** [PocketBase Cloud](https://pocketbasecloud.com).
* **Contributing:** see [CONTRIBUTING.md](CONTRIBUTING.md).

## Disclaimer

PocketBase Cloud is independent of the [PocketBase](https://pocketbase.io) open source project. The server is a
hosted service at `mcp.pocketbasecloud.com`; this repository holds its documentation, client manifests, MCP
Registry entry and skills, not the server's code. Tool names and behavior may change as the service evolves; the
live list is on the [connect page](https://mcp.pocketbasecloud.com/).
