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

## The workflow

1. **[Find your way around](/paperwork.design/getting-started.html)**: sign in, the home page and the menu.
2. **[Create or import](/paperwork.design/creating.html)** a template: start blank, bring in a Word document, paste content, or start from a Blueprint.
3. **[Edit it](/paperwork.design/editing.html)**: design visually or in code, then add [fields](/paperwork.design/fields.html), [data](/paperwork.design/data.html) and [assets](/paperwork.design/assets.html), and watch the [preview](/paperwork.design/preview.html).
4. **[Publish and share it](/paperwork.design/publishing.html)**: publicly, just for you, or privately to a [collection](/paperwork.design/collections.html), then embed it or generate from it with the [CLI](/paperwork.cli/).

## In this section

| Page | What it covers |
|---|---|
| [Find your way around](/paperwork.design/getting-started.html) | Sign in, the home page, the menu, and finding templates. |
| [Collections and teams](/paperwork.design/collections.html) | Running a team as a Publisher: collections, adding people, and assigning, buying and reducing licences. |
| [Licences and permissions](/paperwork.design/permissions.html) | What each licence can do in the Designer, feature by feature. |
| [Create and import](/paperwork.design/creating.html) | A new template, importing a file, Word or pasted content, and blueprints. |
| [The template designer](/paperwork.design/modes.html) | The visual designer, adding fields, and the document properties. |
| [The template editor](/paperwork.design/editing.html) | The code editor: switching modes, the help, layouts, stylesheets and data sources, the columns, and running a template. |
| [Fields](/paperwork.design/fields.html) | The values that change each time, with a page for each of the 18 field types. |
| [Data sources](/paperwork.design/data.html) | Getting data into a template, with a page for each source type. |
| [Assets](/paperwork.design/assets.html) | Images, fonts and other files. |
| [Preview](/paperwork.design/preview.html) | Running a template, trying values, and the execution log. |
| [Template details](/paperwork.design/template-details.html) | A template's page, its versions and its documents. |
| [Publish and share](/paperwork.design/publishing.html) | Check in, publish, blueprints, embed and export. |
| [Waste basket](/paperwork.design/waste-basket.html) | Restoring or deleting for good. |
| [Troubleshooting](/paperwork.design/troubleshooting.html) | When something does not work. |

## Accounts and licences

Anyone can open a public template without an account. To build templates you sign in, and every account starts as a Writer. A Writer can design, edit and preview templates of their own. Publishing a template, publicly or just for yourself, needs an Editor licence or above, and publishing to a collection needs a Publisher licence. See [Licences and permissions](/paperwork.design/permissions.html) for what each licence can do, and [Roles and access](/roles/) for the roles in plain words.

## The template language

Everything you write in a template uses the same HTML, CSS and expression language as the other products. It is documented in [Paperwork.Reference](/paperwork.core/reference/).

## Related pages

- [Glossary](/glossary/): the pieces of Paperwork, and what each word means.
- [Data and fields](/data-and-fields/): how a template gets its values and its lists.
- [Portals](/portals/) and [Signing in](/signing-in/).
