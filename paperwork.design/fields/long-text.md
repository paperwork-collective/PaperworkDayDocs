---
layout: default
render_with_liquid: false
title: Long Text Field
parent: Fields
parent_url: /paperwork.design/fields.html
grand_parent: Paperwork.Design
grand_parent_url: /paperwork.design/
nav_order: 2
has_children: false
has_toc: false
description: "The Long Text Field field type in the Paperwork Designer: what it is, its settings, and how to use it in a template."
---
# Long Text Field
{: .no_toc }

## What it is

A long textual value over multiple lines.

In the field form its type is **Long Text Field**.

## Use it for

- A description, a comment or an address on several lines.

## Settings

![The Add Field form for a Long Text Field field, with the settings for that type](/assets/images/designer/designer-field-long-text.png){: .pw-img .pw-img-natural }

Besides the [settings every field has](/paperwork.design/fields.html), **More Options** has:

| Setting | What it does |
|---|---|
| **Min Length**, **Max Length** | The shortest and longest text allowed. |

The default value is a box of several lines.

## When someone fills it in

A larger box that takes several lines.

## In your template

```text
{{$fields.comment}}
```

For text with formatting, such as bold or a list, use [Rich Text](/paperwork.design/fields/richtext.html).

## Next

- [Fields](/paperwork.design/fields.html), for the settings every field has.
- [All the field types](/paperwork.design/fields.html#the-field-types).
