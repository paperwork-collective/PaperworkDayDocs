---
layout: default
render_with_liquid: false
title: Atlassian Jira
parent: Data sources
parent_url: /paperwork.design/data.html
grand_parent: Paperwork.Design
grand_parent_url: /paperwork.design/
nav_order: 3
has_children: false
has_toc: false
description: "The Atlassian Jira data source in the Paperwork Designer: data from Jira, through a connection the person making the document signs in to."
---
# Atlassian Jira
{: .no_toc }

## What it is

Data from Atlassian Jira. It is an authenticated connection: the people who make a document from the template have to be signed in first.

## Licence

Designing a template with this source needs an Editor or Publisher licence. The Designer says it when you choose it: "Please upgrade your account to Editor to use our authenticated feeds, along with many other features." People who only make documents need a Writer licence. See [Licences and permissions](/paperwork.design/permissions.html).

## Add it

1. Choose **Add data source**, enter an id and choose **Atlassian Jira**.
2. The dialog shows the state of the connection, such as **Connected**, or "This connection is not available on this portal", with an **Authorize** button.
3. Choose **Authorize** and sign in. Then complete the location step.

## Settings

The location step has the same settings as an [Open data feed](/paperwork.design/data/open-data-feed.html).

## When someone makes a document

They sign in, and accept the terms. The template's owner needs to keep an Editor or Publisher licence for it to keep working.

## Next

- [Data sources](/paperwork.design/data.html).
