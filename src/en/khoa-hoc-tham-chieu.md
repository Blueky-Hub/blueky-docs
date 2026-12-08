---
title: "Courses reference: shortcode, Google data, security"
nav_title: Reference
description: Look up the Path shortcode, Course data for Google, behaviour with passwords, learner data export and erase, default URLs and the hooks available to developers.
---

This page gathers the technical details of Blueky Course for lookup. Day-to-day steps are in [Create a course](khoa-hoc-tao-khoa) and [Progress and levels](khoa-hoc-tien-do-cap-do).

## Shortcode and URLs

| Item | Value | Notes |
|:---|:---|:---|
| Path shortcode | `[blueky_course_path id=""]` | Puts the **Path** block where you want on the course page. With the shortcode present the addon does not add the block at the bottom |
| Course URL | `/khoa-hoc/` | Change it with the `blueky_course_slugs` filter |
| Lesson URL | `/bai-hoc/` | Change it with the `blueky_course_slugs` filter |

## Course data for Google

A published course page carries schema.org structured data of type `Course` with the name, description (taken from the excerpt or content, up to 200 characters), URL, language and a provider that is your site name. Lessons and other pages do not print it. If an SEO plugin already prints similar data, a developer turns it off or edits it with the `bk_course_schema` filter (return false to turn it off).

## Password-protected courses

A course or lesson that has a password the visitor has not entered does not show the course interface. The path and outline (the titles and links of every lesson) are not printed into the page.

## Learner personal data

Progress tied to an account holds lessons done, stages passed and the finish time. It appears in the WordPress **Export Personal Data** and **Erase Personal Data** tools under Blueky Course. Uninstalling the addon also removes its data.

## Hooks for developers

| Hook | Type | When it runs |
|:---|:---|:---|
| `blueky_course_level_up` | action | A logged-in learner levels up; receives user, course, new level, old level |
| `blueky_course_finished` | action | A logged-in learner reaches the finish line |
| `blueky_course_newsletter_url` | filter | Edit the newsletter link |
| `blueky_course_offer_url` | filter | Edit the paid product link |
| `blueky_course_slugs` | filter | Change the course and lesson URLs |
| `bk_course_schema` | filter | Edit or turn off the Google data |

In the browser, the document receives the events `bkco:levelup` and `bkco:finished`.
