---
layout: default
render_with_liquid: false
title: Paperwork.Design
nav_order: 1
has_children: true
has_toc: false
description: "The Paperwork template designer: build or import a document template, preview it with your data, then publish it or export it to share."
---
# Paperwork.Design
{: .no_toc }

**The Designer is where you build document templates and choose who can use them. It's for the people who design templates and the people who run them for a team.**

A template is an HTML and CSS layout, JSON data, and fields for the values that change each time. In the Designer you build one visually or in code, preview it with your data, check each change in as a version, and publish it. Once it's published, people, scripts and AI can all make documents from that one version.

![My Templates in the Designer, with a card for each template, its status, and buttons to see the details, run, edit or delete it](/assets/images/designer/designer-my-templates.png){: .pw-img }

### Who it is for

- Designers and frontend developers who build templates (Editors).
- The people who decide which templates a team uses, and who can use them (Publishers).
- Anyone who wants to build templates of their own in My templates (Writers).

### Use it when

- You need to make a template or change one.
- You want everyone on a team to use the same approved version of a document.
- You want to bring in a Word document and turn it into a template.

### Use something else when

| If you need... | Use |
|---|---|
| To give people a document from a link or on your site | [Paperwork.Viewer](/paperwork.view/) |
| Documents made by a script, on a schedule, or in a pipeline | [Paperwork.CLI](/paperwork.cli/) |
| Documents made inside your own .NET application | [Paperwork.Core](/paperwork.core/) |
| Claude to write a template or make a document for you | [Paperwork.Skill](/paperwork.skill/) |

Open the designer at [paperwork.design](https://paperwork.design/).

![The visual designer: a letter being designed on the left, and the generated letter in the preview on the right](/assets/images/designer/designer-two-column.png){: .pw-img }

You design a template on the page, with a toolbar like a word processor, and the preview shows the document you get. If you know HTML and CSS you can [work in code](/paperwork.design/modes.html) instead.

## Start with the one that sounds like you

| You are... | You want to... | Start with |
|---|---|---|
| **New to Paperwork** | Make a first template and see a document | [Make your first template](/paperwork.design/first-template.html) |
| **A Writer or an Editor** | Design and build templates, with fields, data and assets, and publish them | [Design and build templates](/paperwork.design/build.html) |
| **A Publisher** | Run a team: collections, people and licences | [Manage team templates](/paperwork.design/manage.html) |
| **A portal admin** | Set up and look after the portal | [Build your portal](/paperwork.design/portal-admin.html) |

## In this section

| Page | What it covers |
|---|---|
| [Find your way around](/paperwork.design/getting-started.html) | Sign in, the home page, the menu, and finding templates. |
| [Design and build templates](/paperwork.design/build.html) | Create and import, the designer and the editor, shared content, assets, preview, template details, publishing and the waste basket. |
| [Manage team templates](/paperwork.design/manage.html) | Collections and teams, and licences and permissions. |
| [Build your portal](/paperwork.design/portal-admin.html) | What a portal admin looks after. |
| [Fields](/paperwork.design/fields.html) | The values that change each time, with a page for each of the 18 field types. |
| [Data sources](/paperwork.design/data.html) | Getting data into a template, with a page for each source type. |
| [Troubleshooting](/paperwork.design/troubleshooting.html) | When something does not work. |
| [What's changed](/paperwork.design/whats-changed.html) | What is new, release by release. |

## Accounts and licences

Anyone can open a public template without an account. To build templates you sign in, and every account starts as a Writer. A Writer can design, edit and preview templates of their own, and publish them for anyone to use. Publishing a template just for yourself needs an Editor licence, and publishing to a collection needs a Publisher licence. See [Licences and permissions](/paperwork.design/permissions.html) for what each licence can do, and [Roles and access](/roles/) for the roles in plain words.

## The template language

Everything you write in a template uses the same HTML, CSS and expression language as the other products. It is documented in [Paperwork.Reference](/paperwork.core/reference/).

## Related pages

- [Glossary](/glossary/): the pieces of Paperwork, and what each word means.
- [Data and fields](/data-and-fields/): how a template gets its values and its lists.
- [Portals](/portals/) and [Signing in](/signing-in/).
