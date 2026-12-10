---
layout: default
render_with_liquid: false
title: Single Text Field
parent: Fields
parent_url: /paperwork.design/fields.html
grand_parent: Paperwork.Design
grand_parent_url: /paperwork.design/
nav_order: 1
has_children: false
has_toc: false
description: "The Single Text Field field type in the Paperwork Designer: what it is, its settings, and how to use it in a template."
---
# Single Text Field
{: .no_toc }

## What it is

A short textual value within a range.

In the field form its type is **Single Text Field**.

## Use it for

- A name, a title, a reference number or any short answer.

## Settings

![The Add Field form for a Single Text Field field, with the settings for that type](/assets/images/designer/designer-field-single-text.png){: .pw-img .pw-img-natural }

Besides the [settings every field has](/paperwork.design/fields.html), **More Options** has:

| Setting | What it does |
|---|---|
| **Min Length**, **Max Length** | The shortest and longest text allowed. |
| **Reg-Ex** | A pattern the text must match, such as a code in a fixed format. |

## When someone fills it in

A one-line box.

## In your template

```text
{{$fields.title}}
```

A short text value is read as text, so it can be used anywhere in the layout.

## Next

- [Fields](/paperwork.design/fields.html), for the settings every field has.
- [All the field types](/paperwork.design/fields.html#the-field-types).
