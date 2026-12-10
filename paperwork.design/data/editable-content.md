---
layout: default
render_with_liquid: false
title: Editable Content
parent: Data sources
parent_url: /paperwork.design/data.html
grand_parent: Paperwork.Design
grand_parent_url: /paperwork.design/
nav_order: 1
has_children: false
has_toc: false
description: "The Editable Content data source in the Paperwork Designer: JSON kept in the template, or provided when the document is made."
---
# Editable Content
{: .no_toc }

## What it is

The editable content type is simple JSON within the template, or provided at run time.

## Use it for

- A small set of values that belong to the template, such as a list of regions, a price list or a set of labels.
- Sample data to design against, which a script or a link replaces when the document is made.

## Add it

1. Choose **Add data source** in the editor's menu.
2. Enter an id, and choose **Editable Content** as the source type. See [Data sources](/paperwork.design/data.html) for the rules for the id.
3. The new source gets a tab in the editor. Type or paste your JSON there.

## Settings

This type has no further settings. The JSON is the data.

## In your template

Read the data by its id. A source called `model` with a `title` is read as:

```text
{{model.title}}
```

Repeat over a list with `{{#each model.items}}...{{/each}}`.

## Next

- [Data sources](/paperwork.design/data.html).
- [Fields](/paperwork.design/fields.html), for values that people fill in.
