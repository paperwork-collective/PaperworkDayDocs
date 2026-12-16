---
layout: default
render_with_liquid: false
title: The template editor
parent: Design and build templates
parent_url: /paperwork.design/build.html
grand_parent: Paperwork.Design
grand_parent_url: /paperwork.design/
nav_order: 4
has_children: false
has_toc: false
description: "The code editor in the Paperwork Designer: switching modes, the context help, and adding layouts, stylesheets and data sources."
---
# The template editor

The editor works in two modes, the visual designer and code view. This page is about the code editor, and switching between the modes. For the visual designer, see [The template designer](/paperwork.design/modes.html).
{: .no_toc }

A template is made of a layout, styles, data, fields and assets. The editor shows the document as it will be generated, so you see the effect of each change.

## Switching between modes

Open the **layout menu** (the icon at the top right) to switch between the visual designer and code view.

![The layout options menu, with the Code view switch and a lock, and the single, two column and three column views](/assets/images/designer/designer-layout-menu.png){: .pw-img .pw-img-natural }

Switch **Code view** on in the layout menu. You are asked to check you are sure, and then you are in. Switch it off to go back to the visual designer.

![The Code view message: Experience the true power. If you know HTML and CSS, come in and code away. Use the lock icon to stay that way.](/assets/images/designer/designer-code-view-prompt.png){: .pw-img .pw-img-natural }

Tick **Don't show me again** and the message stops appearing. The **lock** beside the switch keeps the editor in code view every time you open a template. Use it if you know HTML and CSS, and you want to stay that way. The lock is your preferred editor, so it stays when you switch between the views. Click the lock again and the editor goes back to the visual designer.

## Open the editor

Choose **Edit** on a template's page. If the template is checked in, you are asked first: "Do you want to check out version {n} to be able to edit the content?" While it is checked out nobody else can change it, but any published version can still be used. Choose **Check-out** to carry on. See [Publish and share](/paperwork.design/publishing.html).

## Code view

In code view you edit the layout in HTML, the styles in CSS and the data in JSON. A tab holds each one.

![Code view in two columns: the layout in code on the left and the preview on the right](/assets/images/designer/designer-editor.png){: .pw-img }

### Help while you code

In code view a **question mark** appears at the top, beside the layout menu. Choose it to open the Paperwork help beside the editor, so you can look up a tag, a style or an expression without leaving the template.

![Code view with the Paperwork help open beside it, listing Tags and attributes, Supported Styles, Binding Expressions and SVG Drawing support](/assets/images/designer/designer-context-help.png){: .pw-img }

The help lists the supported tags and their attributes, the supported styles, the binding expressions and functions, and the SVG drawing support. Choose a section to go into it, and use the arrows and the list at the top to move around.

![The help opened at Tags and attributes, with the document tags, meta data tags, standard tags and headings](/assets/images/designer/designer-context-help-tags.png){: .pw-img }

## What is on the screen

The editor has a menu on the left, the content in the middle, and the preview on the right.

| Menu group | Entries |
|---|---|
| **Template** | **Add stylesheet**, **Add data source** and **Add layout**. |
| **Supporting content** | **Template fields**, **Shared assets** and **Document properties**. |
| **Version** | **Check in**, **Publish**, **Export template** and **Make public blueprint**. |

**Close** at the bottom leaves the editor.

![The editor: the menu on the left, the design of a letter in the middle, and the preview of the generated letter on the right](/assets/images/designer/designer-two-column.png){: .pw-img }

## The tabs and the bar

Across the top of the content are its tabs: each layout, the **Field Values**, each style and each data source, with a list for any that do not fit. For example a template can have **Layout - main**, **Style - main** and **Data - model**.

![The tabs across the top of the content, and the bar under them, with search, refresh, the address of a remote data source, and the pencil](/assets/images/designer/designer-tabs-and-bar.png){: .pw-img }

Each tab has a bar under it, with controls that show their purpose when you move the mouse over them.

- **Search** (the magnifier) finds content in the page you are looking at.
- **Refresh** (on a data source that loads remote content) loads the data again, so you can see the latest from a feed or a request without leaving the editor. The bar shows the address the data comes from.
- **The lock** at the right of a remote data source shows the data is read-only here: it comes from the address, not from the template. Move the mouse over it and it becomes a pencil.
- **The pencil** edits the data source. Change a remote feed to static content, or static content to a remote feed, or change it completely: its id, its type and its address. See [Data sources](/paperwork.design/data.html).
- On a layout or a stylesheet the pencil is **Make content editable**, for working on it visually.

## Layouts, stylesheets and data sources

A template can have more than one layout, more than one stylesheet, and more than one data source (data model). In code view, use **Add layout**, **Add stylesheet** and **Add data source** in the **Template** group of the menu to add another. Each needs an id of its own, made of letters and underscores, and a source type. Each one gets a tab, such as **Layout - main**, **Style - design** and **Data - model**.

A data source can be editable content, a feed, a Jira connection, a remote request or a shared asset file, and its address can include field values. See [Data sources](/paperwork.design/data.html) for each source type.

## One, two or three columns

The layout menu also chooses how much you see at once.

| View | What it shows |
|---|---|
| **Single view** | All the content in a single column, one tab at a time. |
| **2 Column view** | The code or the design on one side, and the preview on the other. |
| **Triple Column** | In the visual designer: the design, the field values and the preview side by side. In code view: data and style, with the layout, then the preview. |

In code view, two columns put the layout, the field values or a style on one side, and the preview on the other:

![Code view in two columns: the layout in code on the left, and the generated letter in the preview on the right](/assets/images/designer/designer-code-two-column.png){: .pw-img }

Three columns put the data and the style on the left, the layout in the middle, and the preview on the right. Each column has its own tabs, so you can see the field values or a stylesheet, the layout, and the result together:

![Code view in three columns: the field values as JSON, the layout in HTML, and the generated letter in the preview](/assets/images/designer/designer-code-three-column.png){: .pw-img }

### Dynamic sizing

The columns fit the window you have.

- **The window decides how many columns you get.** If there is not room for the view you choose, the editor shows fewer columns. Code needs more room than the visual designer: in a narrow window code view stays in one column, in a wider one it can show two, and in a wide one three. The visual designer can show three columns in a narrower window.
- **Drag the divider to resize.** Drag the line between two columns to give one more room and the other less. For example, make the preview narrower to make room for the code.

![Code view in three columns after the divider beside the preview was dragged to the left, so the preview is wider and the layout narrower](/assets/images/designer/designer-code-resized.jpg){: .pw-img }

Use one column on a small screen, two to change something and see the result, and three when you are working with the data, the style and the layout together.

## Run the template

Choose **Run** at the bottom right, or press the keyboard shortcut shown on it. The template is generated with its current content, fields and data, and the preview shows the result. The bar at the bottom says how it went, such as "Success, 8 pages, 6 seconds". See [Preview](/paperwork.design/preview.html).

## When the engine is newer

The Designer always runs the latest engine. If a template was designed on an older release, a notice appears at the top of the editor. See [Publish and share](/paperwork.design/publishing.html#when-the-engine-is-newer).

## Next

- [Fields](/paperwork.design/fields.html).
- [Data sources](/paperwork.design/data.html).
- [Assets](/paperwork.design/assets.html).
- [Preview](/paperwork.design/preview.html).
