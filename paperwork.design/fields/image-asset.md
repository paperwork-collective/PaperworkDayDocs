---
layout: default
render_with_liquid: false
title: Image Asset File
parent: Fields
parent_url: /paperwork.design/fields.html
grand_parent: Paperwork.Design
grand_parent_url: /paperwork.design/
nav_order: 17
has_children: false
has_toc: false
description: "The Image Asset File field type in the Paperwork Designer: what it is, its settings, and how to use it in a template."
---
# Image Asset File
{: .no_toc }

## What it is

An image picked from, or uploaded to, the shared asset library.

In the field form its type is **Image Asset File**.

## Use it for

- A logo, a photo or a signature that changes for each document.

## Settings

![The Add Field form for a Image Asset File field, with the settings for that type](/assets/images/designer/designer-field-image-asset.png){: .pw-img .pw-img-natural }

Besides the [settings every field has](/paperwork.design/fields.html), **More Options** has:

| Setting | What it does |
|---|---|
| **Allow upload of new files** | Unticked by default. Tick it so people can upload a new image as well as pick one from the library. |

## When someone fills it in

A picker that shows the images in the library, and an upload.

## In your template

```text
<img src="{{$fields.logo}}" />
```

The images are the [shared assets](/paperwork.design/assets.html), which are public.

## Next

- [Fields](/paperwork.design/fields.html), for the settings every field has.
- [All the field types](/paperwork.design/fields.html#the-field-types).
