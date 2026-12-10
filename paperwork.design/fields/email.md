---
layout: default
render_with_liquid: false
title: Email Address
parent: Fields
parent_url: /paperwork.design/fields.html
grand_parent: Paperwork.Design
grand_parent_url: /paperwork.design/
nav_order: 8
has_children: false
has_toc: false
description: "The Email Address field type in the Paperwork Designer: what it is, its settings, and how to use it in a template."
---
# Email Address
{: .no_toc }

## What it is

An email address to a mailbox.

In the field form its type is **Email Address**.

## Use it for

- A contact email, a recipient or a reply address.

## Settings

![The Add Field form for a Email Address field, with the settings for that type](/assets/images/designer/designer-field-email.png){: .pw-img .pw-img-natural }

Besides the [settings every field has](/paperwork.design/fields.html), **More Options** has:

| Setting | What it does |
|---|---|
| **Reg-Ex** | A pattern the address must match. |

## When someone fills it in

A box for an email address.

## In your template

```text
{{$fields.contactEmail}}
```

## Next

- [Fields](/paperwork.design/fields.html), for the settings every field has.
- [All the field types](/paperwork.design/fields.html#the-field-types).
