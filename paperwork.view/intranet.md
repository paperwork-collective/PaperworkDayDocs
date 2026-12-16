---
layout: default
render_with_liquid: false
title: Add to your intranet
parent: Team templates
parent_url: /paperwork.view/team-documents.html
grand_parent: Paperwork.Viewer
grand_parent_url: /paperwork.view/
nav_order: 6
has_children: false
has_toc: false
description: "Put a Paperwork template on an intranet page, so your people fill it in without leaving the page they already use."
---
# Add to your intranet
{: .no_toc }

## What you'll do

Put the Viewer on an intranet page, so people stay on a page they already use. The page chooses the template, and the Viewer opens it beneath.

## Before you start

- A published template. See [Access collections](/paperwork.view/collections-access.html).
- An intranet page you can edit, that allows a script and an element with `data-pw-*` attributes.
- For a template in a private collection, people sign in the first time. See [Signing in](/signing-in/).

## Steps

**1. Add the script and an element.** This is the whole embed:

```html
<script src="https://paperwork.vu/er.js"></script>

<div data-pw-container="offer"
     data-pw-template="offer-letter"
     data-pw-collection="acme:hr"
     data-pw-height="520px"></div>
```

For a template in a private collection, `data-pw-collection` names the collection. Leave it out for a public template.

![An intranet page with an account and month to choose, and the document open beneath them in the Default preset, with the Fill in and Download buttons](/assets/images/viewer/v29-intranet-embed.png){: .pw-img }

**2. Choose what people can do.** The toolbar can show only the actions you want. See [Configure the view](/paperwork.view/configure-view.html).

## Check it worked

Open the page. The Viewer appears where the element is and shows the template. If the element stays empty, see [Troubleshooting](/paperwork.view/troubleshooting.html).

## Next

- [Embed with HTML](/paperwork.view/embedding.html): every `data-pw-*` attribute, and several viewers on one page.
- [Embed with JavaScript](/paperwork.view/javascript.html): choose the template or values from the page.
- [Customise the style](/paperwork.view/customize-appearance.html): match your own colours and fonts.
