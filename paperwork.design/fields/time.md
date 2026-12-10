---
layout: default
render_with_liquid: false
title: Time
parent: Fields
parent_url: /paperwork.design/fields.html
grand_parent: Paperwork.Design
grand_parent_url: /paperwork.design/
nav_order: 5
has_children: false
has_toc: false
description: "The Time field type in the Paperwork Designer: what it is, its settings, and how to use it in a template."
---
# Time
{: .no_toc }

## What it is

A single time, with no date.

In the field form its type is **Time**.

## Use it for

- A start time, an appointment or an arrival time.

## Settings

![The Add Field form for a Time field, with the settings for that type](/assets/images/designer/designer-field-time.png){: .pw-img .pw-img-natural }

Besides the [settings every field has](/paperwork.design/fields.html):

| Setting | What it does |
|---|---|
| **Default value** | A fixed time, or the local time at the time of generation, from the clock button beside the box. |
| **Min Value**, **Max Value** | The earliest and latest time allowed, chosen from a list that starts at **None**. Under **More Options**. |

## When someone fills it in

A time box.

## In your template

```text
{{$fields.startTime}}
```

A time has no date. If you need both, use a [Date](/paperwork.design/fields/date.html) and a Time field together.

## Next

- [Fields](/paperwork.design/fields.html), for the settings every field has.
- [All the field types](/paperwork.design/fields.html#the-field-types).
