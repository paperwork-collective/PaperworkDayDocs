---
layout: default
render_with_liquid: false
title: Fields
parent: Paperwork.Design
parent_url: /paperwork.design/
nav_order: 6
has_children: true
has_toc: false
description: "Define the values that change each time a Paperwork document is made: the 18 field types, the settings for each field, and how people fill them in."
---
# Fields
{: .no_toc }

## What you'll do

Define the values that change each time a document is made, such as a date, a customer, a logo or a list of line items, so people can fill them in or send them from a link.

## Before you start

- A template open in the [editor](/paperwork.design/editing.html).

## Steps

**1. Open the fields.** Choose **Template fields** in the editor's menu. The dialog lists the template's fields. Each row shows the display name, the id in brackets and the type, with a red star for a required field and a person for a field people can fill in. Drag a row to reorder it.

![The Template fields box, listing each field with its name, id and type, a red star for a required field, and buttons to add, edit or delete](/assets/images/designer/designer-template-fields.png){: .pw-img }

**2. Add a field.** Choose **Add Field** and fill in the form.

![The Add Field form, with the display name, type, editing options and default value](/assets/images/designer/designer-add-field.png){: .pw-img .pw-img-natural }

| Setting | Description |
|---|---|
| **Display name** | Required. The name people see when they fill in or generate the document. |
| **Field identifier (ID)** | The id used in the template. It is read as `{{$fields.id}}`. |
| **Description** | An optional short sentence to help people enter a right value. |
| **Type** | Required. The kind of value. See the table below. Changing the type removes any existing data for the field. |
| **A value is required** | The document cannot be made until the field has a value. A required field must have a default value. |
| **Is Designer editable only** | Marks the field as one a Writer filling in the form cannot change. On its own it does not stop a value being set from a link: that is the next setting. |
| **Allow setting via the link URL** | Ticked by default. A link can set the value, as `?fieldId=value`, separately from who can edit it. Leave it off for any value a link must not change. See [Link to a document](/paperwork.view/links.html). |
| **Default value** | The value used until someone changes it. Leave it blank if it needs to be added when the document is made. |

**3. Use the field in the template.** Click a field in the list to insert it at the cursor in your layout, or write it yourself as `{{$fields.id}}`. A field in a group is read through its group, as `{{$fields.group.child}}`.

**4. Try values.** Use the **Field Values** button on the preview to try different values, and choose **Run** to see the result. See [Preview](/paperwork.design/preview.html).

## The field types

Each type has its own page, with its settings and how it looks when someone fills it in.

| Type | What it is |
|---|---|
| [**Single Text Field**](/paperwork.design/fields/single-text.html) | A short textual value within a range. |
| [**Long Text Field**](/paperwork.design/fields/long-text.html) | A long textual value over multiple lines. |
| [**Number**](/paperwork.design/fields/number.html) | A number, positive or negative, optionally within a range. |
| [**Date**](/paperwork.design/fields/date.html) | A single date, with no time. |
| [**Time**](/paperwork.design/fields/time.html) | A single time, with no date. |
| [**Color**](/paperwork.design/fields/color.html) | A single colour in RGB or hex format, such as `rgb(255,255,255)` or `#ffffff`. |
| [**Url link**](/paperwork.design/fields/url.html) | A fully qualified address to an external resource. |
| [**Email Address**](/paperwork.design/fields/email.html) | An email address to a mailbox. |
| [**Dropdown List**](/paperwork.design/fields/dropdown.html) | A list of key and value pairs to pick a single value from. |
| [**Multiple Choice List**](/paperwork.design/fields/multiple-choice.html) | A list of key and value pairs to pick any number of values from. |
| [**Section**](/paperwork.design/fields/section.html) | A titled section heading within the document. |
| [**Single Group**](/paperwork.design/fields/single.html) | A single optional or required set of fields. |
| [**List Group**](/paperwork.design/fields/list.html) | A repeating group of fields, such as line items. |
| [**Table**](/paperwork.design/fields/table.html) | A repeating table of rows and columns, shown as a real grid, such as line items. |
| [**Value List**](/paperwork.design/fields/value-list.html) | A repeating list of single values, such as tags or phone numbers. |
| [**Rich Text**](/paperwork.design/fields/richtext.html) | Formatted text, edited with a basic rich text editor. |
| [**Image Asset File**](/paperwork.design/fields/image-asset.html) | An image picked from, or uploaded to, the shared asset library. See [Assets](/paperwork.design/assets.html). |
| [**Map**](/paperwork.design/fields/map.html) | A map image with one or more markers, drawn from an address or location. |

Groups and lists hold other fields. Use the **+** on a group in the list to add a field inside it.

## Change the default values later

On a template's page, **Modify Values** changes the default values of the template's fields without opening the editor. The values are saved on the template. A published version only uses them when it is published again. See [Template details](/paperwork.design/template-details.html).

## Check it worked

- The field appears in the **Field Values** panel of the preview, ready to fill in.
- After you **Run**, the document shows the value.
- Open the template in the [Viewer](/paperwork.view/): the field is in the **Fill in** form unless you made it Designer only.

## Next

- [Data and fields](/data-and-fields/), for how a template gets its values and its lists.
- [Assets](/paperwork.design/assets.html), for images.
