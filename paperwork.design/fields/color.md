---
layout: default
render_with_liquid: false
title: Color
parent: Fields
parent_url: /paperwork.design/fields.html
grand_parent: Paperwork.Design
grand_parent_url: /paperwork.design/
nav_order: 6
has_children: false
has_toc: false
description: "The Color field type in the Paperwork Designer: what it is, its settings, and how to use it in a template."
---
# Color
{: .no_toc }

## What it is

A single colour, in RGB or hex format, such as `rgb(255,255,255)` or `#ffffff`.

In the field form its type is **Color**.

## Use it for

- A brand colour that restyles the document, such as the colour of a heading or a panel.

## Settings

![The Add Field form for a Color field, with the settings for that type](/assets/images/designer/designer-field-color.png){: .pw-img .pw-img-natural }

Besides the [settings every field has](/paperwork.design/fields.html):

| Setting | What it does |
|---|---|
| **Default value** | A colour, chosen with a colour picker. It shows as a bar of the chosen colour. |

This type has no other settings.

## When someone fills it in

A box for a colour value.

## In your template

```text
color: {{$fields.brandColor}};
```

A colour is often used inside a style, so the same template can be branded for each customer. Group the colours in a [Single Group](/paperwork.design/fields/single.html) to keep a brand together.

## Next

- [Fields](/paperwork.design/fields.html), for the settings every field has.
- [All the field types](/paperwork.design/fields.html#the-field-types).
