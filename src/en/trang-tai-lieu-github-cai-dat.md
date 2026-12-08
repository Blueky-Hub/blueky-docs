---
title: Set up docs sync with GitHub
nav_title: Set up GitHub
description: Create a GitHub repo from the template, enter it in Docs settings, preview, sync, pick a schedule or webhook and paste a token to push edits.
---

You can write docs as Markdown in a public GitHub repo (people or AI agents can both write there) and let the site stay in step with it. WordPress still decides which docs are published; the repo is the public mirror and the place to write.

## Repo layout

```tree
docs.config.json
src/
  vi/
    doc-name.md
  en/
    doc-name.md
assets/
  image.png
```

`docs.config.json` declares the languages, doc sets, navigation tree and conflict policy. Each doc is a file in `src/<language>/`; the same file name in two languages is two translations of one doc. Images live in `assets/` and are used as `/assets/…`.

## How to use it

Open **Blueky › Settings › Docs settings** (Addon group), or press **GitHub sync…** on the Docs structure screen.

::: steps
@step Make a repo from the template
Open `github.com/Blueky-Hub/blueky-docs-template`, press **Use this template** and keep the new repo public.

@step Enter the repo
Type `owner/repo-name` in **Repo and branch**, enter the branch (default `main`) and press **Save**. The status changes from **Not set up** to **Connected**.

@step Preview, then sync
**Preview** shows what would change and writes nothing. **Sync now** applies it.

@step Pick how it runs
Set **Run** to **Manually**, **Every 15 min**, **Hourly** or **Daily**; or turn on **Update on push** (webhook) so the site updates right after each push.

@step Push edits back (optional)
Paste a fine-grained token with `Contents: read and write` on this repo only into **Token**.
:::

## The settings

| Label | Value | Notes |
|---|---|---|
| **Repo and branch** | `owner/repo-name`, branch | A public repo with `docs.config.json`, `src/<language>/*.md`, `assets/` |
| **Token** | GitHub token | Only needed to push; stored in the database and never shown again; **Delete saved token** removes it. Not needed to pull from a public repo |
| **Run** | Manually, Every 15 min, Hourly, Daily | Default Manually |
| **Direction** | **Both ways**, **GitHub → site (mirror)**, **Site → GitHub** | Default Both ways |
| **If both change a page** | **GitHub**, **Site**, **Ask me** | Default GitHub; see [Conflicts and deletes](trang-tai-lieu-github-xung-dot) |
| **File deleted on GitHub** | **Ask me (button)**, **Move page to trash** | Default Ask me |
| **Update on push** | on/off | When on, the **URL** and **Secret** appear |

## Webhook for instant updates

Turn on **Update on push**, then in the GitHub repo go to Settings → Webhooks → Add. Paste the **URL** and **Secret** shown on this page, set the content type to `application/json` and choose “Just the push event”.

## The repo still has sample pages

If the repo still has the sample pages of the template and the site already has its own docs, the site does not pull them by itself. The box **The repo still has the sample pages** lets you choose: **Push the site's pages first**, **Remove the sample content from the repo** (both need a token) or **Pull the sample pages anyway** (they join your docs as a "Get started" set).

## Good to know

- When nothing is new, each run sends one very light request to GitHub. With a new commit the site downloads the repo once and only writes the docs whose file changed.
- The push direction bundles every change (docs edited on the site, the navigation tree, new images) into **one commit**. The first push sends every published doc.
- Drafts, private and password-protected docs are never pushed.
- The repo name in the status bar is a public link; press it to open the repo. The truth vault has a **View docs** button in its top bar.
- The sync skips oversized images, half-downloaded ZIP files and wrongly typed data instead of loading a broken copy; a doc with a duplicate address is skipped with a warning.
- Limits: a Markdown file up to 1 MB, an image or video up to 10 MB. The site only accepts `png`, `jpg`, `gif`, `webp`, `avif`, `svg` images and `mp4`, `webm` videos in `assets/`, page file names use `a-z`, `0-9` and `-`, and at most 5,000 files are read each time the repo is downloaded. The repo must be readable in one GitHub call (about 100,000 entries).
- Background runs (schedule or webhook) run as the first administrator, so content is stored just as when you press the button.
- A renamed file (`git mv`) is recognised: the doc keeps its ID, translations and place; the old address redirects. Rename it in both languages at once.

::: tip Writing with an AI agent?
Keep **If both change a page** on **GitHub**. Edits made on the site are never lost: the overwritten version is kept as a draft.
:::

## Next steps

Read [Conflicts and deletes in sync](trang-tai-lieu-github-xung-dot) to understand the **Needs your attention** box, and [Docs MCP abilities](trang-tai-lieu-mcp) if you want Claude to run the sync for you.
