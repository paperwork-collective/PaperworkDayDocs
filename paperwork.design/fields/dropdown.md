---
layout: default
render_with_liquid: false
title: Dropdown List
parent: Fields
parent_url: /paperwork.design/fields.html
grand_parent: Paperwork.Design
grand_parent_url: /paperwork.design/
nav_order: 9
has_children: false
has_toc: false
description: "The Dropdown List field type in the Paperwork Designer: what it is, its settings, and how to use it in a template."
---
# Dropdown List
{: .no_toc }

## What it is

A list of key and value pairs to pick a single value from.

In the field form its type is **Dropdown List**.

## Use it for

- A status, a company, a category or any answer from a fixed list.

## Settings

Besides the [settings every field has](/paperwork.design/fields.html):

| Setting | What it does |
|---|---|
| Item Value, Item Name | One row for each choice. The **Item Name** is required and is what people see. The **Item Value** is what the template receives. |

## When someone fills it in

A drop-down that shows the names, and lets one be chosen.

## In your template

```text
{{$fields.status}}
```

A choice is often used to decide what the document shows. See [Data and fields](/data-and-fields/).

## Next

- [Fields](/paperwork.design/fields.html), for the settings every field has.
- [All the field types](/paperwork.design/fields.html#the-field-types).
