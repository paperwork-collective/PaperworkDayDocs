---
layout: default
render_with_liquid: false
title: The template editor
parent: Paperwork.Design
parent_url: /paperwork.design/
nav_order: 5
has_children: false
has_toc: false
description: "The Paperwork Designer editor: the menu, the layout, style, data and field values tabs, running a template, and the document properties."
---
# The template editor

The editor works in two modes, the visual designer and code view. This page covers switching between them, and the parts they share. For the modes themselves, see [The template designer](/paperwork.design/modes.html).
{: .no_toc }

A template is made of a layout, styles, data, fields and assets. The editor shows the document as it will be generated, so you see the effect of each change.

## Switching between modes

Open the **layout menu** (the icon at the top right) to switch between the visual designer and code view.

![The layout options menu, with the Code view switch and a lock, and the single, two column and three column views](/assets/images/designer/designer-layout-menu.png){: .pw-img .pw-img-natural }

Switch **Code view** on in the layout menu. You are asked to check you are sure, and then you are in. Switch it off to go back to the visual designer.

![The Code view message: Experience the true power. If you know HTML and CSS, come in and code away. Use the lock icon to stay that way.](/assets/images/designer/designer-code-view-prompt.png){: .pw-img .pw-img-natural }

Tick **Don't show me again** and the message stops appearing. The **lock** beside the switch keeps the editor in code view every time you open a template. Use it if you know HTML and CSS, and you want to stay that way.

## Open the editor

Choose **Edit** on a template's page. If the template is checked in, you are asked first: "Do you want to check out version {n} to be able to edit the content?" While it is checked out nobody else can change it, but any published version can still be used. Choose **Check-out** to carry on. See [Publish and share](/paperwork.design/publishing.html).

## What is on the screen

The editor has a menu on the left, the content in the middle, and the preview on the right.

| Menu group | Entries |
|---|---|
| **Template** | **Add stylesheet**, **Add data source** and **Add layout**. |
| **Supporting content** | **Template fields**, **Shared assets** and **Document properties**. |
| **Version** | **Check in**, **Publish**, **Export template** and **Make public blueprint**. |

**Close** at the bottom leaves the editor.

![The editor: the menu on the left, the design of a letter in the middle, and the preview of the generated letter on the right](/assets/images/designer/designer-two-column.png){: .pw-img }

Across the top of the content are its tabs: each layout, the **Field Values**, each style and each data source, with a list for any that do not fit. For example a template can have **Layout - main**, **Style - main** and **Data - model**.

## The bar under the tabs

Each tab has a bar under it, with controls that show their purpose when you move the mouse over them.

- **Search** (the magnifier) finds content in the page you are looking at.
- **Refresh** (on a data source that loads remote content) loads the data again, so you can see the latest from a feed or a request without leaving the editor. The bar shows the address the data comes from.
- **The lock** at the right of a remote data source shows the data is read-only here: it comes from the address, not from the template. Move the mouse over it and it becomes a pencil.
- **The pencil** edits the data source. Change a remote feed to static content, or static content to a remote feed, or change it completely: its id, its type and its address. See [Data sources](/paperwork.design/data.html).
- On a layout or a stylesheet the pencil is **Make content editable**, for working on it visually.


## Edit the layout

The content of a layout can be edited two ways, and you can switch between them at any point:

- **Visually**, as a document. Use **Make content editable** to type and format directly in the page.
- **In code**, as HTML and CSS. Use **Edit source** to work with the markup itself, with line numbers and a search to find terms in it.

A template can have more than one layout and more than one style. Use **Add layout** and **Add stylesheet** to add another. Each needs an id of its own, made of letters and underscores, and a source type. See [Data sources](/paperwork.design/data.html) for the source types.

## Run the template

Choose **Run** at the bottom right, or press the keyboard shortcut shown on it. The template is generated with its current content, fields and data, and the preview shows the result. The bar at the bottom says how it went, such as "Success, 8 pages, 6 seconds". See [Preview](/paperwork.design/preview.html).

## Document properties

**Document properties** sets what is stored in the generated PDF, and what people can do with it.

![The Document properties box: the information stored in the file, what people can do with the document, the open password and the form data option](/assets/images/designer/designer-doc-properties.png){: .pw-img .pw-img-natural }

| Setting | Description |
|---|---|
| **Title**, **Author**, **Subject**, **Keywords** | The information shown in a PDF reader's document properties. These come from the main layout's `<title>` and `<meta>` tags, so `{{fields}}` can be used in them. The producer is set by Paperwork. |
| **Allow** | What people can do with a document made from the template: printing, copying text and images, commenting, filling in forms, changing the document and accessibility tools for screen readers. All are ticked. Untick anything to restrict it. |
| **Open password** | Tick **Require a password to open the downloaded document**. The person making the document chooses the password when they download it. |
| **Attach** | Tick **Attach the answers to the document** to include the fields people fill in as an attachment, so a document can be filled in again from the file alone. |

{: .important }
> **Anyone who can open the document can read the attached answers,** so leave **Attach** off for anything sensitive.

## When the engine is newer

The Designer always runs the latest engine. If a template was designed on an older release, a notice appears at the top of the editor. See [Publish and share](/paperwork.design/publishing.html#when-the-engine-is-newer).

## Next

- [Fields](/paperwork.design/fields.html).
- [Data sources](/paperwork.design/data.html).
- [Assets](/paperwork.design/assets.html).
- [Preview](/paperwork.design/preview.html).
