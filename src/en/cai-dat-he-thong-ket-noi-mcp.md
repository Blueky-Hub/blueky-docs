---
title: Connect Claude and AI agents to your site
nav_title: MCP connection
description: Install MCP Adapter and Enable Abilities for MCP, turn on Claude sign-in or use an Application Password for Claude Desktop, Code and Cursor, then see abilities.
---

MCP is how an AI assistant such as Claude reads and edits your website through Blueky, with the permissions of the WordPress account you connect with. Blueky needs two free plugins from WordPress.org to open this door, and gathers the connection steps on the [Dashboard](lam-quen-blueky-man-tong-quan).

## Install the two MCP plugins

While a plugin is missing, the **Dashboard** shows **Connect AI to this site (MCP)** in the **To do** box, and an **AI connection (MCP)** box lists each plugin with its status. A similar reminder appears on the WordPress Dashboard and Plugins page; you can turn that reminder off for yourself.

::: steps
@step Click Install & activate
The button installs **MCP Adapter** and then **Enable Abilities for MCP**. It needs WordPress 6.9 or newer (otherwise the button becomes a "Needs WordPress 6.9+" label) and an account that can install plugins (otherwise the label says "Ask an administrator to install").

@step Read the result
"MCP is ready. AI tools can connect now." means you are done. Each plugin shows **Active**, **Installed, not active**, **Not installed**, or **Built into another plugin** when another plugin already carries the MCP Adapter library (Blueky then does not turn on a second copy, to avoid a crash).

@step Handle a plugin that crashes
If a plugin crashes the site when activated, Blueky leaves it off and shows a notice with the error details; usually another plugin conflicts or the server PHP is too old. Send that notice to Blueky through [Blueky Support](lam-quen-blueky-ho-tro).
:::

## Connect Claude (recommended)

The **Connect an Agent (MCP)** box has a **Claude** row that connects with your WordPress sign-in, no password needed.

::: steps
@step Turn on Claude sign-in
If the row says "Sign-in for Claude is off", click **Turn on Claude sign-in** and confirm. The site must run on HTTPS; otherwise the row says "Claude needs the site on HTTPS."

@step Copy the connector address
Click **Copy** next to **Claude connector address**.

@step Add the connector in claude.ai
The question mark beside the word Claude opens **How to connect Claude**: open claude.ai (or the Claude app) → Customize → Connectors, click + → Add custom connector, name it, paste the address into Remote MCP server URL and click Add. Click Connect, sign in with your WordPress account and approve.

@step Use it in a chat
Turn the connector on from the tools menu of the chat, then ask Claude to work on the site.
:::

## Other agents: Claude Desktop, Claude Code, Cursor

Open the **Other agents (Claude Desktop, Claude Code, Cursor…)** section. It signs in with an Application Password of your account, never your real password.

| Row | What to do |
|---|---|
| **MCP address (password)** | **Copy** the site's MCP server address. |
| **Agent config** | **Copy config** to get a sample MCP configuration, paste it into the agent's settings file, then replace `<PASTE-APPLICATION-PASSWORD>` with an **Application Password** created on the [Your profile](lam-quen-blueky-ho-so-cua-ban) page. |

The sample runs the `@automattic/mcp-wordpress-remote` package through `npx`, so your computer needs Node.js.

## Blueky abilities

An ability is a specific job AI may do (read a list, sync, change a setting…). The **AI connection (MCP)** box has a line "n Blueky abilities available to AI over MCP" with a **Show list** link; the modules table in [Blueky Add-ons](cai-dat-he-thong-addon) has an **MCP abilities** column for each module. The Site connector module offers `blueky-site/list-connected-items` and `blueky-site/sync-connected-sites`.

## Troubleshooting

- The "MCP not ready" label: one of the two plugins is missing; click **Install & activate**.
- "Could not install the MCP plugins." Try again, and send Blueky the detail if one is shown.
- The Claude row says "Claude needs the site on HTTPS.": move the site to HTTPS, then turn on Claude sign-in.

## Next steps

::: cards 2
- [](cai-dat-he-thong-cai-dat-ai) {sparkles} — Add API keys so AI can write content
- [](cai-dat) {rocket} — The steps to install Blueky from scratch
:::
