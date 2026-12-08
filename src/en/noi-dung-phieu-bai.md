---
title: "Content funnel: articles in Know, Trust, Love stages"
nav_title: Content funnel
description: Split articles into funnels with three stages, Know, Trust and Love, link one article to the next and lead readers to the right sales page.
---

The **Content funnel** turns your blog into a path: strangers read a **Know** article, come to trust you through a **Trust** article, then choose you at a **Love** article and go on to a product page. You arrange every article on one screen instead of posting them at random.

## Funnels and the three stages

Each funnel is a WordPress category. Each funnel always has exactly three stages:

| Stage | Role |
|---|---|
| **Know** | Strangers find you: name the pain |
| **Trust** | Readers trust you: proof, method, true stories |
| **Love** | Readers choose you: what makes you different, lead to the sales page |

The **Love** stage holds one article, the one that sells. Know articles link to Trust articles, Trust articles link to the Love article, and a link may go to another funnel. Funnel articles form a flat list, with no sub-articles.

## Open the Structure screen

Open the funnel's Structure screen at `admin.php?page=blueky&view=posts` (the sidebar only keeps the **Posts** list for writing and editing). Each funnel is a tab with its article count; inside are three boxes, Know, Trust and Love. The Love box shows a count like "n / 1" because it takes a single article. Buttons on the top bar:

- **New funnel**: type a funnel name and confirm. It needs permission to manage categories.
- **Import from blog**: moves the default WordPress posts into the funnel. It shows only while blog posts remain and you can manage categories and edit other people’s posts.
- **View modes**: **Table view**, **Funnel map** and **View articles** (opens the site's Blog page).
- **Rename funnel**: a link next to the selected funnel's tab, opening the category edit screen.

## How to use it

::: steps
@step One funnel per topic
Press **New funnel** to create a box with three stages: Know, Trust, Love.

@step Add articles
Type a title in the **New article title…** box at the bottom of a funnel, pick the stage in the box next to it and press **Add**. A new article is a draft. Press the plus next to a stage name to preselect that stage.

@step Drag to arrange
Drag an article to another stage or change the order; **Undo** and **Redo** are on the top bar. Details in [Drag to arrange the tree](noi-dung-sap-xep). Articles with no stage sit in the **No stage yet** box.

@step Link the path
Click an article to open [Quick edit](noi-dung-sua-nhanh) and choose where it leads. The Love article points to a product page.

@step Check the map
Open the [Funnel map](noi-dung-phieu-so-do) to see every link and what is still missing.
:::

## Link articles and set the product page

In the Quick edit drawer of an article, the extra fields depend on the article's stage:

- **Know article**: a **Leads to Trust articles** field. You can pick Trust articles of another funnel; articles of the same funnel come first.
- **Trust article**: a **Leads to the Love article** field. Left empty, it defaults to the Love article of its own funnel (the row shows "(default)").
- **Love article**: a **Product page** field, chosen from **Products** (WooCommerce), **Pages** or **From connected sites**. Choosing **Default (…)** uses the default product page set on the Funnel map.
- **Funnel**: a funnel selector that appears when the site has two or more funnels. Moving a Love article to a funnel that already has one says that funnel already has a Love article.

On each row, chips show the state: **Not linked to Trust**, "→ n Trust", **No Love article**, or the product page name; **No product page** when a Love article has no destination. If the site has ACF, an article also gets **Funnel stage**, **Main keyword** and **Leads to (CTA)** fields.

## Move blog posts into the funnel

**Import from blog** asks you to confirm, then moves all WordPress posts into funnel articles, keeping the ID, URL, content, featured image and comments. Old categories become funnels; posts that only have "Uncategorized" go to **Main funnel**. Articles with no stage are dragged into Know, Trust or Love afterwards.

## What readers see on the site

- The **Blog** page (`/blog/`) is split by funnel: Love articles become large cards, Trust articles medium cards with an image, Know articles a compact list. A funnel with no published article is hidden. If the site already has a regular page named "blog", Blueky keeps that page.
- The end of an article has a **Related articles** block when you chose related articles.
- An article with a **YouTube video** shows the video at the top instead of the large cover image.
- Articles use short URLs of the form `/article-name/`.

## Next steps

Check an article against the [Customer-first SEO article standard](noi-dung-bai-seo) before publishing, follow it from idea to publication in the [Content plan](noi-dung-xuat-ban), or open the [Table view](noi-dung-bang) to filter articles by funnel.
