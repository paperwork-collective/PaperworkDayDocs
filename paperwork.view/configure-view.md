---
layout: default
render_with_liquid: false
title: Configure the view
parent: Team templates
parent_url: /paperwork.view/team-documents.html
grand_parent: Paperwork.Viewer
grand_parent_url: /paperwork.view/
nav_order: 6
has_children: false
has_toc: false
description: "Choose which buttons and panels your people see in the Paperwork Viewer: Download, Fill in, the More menu and the side panel."
---
# Configure the view
{: .no_toc }

## What you'll do

Limit the toolbar to what your people need, with an `actions` option on a link or an embed. For example, to show **Download** and **Fill in** and nothing else:

```text
https://paperwork.vu/acme/hr/offer-letter?actions=Download,FillFields
```

## Before you start

A link or an embed to a template. See [Link to a document](/paperwork.view/links.html) or [Add to your intranet](/paperwork.view/intranet.html).

## Steps

**1. Choose a preset, or the actions yourself.** The `ui` option picks a preset that sets the zoom, actions and side panel together:

| Preset | Shows |
|---|---|
| `Default` | The Download and Fill in buttons. |
| `Minimal` | A clean read-only view, with no controls. |
| `Sample` | Every action, for showing off a template. |

![The same document three times: ui=Default, ui=Minimal and ui=Sample, each with its toolbar](/assets/images/viewer/v07-ui-presets.png){: .pw-img }

**2. Or list the actions.** `actions` is `All`, `None`, or a list such as `Download,FillFields,CopyLink`. A value you give always wins over the preset.

![The same document with actions=None and with the default Download and Fill in buttons](/assets/images/viewer/v31-actions.png){: .pw-img }

## Check it worked

Open the link or the page. Only the buttons you chose are in the toolbar.

## Next

- [Customise the display](/paperwork.view/customise-display.html): zoom, the side panel and the theme.
- [Viewer options](/paperwork.view/options.html): every option and every value.
