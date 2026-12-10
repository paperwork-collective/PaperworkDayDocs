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

![The Add Field form for a Dropdown List field, with the settings for that type](/assets/images/designer/designer-field-dropdown.png){: .pw-img .pw-img-natural }

A dropdown list has no default value box. Its choices are rows under **More Options**:

| Control | What it does |
|---|---|
| **Item Value** | What the template receives when the choice is picked. |
| **Item Name** | What people see. Required. |
| The circle at the start of a row | Makes that choice the default. The circle in the heading row clears the choice. |
| **+** | Adds a row. |
| The red **x** | Removes a row. |
| The handle at the left of a row | Drag it to reorder the choices. |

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
