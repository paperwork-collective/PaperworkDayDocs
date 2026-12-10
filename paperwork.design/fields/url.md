---
layout: default
render_with_liquid: false
title: Url link
parent: Fields
parent_url: /paperwork.design/fields.html
grand_parent: Paperwork.Design
grand_parent_url: /paperwork.design/
nav_order: 7
has_children: false
has_toc: false
description: "The Url link field type in the Paperwork Designer: what it is, its settings, and how to use it in a template."
---
# Url link
{: .no_toc }

## What it is

A fully qualified address to an external resource.

In the field form its type is **Url link**.

## Use it for

- A link to a website, a document or an image.

## Settings

![The Add Field form for a Url link field, with the settings for that type](/assets/images/designer/designer-field-url.png){: .pw-img .pw-img-natural }

Besides the [settings every field has](/paperwork.design/fields.html), **More Options** has:

| Setting | What it does |
|---|---|
| **Reg-Ex** | A pattern the address must match. |

## When someone fills it in

A box for a web address.

## In your template

```text
<a href="{{$fields.website}}">{{$fields.website}}</a>
```

Enter the whole address, starting with `https://`.

## Next

- [Fields](/paperwork.design/fields.html), for the settings every field has.
- [All the field types](/paperwork.design/fields.html#the-field-types).
