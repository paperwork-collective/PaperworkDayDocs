---
layout: default
render_with_liquid: false
title: Single Group
parent: Fields
parent_url: /paperwork.design/fields.html
grand_parent: Paperwork.Design
grand_parent_url: /paperwork.design/
nav_order: 12
has_children: false
has_toc: false
description: "The Single Group field type in the Paperwork Designer: what it is, its settings, and how to use it in a template."
---
# Single Group
{: .no_toc }

## What it is

A single optional or required set of fields.

In the field form its type is **Single Group**.

## Use it for

- Fields that belong together, such as a customer: a name, an address and a contact.

## Settings

![The Add Field form for a Single Group field, with the settings for that type](/assets/images/designer/designer-field-single.png){: .pw-img .pw-img-natural }

Besides the [settings every field has](/paperwork.design/fields.html), **More Options** has:

| Setting | What it does |
|---|---|
| **Edit in own view** | Tick to edit it in a view of its own, opened from an **Edit** button, instead of in the form itself. |

Once the group is saved, add the fields that make up the entry from the field list. Choose **+** on the group to add one.

## When someone fills it in

A single row, with an **Edit** button that opens the group.

## In your template

```text
{{$fields.customer.name}}
```

Read a field inside a group through the group, as `{{$fields.group.child}}`.

## Next

- [Fields](/paperwork.design/fields.html), for the settings every field has.
- [All the field types](/paperwork.design/fields.html#the-field-types).
