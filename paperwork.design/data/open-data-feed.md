---
layout: default
render_with_liquid: false
title: Open data feed
parent: Data sources
parent_url: /paperwork.design/data.html
grand_parent: Paperwork.Design
grand_parent_url: /paperwork.design/
nav_order: 2
has_children: false
has_toc: false
description: "The Open data feed source in the Paperwork Designer: data loaded from a public address when the document is made."
---
# Open data feed
{: .no_toc }

## What it is

An address of a feed, which is loaded by the client at run time.

## Use it for

- Public data on a web address, such as a JSON file in a public repository, or a public API.
- The same template making a different document as the feed changes. A field in the address, such as a company code, can choose which file is loaded.

## Add it

1. Choose **Add data source**, enter an id and choose **Open data feed**.
2. On the next step, specify the location of the data.

## Settings

| Setting | What it does |
|---|---|
| **Request Method** | How the address is called. **GET Request** is the one offered. |
| **Request Url** | The address of the data. It must be a valid, fully qualified `http` or `https` address that can be reached. A **Smart Urls** menu helps to build it. |
| **Request Access** | **Public Feed**, **Private (or CORS) Feed** or **Authenticated Feed**, for how the address is reached. |
| **Request Parameters** | Values added to the request. |
| **Response Format** | What comes back: **Json**, **Cascading Style-sheet**, **Html Content** or **X-Html Content** (valid XML content). |

The dialog then says **Response received** once the address has answered, with **Check Again** if it has not, and "Could not connect" if it cannot be reached.

## In your template

Read the data by its id, such as `{{model.items}}`. The Invoice Summary example loads a different file for each company code, with the company code field written into the address.

## Next

- [Data sources](/paperwork.design/data.html).
- [Remote Request (no CORS)](/paperwork.design/data/no-cors.html), for an address a browser cannot reach directly.
