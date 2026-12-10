---
layout: default
render_with_liquid: false
title: Data sources
parent: Paperwork.Design
parent_url: /paperwork.design/
nav_order: 7
has_children: true
has_toc: false
description: "Add data to a Paperwork template: editable content, an open data feed, a Jira connection, a remote request with no CORS, or a file from your shared assets."
---
# Data sources
{: .no_toc }

## What you'll do

Give a template data beyond single values, such as a list of line items or a customer record, by adding a data source.

## Before you start

- A template open in the [editor](/paperwork.design/editing.html).
- The data, or the address it is loaded from.

## Steps

**1. Add the source.** Choose **Add data source** in the editor's menu.

**2. Give it an id.** The id is how the template refers to the data, such as `{{order.total}}`. It can only contain letters and underscores, must be unique within the template, and cannot be `fields`, `user` or `environment`, which are reserved.

![The first step of adding a data source, with the source id and the source type](/assets/images/designer/designer-add-data-source.png){: .pw-img .pw-img-natural }

**3. Choose the source type.** Each type has its own page.

| Source type | What it is |
|---|---|
| [**Editable Content**](/paperwork.design/data/editable-content.html) | JSON kept in the template, or provided when the document is generated. |
| [**Open data feed**](/paperwork.design/data/open-data-feed.html) | The address of a feed, loaded when the document is generated. |
| [**Atlassian Jira**](/paperwork.design/data/jira.html) | Data from Atlassian Jira. |
| [**Remote Request (no CORS)**](/paperwork.design/data/no-cors.html) | A request made on your behalf, for an address that a browser would block from a web page. |
| [**Shared Asset File**](/paperwork.design/data/shared-asset.html) | A data file from your [shared assets](/paperwork.design/assets.html), a layout, stylesheet, data file or image held in your account. |

**4. Fill in the details.** Choose **Next**, then enter the address the data is loaded from. Use `{{handlebars}}` to put a field's value in the address, for example `https://example.com/data/{{$fields.companyCode}}.json`, so each person who fills in the field gets their own data. To change a data source afterwards, open its tab and choose the pencil: you can change it from remote to static or the other way, or change it completely. Choose the request method and the format of the response: JSON, a cascading style sheet, HTML or XHTML (valid XML content). The new source gets its own tab in the editor, where you can see the data it loaded.

![The second step of adding a data source, with the request method, the request address, the request parameters and the response format](/assets/images/designer/designer-add-data-location.png){: .pw-img .pw-img-natural }

**5. Run the template.** Choose **Run**, and check the data appears.

## Connections to check

On a template's page, **Data Connections** lists the sources that need access. A connection shows whether it is valid and active for you, and so can be used to load data. See [Template details](/paperwork.design/template-details.html).

## Check it worked

- The data source has a tab, showing the loaded content.
- **Run** succeeds. If a source cannot be loaded, the bar at the bottom shows what went wrong. See [Troubleshooting](/paperwork.design/troubleshooting.html).

## Next

- [Data and fields](/data-and-fields/), for how values and lists reach a template.
- [Portals](/portals/), for the addresses a portal lets templates call.
