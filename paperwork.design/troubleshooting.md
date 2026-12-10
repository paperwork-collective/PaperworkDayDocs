---
layout: default
render_with_liquid: false
title: Troubleshooting
parent: Paperwork.Design
parent_url: /paperwork.design/
nav_order: 12
has_children: false
has_toc: false
description: "Fix common problems in the Paperwork Designer: a run that fails, a dialog that is slow to open, a template that changed after an update, and a field that is not filled in from a link."
---
# Troubleshooting
{: .no_toc }

## The run says "Ooops, that didn't work"

The preview shows the message, and the bar at the bottom shows what went wrong in red. Read that line first. For example, "The remote data could not be loaded within the template" means a data source could not be loaded.

- Open the **Data** tab of the source and check its address and that the data shows.
- Open the **Execution Log** from the bug icon at the left of the bottom bar, to see which step failed.
- Check the source type matches where the data comes from. See [Data sources](/paperwork.design/data.html).

## Check in says "The last run did not work"

Your latest edits have not been saved, because the last run of the template failed. Choose **Save my latest edits** to check in what you have, or **Keep the last version that ran** to check in the last version that generated well. To keep working, close the dialog and fix the problem first.

## A dialog is slow to open

The shared assets, publish and blueprint dialogs, and the lists of collections, can take several seconds to open. Wait for them, and avoid clicking again.

## A template looks different after an update

The Designer always runs the latest engine. A template published earlier keeps using the engine it was published on, until you publish it again. Check that it still looks right, then publish it. See [Publish and share](/paperwork.design/publishing.html#when-the-engine-is-newer).

## A value in the link is ignored

- A field is matched by its **Field identifier**. Check the spelling and the case.
- The field's **Allow setting via the link URL** must be ticked. See [Fields](/paperwork.design/fields.html).
- Join the values with `&`, and put a `?` before the first one. See [Link to a document](/paperwork.view/links.html).

## I cannot find a template

- Check **My templates**, **Shared collections** and **Public templates**.
- If it was deleted, a portal admin can restore it from the [waste basket](/paperwork.design/waste-basket.html) for 30 days.
