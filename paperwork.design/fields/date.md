---
layout: default
render_with_liquid: false
title: Date
parent: Fields
parent_url: /paperwork.design/fields.html
grand_parent: Paperwork.Design
grand_parent_url: /paperwork.design/
nav_order: 4
has_children: false
has_toc: false
description: "The Date field type in the Paperwork Designer: what it is, its settings, and how to use it in a template."
---
# Date
{: .no_toc }

## What it is

A single date, with no time.

In the field form its type is **Date**.

## Use it for

- A date submitted, a survey date, a due date or a start date.

## Settings

![The Add Field form for a Date field, with the settings for that type](/assets/images/designer/designer-field-date.png){: .pw-img .pw-img-natural }

Besides the [settings every field has](/paperwork.design/fields.html):

| Setting | What it does |
|---|---|
| **Default value** | A fixed date, or one worked out when the document is made, from the calendar button beside the box: today (the local date at the time of generation), yesterday, tomorrow, the first or last day of the current month, or the first or last day of the current year. |
| **Min Value**, **Max Value** | The earliest and latest date allowed, chosen from a list that starts at **None**. Under **More Options**. |

## When someone fills it in

A date box with a calendar to pick from.

## In your template

```text
{{format(date($fields.surveyDate), 'd MMMM yyyy')}}
```

A date can arrive as text, so wrap it in `date()` before you use `format()` to show it the way you want.

## Next

- [Fields](/paperwork.design/fields.html), for the settings every field has.
- [All the field types](/paperwork.design/fields.html#the-field-types).
