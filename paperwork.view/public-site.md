---
layout: default
render_with_liquid: false
title: Getting PDFs on your public site
parent: Paperwork.Viewer
parent_url: /paperwork.view/
nav_order: 4
has_children: true
has_toc: false
description: "Put reports and PDF output on your own website or app with the Paperwork Viewer: a div and one script, your own JavaScript, or your own content."
---
# Getting PDFs on your public site
{: .no_toc }

## What you'll do

Add reports and PDF output to your own website or app. The visitor sees the document on your page, fills in its fields and downloads the PDF, with nothing to install. You choose how much code to write, from none to a full integration.

This section is for website and app owners. If you are giving a team their documents, see [Team templates](/paperwork.view/team-documents.html).

## Pick your way in

| You want to... | Use |
|---|---|
| Put a document on a page with a script and an element, and no JavaScript of your own | [Embed with HTML](/paperwork.view/embedding.html) |
| Choose the template at run time, set values from the page, or get the PDF back into your code | [Embed with JavaScript](/paperwork.view/javascript.html) |
| Send a complete layout, style and data from the page, with nothing published first | [Show your own content](/paperwork.view/send-content.html) |
| Choose the toolbar, zoom, side panel, actions and theme | [Viewer options](/paperwork.view/options.html) |

Here is the smallest of them, working:

<div class="pdf-container" style="margin-bottom:20px" data-pw-container="ps-invoice" data-pw-template="paperwork:invoice-summary" data-pw-ui="Minimal" data-pw-zoom="FullWidth" data-pw-height="520px"></div>

```html
<script src="https://paperwork.vu/er.js"></script>

<div data-pw-container="invoice"
     data-pw-template="paperwork:invoice-summary"
     data-pw-height="520px"></div>
```

![A web page with the invoice open inside it, between a heading and some text](/assets/images/viewer/v12-embed-on-page.png){: .pw-img }

## Next

- [Getting started](/paperwork.view/getting-started.html): open a template from a link, then put it on a page, in about ten minutes.
- [Customise](/paperwork.view/customise.html): make the Viewer look like your site.
- [Troubleshooting](/paperwork.view/troubleshooting.html).
