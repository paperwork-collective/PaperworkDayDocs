---
layout: default
render_with_liquid: false
title: Assets
parent: Design and build templates
parent_url: /paperwork.design/build.html
grand_parent: Paperwork.Design
grand_parent_url: /paperwork.design/
nav_order: 6
has_children: false
has_toc: false
description: "Add images, fonts and other files to a Paperwork template from your shared assets or a collection's assets, and choose them in a field or a layout."
---
# Assets
{: .no_toc }

## What you'll do

Add the images, fonts and other files a template uses, and refer to them from the layout or a field.

## Before you start

- A template open in the [editor](/paperwork.design/editing.html).

## Steps

**1. Open the shared assets.** Choose **Shared assets** in the editor's menu. The dialog may take a few seconds to open.

{: .important }
> **Shared assets are public.** The dialog says it: they are readable by anyone, and only editable by you. Do not upload anything private to them.

**2. Choose a file, or upload one.**

- On **Mine**, choose a file from your library, as a grid or a list. Choose its radio button, and the **Selected Asset Path** shows the path to use. Choose **Insert** to put it in your content.
- On **Upload**, choose files to add. Tick **Overwrite existing files** to replace a file of the same name.

![The Shared Assets box on the Mine tab, with the files as a grid, the storage used and the selected asset path](/assets/images/designer/designer-shared-assets.png){: .pw-img .pw-img-natural }

![The Upload tab of the Shared Assets box, with Choose files, Overwrite existing files and the list of supported types](/assets/images/designer/designer-shared-assets-upload.png){: .pw-img .pw-img-natural }

**3. Check your storage.** The dialog shows how much of your storage you have used, such as "54.3Mb of 200.0Mb".

## The files you can upload

Images (`.jpg`, `.jpeg`, `.png`, `.svg`), fonts (`.ttf`, `.ttc`, `.otf`, `.otc`, `.woff`), documents and data (`.md`, `.txt`, `.html`, `.css`, `.json`, `.csv`, `.pdf`, `.docx`, `.xlsx`, `.pptx`).

## Use an asset

- In the layout, use the asset's path as the source of an image or a font.
- In a field, use the **Image Asset File** type, so the person filling in the document picks an image from the library or uploads one. See [Fields](/paperwork.design/fields.html).
- As data, use the **Shared Asset File** source type. See [Data sources](/paperwork.design/data.html).

## Collection assets

A collection has its own **Assets** tab, for files shared privately across every template in the collection. See [Collections](/paperwork.design/collections.html).

## Check it worked

- The image or font shows when you **Run** the template.

## Next

- [Preview](/paperwork.design/preview.html).
