---
layout: default
render_with_liquid: false
title: Value List
parent: Fields
parent_url: /paperwork.design/fields.html
grand_parent: Paperwork.Design
grand_parent_url: /paperwork.design/
nav_order: 15
has_children: false
has_toc: false
description: "The Value List field type in the Paperwork Designer: what it is, its settings, and how to use it in a template."
---
# Value List
{: .no_toc }

## What it is

A repeating list of single values, such as tags or phone numbers.

In the field form its type is **Value List**.

## Use it for

- A list of simple values, such as tags, phone numbers or reference codes.

## Settings

![The Add Field form for a Value List field, with the settings for that type](/assets/images/designer/designer-field-value-list.png){: .pw-img .pw-img-natural }

Besides the [settings every field has](/paperwork.design/fields.html), **More Options** has:

| Setting | What it does |
|---|---|
| **Min Count**, **Max Count** | The fewest and most values allowed. |
| **Value Type** | The kind of value each entry is: a single text field, a long text field, a number, a date, a time, a colour, a url link or an email address. |
| **Edit in own view** | Tick to edit it in a view of its own, opened from an **Edit** button, instead of in the form itself. |

## When someone fills it in

A list of single values, each with its own box.

## In your template

```text
{{#each $fields.tags}}{{this}}{{/each}}
```

Use a Value List when each entry is one value. Use a [List Group](/paperwork.design/fields/list.html) when each entry has several.

## Next

- [Fields](/paperwork.design/fields.html), for the settings every field has.
- [All the field types](/paperwork.design/fields.html#the-field-types).
