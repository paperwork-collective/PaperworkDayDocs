---
layout: default
render_with_liquid: false
parent: Design and build templates
parent_url: /paperwork.design/build.html
grand_parent: Paperwork.Design
grand_parent_url: /paperwork.design/
has_children: false
has_toc: false
title: The template designer
nav_order: 3
description: "The visual designer in the Paperwork Designer: a word processor style editor for refactoring and updating templates, adding fields, and setting the document properties."
---
# The template designer

The editor has two modes. The first is a word processor style **visual designer**, which can easily be used to refactor, update, and modify templates, specifically those imported from Word. The second is a fully featured **code editor** for the HTML layout(s), CSS style(s) and JSON data.

| Mode | For | What you do |
|---|---|---|
| **Visual designer** | Everyone. No technical skill needed. | Edit the content and its styling on the page, and fill in the template's fields in a form. Sections can repeat. |
| **Code view** | People who know HTML and CSS. | Edit the layout, the stylesheets and the data directly, in code. |

This page is about the visual designer, which is how the editor opens. For the code editor, the help, and adding data sources, stylesheets and layouts, see [The template editor](/paperwork.design/editing.html). To switch between the two, see [Switching between modes](/paperwork.design/editing.html#switching-between-modes).

## The visual designer

In the visual designer the tabs are **Design**, **Field Values** and **Preview**.

![The visual designer: a letter with its header, main content and footer, and the editing toolbar above it](/assets/images/designer/designer-visual-design.png){: .pw-img }

- **Design** shows the page, with its **header**, **main content** and **footer**. Change the content and its style on the page itself, with the toolbar above it: paragraph styles, fonts, colours, lists, links, tables, images and more. A repeating part of the page is marked, for example with `Repeats: …`, so you can see what is produced once for each item of data.
- The buttons above the page, **+ Header**, **+ Cont. Header**, **+ Cont. Footer** and **+ Footer**, add a header or footer that is not there yet. A continuation header or footer shows on every page after the first.
- The **Fields** list in the toolbar puts one of the template's [fields](/paperwork.design/fields.html) in the page where the cursor is, as `{{$fields.name}}`. It also has **Custom expression…** and **Add new field…**.

![The Fields list in the toolbar, with each of the template's fields, Custom expression and Add new field](/assets/images/designer/designer-visual-fields-list.png){: .pw-img }

- **Field Values** is a form with each of the template's fields. You fill in the values here, without touching the layout. They are used in the preview, and they are the default values in any published template. See [Fields](/paperwork.design/fields.html) for the options on field types, visibility, groups and validation.

![The Field Values tab as a form, with a box for each of the template's fields](/assets/images/designer/designer-visual-field-values.png){: .pw-img }

Headers, footers and the main content all work this way.

### When a template cannot be designed

Some templates use code the visual designer cannot show. The designer says so, and the toolbar changes:

![A warning: This template cannot be designed here. Switch to Code view from the layout menu to edit it](/assets/images/designer/designer-cannot-design.png){: .pw-img .pw-img-natural }

Choose **Code view** from the layout menu to edit it (see [Switching between modes](/paperwork.design/editing.html#switching-between-modes)). This applies to the headers, the footers and the main content.

## Fields, and adding them

The values that change each time a document is made are the template's [fields](/paperwork.design/fields.html). You can work with them without leaving the designer:

- **Template fields…**, in the menu on the left, lists every field, and adds, edits or deletes them.
- **Add new field…**, at the bottom of the **Fields** list in the toolbar, adds one while you are designing.
- The **Fields** list puts a field in the page where the cursor is.

See [Fields](/paperwork.design/fields.html) for the field types, and the options for visibility, groups and validation.

![The Template fields box, listing each field with its name, id and type, a red star for a required field, and buttons to add, edit or delete](/assets/images/designer/designer-template-fields.png){: .pw-img .pw-img-natural }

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
