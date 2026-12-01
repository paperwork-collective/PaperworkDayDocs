---
layout: default
render_with_liquid: false
title: Getting started
parent: Paperwork.Viewer
parent_url: /paperwork.view/
nav_order: 1
has_children: false
has_toc: false
description: "Open a published template in the Paperwork Viewer from a link, fill a field from the address, then put the Viewer on your own page."
---
# Getting started
{: .no_toc }

About ten minutes. You will open a published template from a link, fill a field from the address, then put the Viewer on a page of your own.

## Before you start

- A web browser. You do not need an account to open a public template.
- For the last step, a web page you can edit.

Two ideas are all you need first:

- A published template has an **id**, written `owner:name`. The example below is `paperwork:invoice-summary`. The same template has a web address, `https://paperwork.vu/owner/name`.
- A template has **fields**: values that change from one document to the next. This template has `companyCode` (the client account, `acme` or `globex`) and `invoiceMonth` (a month number, 1 to 12). Both are required, and use their defaults when you do not give them.

## 1. Open a template from a link

Open this address:

```text
https://paperwork.vu/paperwork/invoice-summary
```

The Viewer opens an invoice summary, made in your browser, for the template's defaults: Acme Ltd, March.

<div class="pw-shot"><span class="pw-shot-id">V39</span><span class="pw-shot-what">The invoice-summary template open in the Viewer, with the default company.</span><span class="pw-shot-file">assets/images/viewer/v39-invoice-summary.png</span></div>

## 2. Fill a field from the link

Add the field values to the address, after a `?`, and join them with `&`:

```text
https://paperwork.vu/paperwork/invoice-summary?companyCode=globex&invoiceMonth=11
```

The same summary opens for Globex Corporation, for November.

![The invoice summary open for Globex Corporation and November](/assets/images/viewer/v16-link-with-values.png){: .pw-img }

You can also choose **Fill in** in the toolbar and choose the values, then **Update document**. **Download** saves the PDF.

![The Fill in the details form, with Globex Corporation and November chosen and the Update document button](/assets/images/viewer/v16-fill-in.png){: .pw-img }

## 3. Put it on a page

Add this to a page, where you want the document to appear:

```html
<script src="https://paperwork.vu/er.js"></script>

<div data-pw-container="invoice"
     data-pw-template="paperwork:invoice-summary"
     data-pw-height="520px"></div>
```

Here it is, working:

<div class="pdf-container" style="margin-bottom:20px" data-pw-container="gs-invoice" data-pw-template="paperwork:invoice-summary" data-pw-ui="Minimal" data-pw-zoom="FullWidth" data-pw-height="520px"></div>

<div class="pw-shot"><span class="pw-shot-id">V12</span><span class="pw-shot-what">A web page with the invoice open inside it, between a heading and some text.</span><span class="pw-shot-file">assets/images/viewer/v12-embed-on-page.png</span></div>

## Check it worked

- The link opens an invoice summary, and with `?companyCode=globex&invoiceMonth=11` it shows Globex Corporation and November.
- The embedded viewer shows the same invoice on your page. It starts when it scrolls into view, so it can take a few seconds to appear.

If something does not appear, see [Troubleshooting](/paperwork.view/troubleshooting.html).

## Next

- [Link to a document](/paperwork.view/links.html): every option you can put in a link.
- [Embed with HTML](/paperwork.view/embedding.html): the `data-pw-*` attributes.
- [Embed with JavaScript](/paperwork.view/javascript.html): choose the template and data from your own code.
- [Open the Blueprint ->](https://paperwork.design/blueprints/qWI7fSfYtXvOVxga3e1f) to see how this template is made. Choose **Try it** to change it, without an account. Nothing is saved.
- [Make your own template](/paperwork.design/) in the Designer.
