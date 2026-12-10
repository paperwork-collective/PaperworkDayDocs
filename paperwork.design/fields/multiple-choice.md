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

![The Add Field form for a Multiple Choice List field, with the settings for that type](/assets/images/designer/designer-field-multiple-choice.png){: .pw-img .pw-img-natural }

A multiple choice list has no default value box. Its choices are rows under **More Options**:

| Control | What it does |
|---|---|
| **Item Value** | What the template receives when the choice is ticked. |
| **Item Name** | What people see. Required. |
| The tick box at the start of a row | Makes that choice ticked by default. The box in the heading row clears all the choices. |
| **+** | Adds a row. |
| The red **x** | Removes a row. |
| The handle at the left of a row | Drag it to reorder the choices. |

## When someone fills it in

A list where any number of choices can be picked.

## In your template

```text
{{$fields.services}}
```

## Next

- [Fields](/paperwork.design/fields.html), for the settings every field has.
- [All the field types](/paperwork.design/fields.html#the-field-types).
