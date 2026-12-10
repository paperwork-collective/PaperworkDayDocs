---
layout: default
render_with_liquid: false
title: Remote Request (no CORS)
parent: Data sources
parent_url: /paperwork.design/data.html
grand_parent: Paperwork.Design
grand_parent_url: /paperwork.design/
nav_order: 4
has_children: false
has_toc: false
description: "The Remote Request (no CORS) data source in the Paperwork Designer: a request to an address that a browser cannot reach directly."
---
# Remote Request (no CORS)
{: .no_toc }

## What it is

A remote request for an address that a web browser would not be allowed to call directly from a page. It is an authenticated connection, so the people who make a document from the template sign in first.

## Licence

Designing a template with this source needs an Editor or Publisher licence. People who make documents from it need a Writer licence. See [Licences and permissions](/paperwork.design/permissions.html).

## Add it

1. Choose **Add data source**, enter an id and choose **Remote Request (no CORS)**.
2. The dialog shows the state of the connection and an **Authorize** button, if the connection needs one.
3. Complete the location step.

## Settings

The location step has the same settings as an [Open data feed](/paperwork.design/data/open-data-feed.html). **Request Access** has **Private (or CORS) Feed** for addresses that need this.

## When someone makes a document

They sign in, and accept the terms. The template's owner needs to keep an Editor or Publisher licence for it to keep working.

## Next

- [Data sources](/paperwork.design/data.html).
- [Portals](/portals/), for the addresses a portal lets templates call.
