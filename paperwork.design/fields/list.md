---
layout: default
render_with_liquid: false
title: List Group
parent: Fields
parent_url: /paperwork.design/fields.html
grand_parent: Paperwork.Design
grand_parent_url: /paperwork.design/
nav_order: 13
has_children: false
has_toc: false
description: "The List Group field type in the Paperwork Designer: what it is, its settings, and how to use it in a template."
---
# List Group
{: .no_toc }

## What it is

A repeating group of fields, such as line items.

In the field form its type is **List Group**.

## Use it for

- A set of repeating rows, such as the roofs on a survey, the lines on an invoice or the people on a project.

## Settings

![The Add Field form for a List Group field, with the settings for that type](/assets/images/designer/designer-field-list.png){: .pw-img .pw-img-natural }

Besides the [settings every field has](/paperwork.design/fields.html), **More Options** has:

| Setting | What it does |
|---|---|
| **Min Count**, **Max Count** | The fewest and most rows allowed. |
| **Edit in own view** | Tick to edit it in a view of its own, opened from an **Edit** button, instead of in the form itself. |

Once the list is saved, add the fields that make up one entry from the field list. Choose **+** on the list to add one.

## When someone fills it in

A list of rows. Each row has buttons to edit and delete it, and **Add** adds another. Rows can be dragged to reorder them.

## In your template

```text
{{#each $fields.roofs}}{{this.name}}{{/each}}
```

Use `{{#each}}` to repeat part of the layout for each row, and `{{count($fields.roofs)}}` to count them.

## Next

- [Fields](/paperwork.design/fields.html), for the settings every field has.
- [All the field types](/paperwork.design/fields.html#the-field-types).
