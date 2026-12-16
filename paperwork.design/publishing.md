---
layout: default
render_with_liquid: false
title: Publish and share
parent: Design and build templates
parent_url: /paperwork.design/build.html
grand_parent: Paperwork.Design
grand_parent_url: /paperwork.design/
nav_order: 9
has_children: false
has_toc: false
---
# Publish and share
{: .no_toc }

## Check out and check in

A template is saved in versions. To change one, **check it out**. On a checked-in template, **Edit** asks: "Do you want to check out version {n} to be able to edit the content? Whilst checked out, no-one else will be able to change the file, but any published versions can still be used." Choose **Check-out**.

![The check out box, with a picture of the template and the question: Do you want to check out version 1.2 to be able to edit the content?](/assets/images/designer/designer-check-out.png){: .pw-img .pw-img-natural }

When you are happy, **check it in**, from **Check in** in the editor's menu or from the template's page. The dialog says "Check in version {n} to be able to share it with others." Checking in saves the version so that others who can edit the file can get it. Documents are still created from the published version until this one is published.

![The check in box, with a tick box to keep a check out to continue editing](/assets/images/designer/designer-check-in.png){: .pw-img .pw-img-natural }

- Tick **Keep a check out to continue editing** to check in and carry on working.
- If the last run of the template failed, the dialog tells you your latest edits have not been saved, and lets you check in your latest edits or keep the last version that ran. See [Troubleshooting](/paperwork.design/troubleshooting.html).

## Publish

Choose **Publish** in the editor's menu, or on the template's page. The dialog is headed "Publish version {n} to create the new standard!": this will be the new version everyone uses by default. ![The Publish box: Publish to a public or a personal template, the share card tick box and the notes on what each does](/assets/images/designer/designer-publish.png){: .pw-img .pw-img-natural }

You choose where to publish it:

| Publish to | Who can use it |
|---|---|
| **Public** | Anyone. It is listed in the published templates. |
| **Personal** | Only you, signed in. It is not listed. Needs an Editor or Publisher licence. A Writer is told so, and can choose Public instead. |
| **A collection** | Private to the members of the collection. |

Public and Personal are for your own templates in My templates. A collection's template is only ever published to its collection.

**Include share-card** is ticked by default. It adds the template's preview picture, title and description, which show when a link to the template is pasted into Mail, LinkedIn, Slack, WhatsApp or Teams.

{: .important }
> **Use sample data on a public template.** The preview picture shows wherever the link is shared, so use sample data, not real names or contact details.

A published template can be deleted later so that it is no longer shown, but its source remains, and others may have linked to it.

Published templates are what the [viewer](/paperwork.view/) shows and what the [CLI](/paperwork.cli/) generates from with `--template`, `--personal` or `--collection`.

## Publish as a Blueprint

A Blueprint is a template that others can import and use as a starting point. Choose **Make public blueprint** in the editor's menu to share yours. The dialog is headed "Publish as Reference Blueprint".

| Setting | Description |
|---|---|
| **Publish to** | Where the blueprint goes, such as the Public Blueprints Library. |
| **Replace existing blueprint** or **Create a new Blueprint** | Replace one you published before, or add a new one. |
| **Title**, **Description** | How the blueprint is shown. |
| **Tags** | Up to ten words or short phrases, separated by commas, to help people find it. |
| **Include share-card** | The picture, title and description that show when a link is pasted into a message. |

![The Publish as Reference Blueprint box, with where to publish, replace or create new, title, description, tags and the share card](/assets/images/designer/designer-blueprint.png){: .pw-img .pw-img-natural }

## When the engine is newer

The engine is the part of Paperwork that lays out and writes the document. Each template you publish records the engine release it was published on, and the [Viewer](/paperwork.view/engine-version.html) always makes the document on that release. Published links do not change when Paperwork is updated.

The Designer always runs the latest engine. If a template was published on an older one, the editor shows this notice:

![The Designer notice that a template was designed with an older Paperwork release](/assets/designer-engine-version-notice.png)

*"Designed with Paperwork 9.9.0. The Designer now uses 9.9.1, so check it looks right before you publish. Published links keep using 9.9.0 until you publish again."*

The template's page and the check-in dialog say the same when you come to publish. The dialog's wording is: "Publishing moves this template from Paperwork {older} to {current}. Published links use {older} until then."

Check that the template still looks right, then publish it again to move it to the new engine. Until you do, anyone using the published links sees it as it was.

The [CLI](/paperwork.cli/) and [Paperwork.Core](/paperwork.core/) are not affected. They use the version you install.

## Embed and link

Every template has a unique reference you can use in the viewer, the CLI and your own pages. Choose to **embed** the template to see:

![The Embed your template box, with the template reference and the link that opens it in the Viewer, each with a copy button](/assets/images/designer/designer-embed.png){: .pw-img .pw-img-natural }

- the **template reference**, and for a collection, the **collection reference**, each with a button to copy it;
- a **link** that opens the template in the [viewer](/paperwork.view/links.html). For a personal template the link has `/personal/` in it.

The reference is the value for `data-pw-template` in [Embed with HTML](/paperwork.view/embedding.html), and for `--template` in the CLI.

## Export

**Export** downloads a template as a file, which can be imported into another portal. You can set the title, the description, which version to export, and the file name.
