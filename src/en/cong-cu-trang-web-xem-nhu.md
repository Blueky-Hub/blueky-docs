---
title: View your site as a logged-out visitor
nav_title: View as visitor
description: Use View as to see a page exactly as a stranger who is not logged in, right in your current tab with no private window, then click Back to return.
---

**View as** lets an administrator see a page on the site exactly as a logged-out visitor does, right in the current tab. You need no private window, and you can still share your phone screen (a private window cannot be shared).

## How to use it

::: steps
@step Open the page to check
Log in as an administrator and open a page on your site. The Blueky bar appears at the bottom.

@step Click Visitor
In the **View as** group, click **Visitor** (on a narrow screen, open the **Admin** menu and choose **Visitor**). The page reloads as if you were logged out.

@step Check the page
The page has no admin bar. In the middle of the bottom edge a chip shows **Viewing as a visitor** with a **Back** button.

@step Go back
Click **Back**. You return to the same page as an administrator.
:::

## While you are viewing as a visitor

- The page is built as for a logged-out visitor and **does not go through the page cache**, so you always see the latest version and do not pollute the cache.
- **Live chat stats (Blueky Support) do not count** these views.
- The admin screens (`wp-admin`), `admin-post.php` and AJAX or REST calls that come from an admin screen still run as the administrator, so you are never locked out.
- The mode ends after 8 hours, or when you log out.

## Good to know

::: tip Administrators only
The button shows only for people with the `manage_options` capability. Anyone else who opens the link sees "Only administrators can use View as."
:::

If the site has the Blueky Community addon, the **View as** group also has a **Member** button, and Community handles **Visitor** too; the version in the main plugin steps aside. Both share one cookie, so switching between them is safe.

## Next steps

The View as button lives on [The Blueky bar on your site](cong-cu-trang-web-thanh-blueky). To test a page that is still a draft, send a [preview link](cong-cu-trang-web-xuat-ban).
