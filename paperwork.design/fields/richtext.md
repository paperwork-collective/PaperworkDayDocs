---
layout: default
render_with_liquid: false
title: Rich Text
parent: Fields
parent_url: /paperwork.design/fields.html
grand_parent: Paperwork.Design
grand_parent_url: /paperwork.design/
nav_order: 16
has_children: false
has_toc: false
description: "The Rich Text field type in the Paperwork Designer: what it is, its settings, and how to use it in a template."
---
# Rich Text
{: .no_toc }

## What it is

Formatted text, edited with a basic rich text editor.

In the field form its type is **Rich Text**.

## Use it for

- Notes and descriptions that need bold text, lists or tables.

## Settings

![The Add Field form for a Rich Text field, with the settings for that type](/assets/images/designer/designer-field-richtext.png){: .pw-img .pw-img-natural }

Besides the [settings every field has](/paperwork.design/fields.html), **More Options** has:

| Setting | What it does |
|---|---|
| **Edit in own view** | Ticked by default. The text is edited in a view of its own, opened from an **Edit** button. Untick it to edit the text in the form itself. |

A rich text field has no default value box.

## When someone fills it in

A rich text editor with buttons for bold, italic, underline, lists, tables, colours and highlights.

## In your template

```text
<article data-content="{{$fields.notes}}" data-content-type="text/html"></article>
```

Place the field in an `article` with `data-content` and `data-content-type="text/html"`, so the formatting carries into the document.

## Next

- [Fields](/paperwork.design/fields.html), for the settings every field has.
- [All the field types](/paperwork.design/fields.html#the-field-types).
