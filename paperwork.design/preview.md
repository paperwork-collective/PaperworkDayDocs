---
layout: default
render_with_liquid: false
title: Preview
parent: Design and build templates
parent_url: /paperwork.design/build.html
grand_parent: Paperwork.Design
grand_parent_url: /paperwork.design/
nav_order: 7
has_children: false
has_toc: false
description: "Run a Paperwork template in the Designer, read the preview, try different field values, and use the execution log to see where the time goes."
---
# Preview
{: .no_toc }

## What you'll do

Generate the document as you work, check it page by page, try different values, and find out why a run failed or was slow.

## Steps

**1. Run the template.** Choose **Run** at the bottom right of the editor. The preview on the right shows the document, and the bar at the bottom says how it went, such as "Success, 8 pages, 6 seconds".

**2. Read the preview.** The bar above the document has:

| Control | What it does |
|---|---|
| **Zoom out**, the zoom level, **Zoom in** | Change the size of the pages. |
| The document title | The title of the generated document. |
| **Scroll view** | Read the pages one after another, instead of a page at a time. |
| Previous and next | Move between pages, shown as "1 of 8". |
| **Download** | Save the PDF. |
| **Field Values** | Open the field values, below. |

![The editor after a run: the design on the left and the generated letter in the preview on the right](/assets/images/designer/designer-two-column.png){: .pw-img }

**3. Try different values.** Choose **Field Values** to open a panel over the preview with every field of the template. Change a value, such as a date, a choice, a list or the address on a map, and run the template again. **Reset to defaults** puts the template's own values back. The panel can be made larger, or closed.

![The Field Values panel over the preview, listing each field with an Edit button or a box, and the Roofs Surveyed list](/assets/images/designer/designer-preview-field-values.png){: .pw-img }

**4. See where the time goes.** Choose the bug icon at the left of the bar at the bottom to open the **Execution Log**. It shows a timeline of each step, with how long it took:

| Step | What it covers |
|---|---|
| **Loading template** | Reading the template. |
| **Building DOM** | Building the document from the layout. |
| **Loading resources** | Fetching images, fonts and other files. |
| **Binding data** | Filling the template with your data and fields. |
| **Layout pages** | Laying out the pages. |
| **Generating file** | Writing the PDF. |

The log also has a **Log level** setting and a **Show overlay grid** tick box.

![The Execution Log under the editor, with a timeline of loading the template, building, binding data, laying out pages and generating the file](/assets/images/designer/designer-execution-log.png){: .pw-img }

## When a run fails

The preview says "Ooops, that didn't work. Check the logs below, to see what went wrong," and the bar at the bottom shows the message in red. If you then choose **Check in**, the dialog warns that your latest edits have not been saved because the last run failed, and lets you check in your latest edits, or keep the last version that ran. See [Troubleshooting](/paperwork.design/troubleshooting.html).

## Check it worked

- The preview shows your pages, and the bar says "Success".

## Next

- [Publish and share](/paperwork.design/publishing.html).
