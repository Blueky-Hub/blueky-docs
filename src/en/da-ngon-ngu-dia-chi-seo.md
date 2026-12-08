---
title: Language addresses, hreflang and multilingual SEO
nav_title: URLs and SEO
description: See how the addon sets /en/ addresses per language and adds hreflang, the lang attribute, canonical, sitemap and redirects so Google reads translations right.
---

Blueky Languages handles the technical SEO of a multilingual site without extra setup. This page lists what the addon does so you can check it.

## Addresses

The main language keeps its addresses; other languages live under `/code/`, for example `/en/about/`. A translation's slug only has to be unique inside one language, so a translation can keep the slug of the original (`/about/` and `/en/about/`). The home page of a secondary language is `/code/`.

## Tags for search engines

| Tag | When it is there | Content |
|---|---|---|
| **hreflang** | A page with two or more published versions | One tag per language, plus `x-default` pointing to the main-language version |
| The page **lang** attribute | Pages the addon manages | The language code with its region (for example `en-US`) in place of the original |
| **canonical** and Open Graph address | Secondary-language pages | Keeps the `/code/` prefix, also with SEOPress, Yoast and Rank Math |
| Logo link | Secondary-language pages | The logo goes to the home page of the language being viewed, not the original home page |

Search pages, 404 pages, paged pages, translations set to noindex and password-protected translations get no hreflang. Right-to-left languages (such as Arabic and Hebrew) get the correct text direction.

The home page, the blog page, archives of translated content types (such as `/video/` ↔ `/vi/video/`), posts and categories all get hreflang when a matching translation exists.

## Sitemap and cache

- The `wp-sitemap.xml` sitemap lists every language of pages and categories; when the home page is "latest posts", the `/code/` home page of each secondary language is added on its own. The category and tag sitemaps of SEOPress, Yoast and Rank Math also list every language.
- Publishing, unpublishing, trashing or changing the slug of one version refreshes the page cache of the other versions in the group (LiteSpeed Cache, WP Rocket, W3 Total Cache, WP Super Cache).

## Redirects

- A main-language address with a prefix (for example `/vi/…` when `vi` is the main language) redirects 301 to the address without a prefix.
- `/vi/wp-login.php`, `/vi/wp-admin/`, `wp-signup.php`, `wp-activate.php` and `xmlrpc.php` redirect 301 to the path without a prefix.
- Old WPML or Polylang addresses (`?lang=`, domains, old prefixes) are redirected once you have [moved the data](da-ngon-ngu-chuyen-tu-wpml).

::: caution Changing the main language
Changing the main language swaps the addresses of two languages and Google needs time to learn them again. Change it only when you really need to; see [make a language the main one](da-ngon-ngu-ngon-ngu).
:::

## How to check

::: steps
@step Open a translated page
Open the page in the main language and in a secondary language on the site.

@step View the page source
Look for `hreflang` in the `<head>`: one tag per language and one `x-default` tag.

@step View the sitemap
Open `/wp-sitemap.xml` and look for `/code/…` addresses.
:::

## Next steps

Site name and SEO title templates per language: [site name and SEO titles](da-ngon-ngu-ten-site-seo). Letting visitors change language: [language switcher](da-ngon-ngu-nut-chuyen).
