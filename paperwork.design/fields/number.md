---
layout: default
render_with_liquid: false
title: Number
parent: Fields
parent_url: /paperwork.design/fields.html
grand_parent: Paperwork.Design
grand_parent_url: /paperwork.design/
nav_order: 3
has_children: false
has_toc: false
description: "The Number field type in the Paperwork Designer: what it is, its settings, and how to use it in a template."
---
# Number
{: .no_toc }

## What it is

A number, positive or negative, optionally within a range.

In the field form its type is **Number**.

## Use it for

- A quantity, a price, a score or a percentage.

## Settings

![The Add Field form for a Number field, with the settings for that type](/assets/images/designer/designer-field-number.png){: .pw-img .pw-img-natural }

Besides the [settings every field has](/paperwork.design/fields.html), **More Options** has:

| Setting | What it does |
|---|---|
| **Min Value**, **Max Value** | The lowest and highest number allowed. |

## When someone fills it in

A box that takes a number.

## In your template

```text
{{$fields.quantity * 2}}
```

A number can be used in a calculation, such as `{{$fields.quantity * 2}}`. Use `format()` to show it with a currency or a number of decimal places, for example `{{format($fields.price, 'N2')}}`.

## Next

- [Fields](/paperwork.design/fields.html), for the settings every field has.
- [All the field types](/paperwork.design/fields.html#the-field-types).
