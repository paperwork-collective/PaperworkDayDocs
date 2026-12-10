---
layout: default
render_with_liquid: false
title: Table
parent: Fields
parent_url: /paperwork.design/fields.html
grand_parent: Paperwork.Design
grand_parent_url: /paperwork.design/
nav_order: 14
has_children: false
has_toc: false
description: "The Table field type in the Paperwork Designer: what it is, its settings, and how to use it in a template."
---
# Table
{: .no_toc }

## What it is

A repeating table of rows and columns, shown as a real grid, such as line items.

In the field form its type is **Table**.

## Use it for

- Rows that are best entered and shown as a grid, such as expense lines.

## Settings

![The Add Field form for a Table field, with the settings for that type](/assets/images/designer/designer-field-table.png){: .pw-img .pw-img-natural }

Besides the [settings every field has](/paperwork.design/fields.html), **More Options** has:

| Setting | What it does |
|---|---|
| **Min Rows**, **Max Rows** | The fewest and most rows allowed. |
| **Edit in own view** | Tick to edit it in a view of its own, opened from an **Edit** button, instead of in the form itself. |

Once the table is saved, add the columns that make up one row from the field list. Choose **+** on the table to add one.

## When someone fills it in

A grid of rows and columns.

## In your template

```text
{{#each $fields.lines}}<tr><td>{{this.description}}</td></tr>{{/each}}
```

A table is like a List Group, shown as a grid when it is filled in.

## Next

- [Fields](/paperwork.design/fields.html), for the settings every field has.
- [All the field types](/paperwork.design/fields.html#the-field-types).
