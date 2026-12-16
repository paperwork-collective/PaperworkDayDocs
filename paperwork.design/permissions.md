---
layout: default
render_with_liquid: false
title: Licences and permissions
parent: Manage team templates
parent_url: /paperwork.design/manage.html
grand_parent: Paperwork.Design
grand_parent_url: /paperwork.design/
nav_order: 2
has_children: false
has_toc: false
description: "What the Writer, Editor, Publisher and portal licences let people do in the Paperwork Designer, feature by feature."
---
# Licences and permissions
{: .no_toc }

Every person in Paperwork has a licence, and the licence decides what the Designer lets them do. This page lists it feature by feature. For the roles in plain words, see [Roles and access](/roles/).

## What you'll do

Find out which licence a person needs for a task, and what they can do in the Designer with the licence they have.

## The licences

| Licence | Who it is for | What it adds |
|---|---|---|
| **Writer** | Anyone who fills in documents or keeps templates of their own. Free for individuals. | Create or import templates, update and save document values, design with data and style, and export without limits. |
| **Editor** | Designers and developers who build templates. | Full control of template content with check in and check out, add data feeds and dynamic content, publish publicly or for yourself, and automation. |
| **Publisher** | Team leads who run collections. | Create any number of collections, manage who can change your templates, and publish templates privately to share with editors and writers. |
| **Portal subscription** | An organisation that wants its own Paperwork. | Everything in the Publisher licence, on a portal of your own: your own address, styling, allowed data sources, terms and portal administrators. Price on request. |

Each licence includes everything in the ones before it. A person who joins a team keeps the licence they bought: the team's Publisher invites them to one of their seats, and their own templates stay with them. See [Collections and teams](/paperwork.design/collections.html).

![Licence options: the Writer, Editor and Publisher licences and the Portal subscription, each with what it includes](/assets/images/designer/designer-licence-options.png){: .pw-img }

## What each licence can do

**Yes** means the licence includes it.

![Feature comparison by role: the features of the Designer in groups, with a tick or a cross for the Writer, Editor and Publisher licences](/assets/images/designer/designer-licence-comparison.png){: .pw-img }

### Making documents

| Feature | Writer | Editor | Publisher |
|---|---|---|---|
| From basic, reference and dynamic content templates | Yes | Yes | Yes |
| With security restrictions | Yes | Yes | Yes |
| With open remote feeds | Yes | Yes | Yes |
| With closed or authenticated remote feeds | Yes | Yes | Yes |
| Generate in the Viewer, or in the CLI, with a template ID | Yes | Yes | Yes |

A person who makes a document from a template that uses an authenticated feed must sign in and accept the terms. The template's owner needs an Editor or Publisher licence for it to keep working.

### My templates

| Feature | Writer | Editor | Publisher |
|---|---|---|---|
| Have a My templates collection | Yes | Yes | Yes |
| Copy reference templates and published templates | Yes | Yes | Yes |
| Modify template properties and document parameters | Yes | Yes | Yes |
| Edit template content | Yes | Yes | Yes |
| Delete templates in their own collection | Yes | Yes | Yes |
| View the document generation logs | No | Yes | Yes |
| Capture the history of generation | No | Yes | Yes |

### In the editor

| Feature | Writer | Editor | Publisher |
|---|---|---|---|
| Create, design and preview templates | Yes | Yes | Yes |
| Add custom parameters (fields) | Yes | Yes | Yes |
| Export for the Viewer, and for the CLI and automation | Yes | Yes | Yes |
| Add open data feeds | Yes | Yes | Yes |
| Add authenticated data feeds | No | Yes | Yes |
| Design with remote requests without CORS, and with oAuth API access | No | Yes | Yes |
| Check in and check out versions | No | Yes | Yes |
| View individual versions, and undo or delete versions | No | Yes | Yes |
| Publish public templates | Yes | Yes | Yes |
| Publish private templates, to a collection | No | No | Yes |

In the data source dialog, the Designer says it too: "Please upgrade your account to Editor to use our authenticated feeds, along with many other features."

### In a collection

| Feature | Writer | Editor | Publisher |
|---|---|---|---|
| View published templates | Yes | Yes | Yes |
| Create documents from templates | Yes | Yes | Yes |
| Add templates to the collection | No | Yes | Yes |
| Edit templates in the collection | No | Yes | Yes |
| Import and export templates | No | Yes | Yes |
| Delete their own unpublished templates | No | Yes | Yes |
| Publish templates privately | No | No | Yes |
| Delete other people's templates, including published ones | No | No | Yes |
| Change the collection's permissions and details | No | No | Yes |
| Create and delete collections | No | No | Yes |

The collection rows apply only where the person has been given that role in the collection. A Writer licence does not let someone edit a collection's templates, even if they are added as an editor.

## What people see in the Designer

The menu has **Create**, **Library**, **Shared**, **Public** and **Admin** groups. The **Admin** group, with the waste basket and the portal configuration, is for portal admins. See [Find your way around](/paperwork.design/getting-started.html).

What changes with the licence is what the pages let you do:

- A Writer can design, edit and preview templates of their own, and publish them for anyone to use. A Writer has no separate check in, because publishing saves the version, and cannot publish just for themselves.
- An Editor can also check in and out, keep versions, add authenticated data feeds, and publish publicly or for themselves.
- A Publisher can also create collections and publish to them, and manage the people in them.

## Choose and change a licence

**Licence options** lists the licences with a **Manage Subscription** button on each. Payments are handled by Stripe. To change what you hold, or to give licences to other people, see [Collections and teams](/paperwork.design/collections.html).

## Next

- [Roles and access](/roles/), for the roles in plain words.
- [Collections and teams](/paperwork.design/collections.html).
