---
layout: default
render_with_liquid: false
parent: Paperwork.Design
parent_url: /paperwork.design/
has_children: false
has_toc: false
title: Design or code
nav_order: 5.5
description: "The two ways to work in the Paperwork Designer editor: the visual designer, which needs no technical skill, and code view. And the one, two and three column layouts."
---
# Design or code

The editor has **two modes**. Most people never need the second.

| Mode | For | What you do |
|---|---|---|
| **Visual designer** | Everyone. No technical skill needed. | Edit the content and its styling on the page, and fill in the template's fields in a form. Sections can repeat. |
| **Code view** | People who know HTML and CSS. | Edit the layout, the stylesheets and the data directly, in code. |

The editor opens in the visual designer. Open the **layout menu** (the icon at the top right) to change.

![The layout options menu, with the Code view switch and a lock, and the single, two column and three column views](/assets/images/designer/designer-layout-menu.png){: .pw-img .pw-img-natural }

## The visual designer

In the visual designer the tabs are **Design**, **Field Values** and **Preview**.

![The visual designer: a letter with its header, main content and footer, and the editing toolbar above it](/assets/images/designer/designer-visual-design.png){: .pw-img }

- **Design** shows the page, with its **header**, **main content** and **footer**. Change the content and its style on the page itself, with the toolbar above it: paragraph styles, fonts, colours, lists, links, tables, images and more. A repeating part of the page is marked, for example with `Repeats: …`, so you can see what is produced once for each item of data.
- The buttons above the page, **+ Header**, **+ Cont. Header**, **+ Cont. Footer** and **+ Footer**, add a header or footer that is not there yet. A continuation header or footer shows on every page after the first.
- The **Fields** list in the toolbar puts one of the template's [fields](/paperwork.design/fields.html) in the page where the cursor is, as `{{$fields.name}}`. It also has **Custom expression…** and **Add new field…**.

![The Fields list in the toolbar, with each of the template's fields, Custom expression and Add new field](/assets/images/designer/designer-visual-fields-list.png){: .pw-img }

- **Field Values** is a form with one row for each of the template's fields. You fill in the values here, without touching the layout.

![The Field Values tab as a form, with a box for each of the template's fields](/assets/images/designer/designer-visual-field-values.png){: .pw-img }

Headers, footers and the main content all work this way.

### When a template cannot be designed

Some templates use code the visual designer cannot show. The designer says so, and the toolbar changes:

![A warning: This template cannot be designed here. Switch to Code view from the layout menu to edit it](/assets/images/designer/designer-cannot-design.png){: .pw-img .pw-img-natural }

Choose **Code view** from the layout menu to edit it. This applies to the headers, the footers and the main content.

## Code view

Switch **Code view** on in the layout menu. You are asked to check you are sure, and then you are in.

![The Code view message: Experience the true power. If you know HTML and CSS, come in and code away. Use the lock icon to stay that way.](/assets/images/designer/designer-code-view-prompt.png){: .pw-img .pw-img-natural }

Tick **Don't show me again** and the message stops appearing. The **lock** beside the switch keeps the editor in code view every time you open a template. Use it if you know HTML and CSS, and you want to stay that way.

![Code view in two columns: the layout in code on the left and the preview on the right](/assets/images/designer/designer-editor.png){: .pw-img }

### Help while you code

In code view a **question mark** appears at the top, beside the layout menu. Choose it to open the Paperwork help beside the editor, so you can look up a tag, a style or an expression without leaving the template.

![Code view with the Paperwork help open beside it, listing Tags and attributes, Supported Styles, Binding Expressions and SVG Drawing support](/assets/images/designer/designer-context-help.png){: .pw-img }

The help lists the supported tags and their attributes, the supported styles, the binding expressions and functions, and the SVG drawing support. Choose a section to go into it, and use the arrows and the list at the top to move around.

![The help opened at Tags and attributes, with the document tags, meta data tags, standard tags and headings](/assets/images/designer/designer-context-help-tags.png){: .pw-img }

In code view the menu on the left also has **Add stylesheet**, **Add data source** and **Add layout**, and there is a tab for each layout, stylesheet and data source. See [The editor](/paperwork.design/editing.html).

## One, two or three columns

The layout menu also chooses how much you see at once.

| View | What it shows |
|---|---|
| **Single view** | All the content in a single column, one tab at a time. |
| **2 Column view** | The code or the design on one side, and the preview on the other. |
| **Triple Column** | In the visual designer: the design, the field values and the preview side by side. In code view: data and style, with the layout, then the preview. |

![The two column view: the design of the letter on the left and the generated letter on the right](/assets/images/designer/designer-two-column.png){: .pw-img }

![The triple column view: the design, the field values form and the preview, side by side](/assets/images/designer/designer-three-column.png){: .pw-img }

Use one column on a small screen, two to change something and see the result, and three when you are working with the data, the style and the layout together.
