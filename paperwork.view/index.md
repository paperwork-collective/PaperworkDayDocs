---
layout: default
render_with_liquid: false
title: Paperwork.Viewer
nav_order: 2
has_children: true
has_toc: false
description: "The Paperwork Viewer: open, fill in and download a document from a published template, from a link or inside your own web page, with nothing to install."
---
# Paperwork.Viewer
{: .no_toc }

**The Viewer is where people open a Paperwork template as a document: they fill in the fields and download the PDF. It is the one place your users go, from a link or from inside your own website or app. Nobody needs to install anything, and no account is needed to open a public template.**

## What it is

The Viewer is where you create documents, not templates. A document is the output: a moment in time, the attachment you create for your users, the form you send to a client, or the report you add to your document store. It is a fully featured PDF viewer, and anyone can use it.

The Viewer is a web page that turns a published Paperwork template into a document in the visitor's browser. The visitor sees the pages, can zoom, fill in the template's fields and download the PDF. It is the general access point to Paperwork for the people who use documents. They never use the Designer, which is where templates are made.

Because the document is made in the visitor's browser, each visitor gets their own: the values they type, or the values in the link, are used for that one document.

Open it directly at [paperwork.vu](https://paperwork.vu/).

![An expense claim open in the Viewer: the toolbar across the top and the document below](/assets/images/viewer/v01-document-open.png){: .pw-img }

## Which of these are you?

The Help here is for the person who sets the Viewer up. Pick the one that sounds like you.

| You are... | You want to... | Start with |
|---|---|---|
| **An IT manager** moving Word templates to Paperwork | Give your employees one place to open a document, fill in the fields and download it | [Team templates](/paperwork.view/team-documents.html) |
| **A website or app owner** | Add reports and PDF output to your own site or product | [Getting PDFs on your public site](/paperwork.view/public-site.html) |
| **Someone sharing a document** | Send a link that opens a document already filled in | [Link to a document](/paperwork.view/links.html) |
| **Someone using a document** | Fill it in and save the PDF | [Fill in a document and download it](/paperwork.view/fill-and-download.html) |

## Who it is for

- IT managers who want their people to get a filled-in document from one address, instead of opening Word.
- Website and app owners who want documents and reports as PDF inside their own pages, and to react to them from their own code.
- Anyone who wants to give someone a link to a document that is made the moment it is opened.
- Template builders who want to check how a published template looks to the people who use it.

## Use it when

- The people who need the document are on the web, and you want them to open it, fill it in and download it.
- You want the document inside a page you already have, such as an intranet, a customer portal or a help page.
- The data for the document is known to the page or the link, or the visitor can type it.

## Use something else when

| If you need... | Use |
|---|---|
| Documents made by a script, on a schedule, or in a pipeline, with no browser | [Paperwork.CLI](/paperwork.cli/) |
| Documents made inside your own .NET application | [Paperwork.Core](/paperwork.core/) |
| To make the template itself | [Paperwork.Design](/paperwork.design/) |
| Claude to make the document for you | [Paperwork.Skill](/paperwork.skill/) |

The Viewer also needs a modern web browser, and the first document on a page can take a few seconds to appear while the engine starts.

## In this section

| Page | What it covers |
|---|---|
| [The Viewer at a glance](/paperwork.view/at-a-glance.html) | What is on the screen, and what each part does. |
| [Getting started](/paperwork.view/getting-started.html) | Open a template from a link, then put it on a page, in about ten minutes. |
| [Team templates](/paperwork.view/team-documents.html) | Give your people one place to open Word-style documents, fill in the fields and download them. |
| [Getting PDFs on your public site](/paperwork.view/public-site.html) | Put documents on your own website or app, with a script and a div or your own JavaScript. |
| [Customise](/paperwork.view/customise.html) | The display, the style, and the engine version. |
| [Troubleshooting](/paperwork.view/troubleshooting.html) | When the Viewer does not show what you expect. |

All of these share the same [viewer options](/paperwork.view/options.html): the toolbar preset, the zoom level, the side panel and which actions are available.

## What it shows

The Viewer can show:

- a **published template**, by its id: public, personal, or in a collection;
- **your own content**, sent from the page: HTML layouts, CSS styles, JSON data and field values. See [Show your own content](/paperwork.view/send-content.html).

Templates are made and published in [Paperwork.Design](/paperwork.design/). The HTML, CSS and expression language they use is the same one documented in the [Reference](/paperwork.core/reference/).

## Start here

[The Viewer at a glance](/paperwork.view/at-a-glance.html) shows the screen. [Getting started](/paperwork.view/getting-started.html) takes about ten minutes: open a published template from a link, then put it on a page. If you are moving Word templates, go to [Team templates](/paperwork.view/team-documents.html) instead.

## Related pages

- [Glossary](/glossary/): the pieces of Paperwork, and what each word means.
- [Data and fields](/data-and-fields/): how a template gets its values and its lists.
- [Portals](/portals/) and [Signing in](/signing-in/).
