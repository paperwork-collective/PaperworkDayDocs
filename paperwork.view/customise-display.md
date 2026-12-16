---
layout: default
render_with_liquid: false
title: Customise the display
parent: Customise
parent_url: /paperwork.view/customise.html
grand_parent: Paperwork.Viewer
grand_parent_url: /paperwork.view/
nav_order: 1
has_children: false
has_toc: false
description: "Choose what the Paperwork Viewer shows around a document: the toolbar preset, zoom, side panel, actions and light or dark theme."
---
# Customise the display
{: .no_toc }

## What you'll do

Choose what people see around a document: the toolbar, the zoom, the side panel, the actions and the theme. You set these on a link, on an embed, or in `pw.init`. They work the same way in all three, and a value you give always wins over the preset.

## Before you start

A link or an embed to a template. See [Link to a document](/paperwork.view/links.html) or [Embed with HTML](/paperwork.view/embedding.html).

## Steps

**1. Start from a preset.** `ui` sets the zoom, actions and side panel together: `Default`, `Minimal` or `Sample`.

![The same document three times: ui=Default, ui=Minimal and ui=Sample, each with its toolbar](/assets/images/viewer/v07-ui-presets.png){: .pw-img }

**2. Change the zoom.** `zoom` is `FullPage`, `FullWidth`, `Hidden` or a percentage.

![The same document at zoom=FullPage and zoom=FullWidth](/assets/images/viewer/v08-zoom.png){: .pw-img }

**3. Choose the side panel.** `sidebar` opens it on the page thumbnails, the outline or the document details, or removes it.

![The side panel open on Thumbs, Outline and Properties](/assets/images/viewer/v09-sidebar.png){: .pw-img }

**4. Choose the actions.** `actions` shows only the buttons you list, such as `Download,FillFields`.

![The same document with actions=None and with the default Download and Fill in buttons](/assets/images/viewer/v31-actions.png){: .pw-img }

**5. Fix the theme.** `theme=light` or `theme=dark` fixes the colours and hides the Viewer's own switch.

![The same document with theme=light and theme=dark](/assets/images/viewer/v10-theme.png){: .pw-img }

## Check it worked

Open the link or the page. The toolbar, zoom, panel and theme are the ones you chose.

## Next

- [Viewer options](/paperwork.view/options.html): every option and every value.
- [Customise the style](/paperwork.view/customize-appearance.html): change the colours and fonts.
