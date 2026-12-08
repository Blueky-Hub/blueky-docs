---
title: Create a course, modules and your first lesson
nav_title: Create a course
description: Create a course, split it into modules (stages), then write the first lesson in the Block Editor, attach it to the right course and set the learning order.
---

You will end up with a course that has at least one stage and one lesson showing on your site. Following the steps below takes about fifteen minutes.

## Before you start

::: note Requirements
The Blueky Course addon is installed with a valid License Key (see [Courses overview](khoa-hoc-tong-quan)). You need permission to edit posts; the shared settings page is for administrators only.
:::

Default addresses: the course page sits under `/khoa-hoc/` and lessons under `/bai-hoc/`.

## Steps

::: steps
@step Create the course
Go to **Blueky › Courses** and add a new course (**New course**). Write the title and the intro like a normal page. In the **Course settings** box you fill in the version, course guides and the offer; those are covered in [Finish line and newsletter](khoa-hoc-ve-dich-ban-tin).

@step Create a module
Open **Modules** and click **New module**. Fill in **Course**, **Stage number**, **Opens at level** and **Level name**. Name it after the result the learner gets, not the topic. Learners see this module as a **Stage**.

@step Write a lesson
Go to **Lessons** and add a new one. Insert the **Lesson boxes** pattern (pattern group **Course**) to get the fixed boxes. Fill in the text under each heading and leave the headings alone, because they are locked. Each box is explained in [Lesson boxes](khoa-hoc-cac-o-bai-hoc).

@step Attach the lesson to a course and stage
In the **Course** box on the right, choose the **Course** (or leave **— From the module —**) and enter **Minutes**. Pick the lesson's module in the module box. Order inside the stage is the **Order** field under Lesson attributes.

@step Publish
Publish the lesson, then publish the course.
:::

## Check it worked

Open the course page on your site. At the bottom there is a **Path** block listing the stages and lessons, with a **Start learning** button. Click a lesson to see its boxes and the **I finished this lesson** button.

## Troubleshooting

- **A lesson is missing from the path**: check that it is published and attached to the right course. If the site has only one published course, lessons belong to it automatically.
- **A stage is missing**: the module needs a **Course**, unless it is the only course on the site.
- **A notice about a snippet**: the addon says a content type is already registered by another plugin or code snippet. Turn the old snippet off; your content stays.

## Next steps

See how learners level up in [Progress and levels](khoa-hoc-tien-do-cap-do), or build a lookup page in [Resources page](khoa-hoc-tai-nguyen).
