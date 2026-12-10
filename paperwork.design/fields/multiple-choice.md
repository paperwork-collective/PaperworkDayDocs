---
layout: default
render_with_liquid: false
title: Multiple Choice List
parent: Fields
parent_url: /paperwork.design/fields.html
grand_parent: Paperwork.Design
grand_parent_url: /paperwork.design/
nav_order: 10
has_children: false
has_toc: false
description: "The Multiple Choice List field type in the Paperwork Designer: what it is, its settings, and how to use it in a template."
---
# Multiple Choice List
{: .no_toc }

## What it is

A list of key and value pairs to pick any number of values from.

In the field form its type is **Multiple Choice List**.

## Use it for

- Several answers from a fixed list, such as the services a customer has.

## Settings

Besides the [settings every field has](/paperwork.design/fields.html):

| Setting | What it does |
|---|---|
| Item Value, Item Name | One row for each choice. The **Item Name** is required and is what people see. The **Item Value** is what the template receives. |
| Clear all selections | Removes every choice that has been ticked. |

## When someone fills it in

A list where any number of choices can be picked.

## In your template

```text
{{$fields.services}}
```

## Next

- [Fields](/paperwork.design/fields.html), for the settings every field has.
- [All the field types](/paperwork.design/fields.html#the-field-types).
