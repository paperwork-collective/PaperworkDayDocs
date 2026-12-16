---
layout: default
render_with_liquid: false
title: Collections and teams
parent: Manage team templates
parent_url: /paperwork.design/manage.html
grand_parent: Paperwork.Design
grand_parent_url: /paperwork.design/
nav_order: 1
has_children: false
has_toc: false
description: "Share Paperwork templates with a team in a collection: the Publisher role, creating a collection, adding people, and assigning, buying and reducing licences."
---
# Collections and teams
{: .no_toc }

A collection is a shared space for a team's templates. Only the members of a collection see its templates, and each member has a role in it that decides what they can do.

## What you'll do

Run a team in Paperwork as a Publisher: create a collection, put templates in it, add people to it, and give those people the licences they need.

## Before you start

- A **Publisher** licence. A Publisher can create collections, decide who is in them, publish to them, and assign the licences they hold. See [Licences and permissions](/paperwork.design/permissions.html) for what each licence does.
- The email addresses of the people you want to add.

## The Publisher role

The Publisher is the person who runs a team. A Publisher can:

- create any number of collections, and change or delete them;
- add, change, publish and delete templates in a collection, including other people's;
- change who is in a collection, and which role each person has there;
- own licences, and assign them to other people, and buy more or fewer.

A collection needs a Publisher. The person who creates it is its owner, and the collection shows **Your role** as Owner.

## Steps

**1. Find your collections.** **My collections** lists every collection you belong to, as an owner, editor or writer. **Shared collections** lists the ones shared with you. Each card shows the collection's icon, name, description and when it was last changed. Use the **Role** filter, the tags and the search to narrow the list.

![My collections: a card for each collection, with its icon, name and description, and the New collection button](/assets/images/designer/designer-my-collections.png){: .pw-img }

**2. Create a collection.** Choose **New collection**. Pick an icon from the list beside the box, enter a name, and choose **Add**. The new collection opens, ready for its description, its tags and its first template.

![The New collection box, with an icon list, a name box, and Cancel and Add](/assets/images/designer/designer-new-collection.png){: .pw-img .pw-img-natural }

**3. Set it up.** The page shows the name, description and tags, the owner, your role and the organisation. The pencil beside the name edits the collection's details. **Add New Template** makes a template in the collection, **Import Blueprint** starts one from a blueprint, and **Delete** deletes the whole collection.

![A collection, showing its owner, your role, the five tabs, and its published templates](/assets/images/designer/designer-collection-templates.png){: .pw-img }

**4. Use its tabs.**

| Tab | What it holds |
|---|---|
| **Templates** | The templates in the collection, shared with everyone who has access. Each card has buttons for the details, a run of the template, editing and deleting. |
| **Blueprints** | Locked templates published for the collection. Any editor or publisher can start a new document from one. They cannot be edited here, and a Publisher can delete one. |
| **Custom Fields** | Fields and values shared across every template in the collection. Use **Edit Fields** to define them. |
| **Assets** | Files shared privately across every template in the collection. |
| **Permissions** | Who can publish, edit or view the templates. |

What you see depends on your role in the collection:

| Role | What it shows |
|---|---|
| **Publisher** | All five tabs, with **Add New Template**. |
| **Editor** | **Templates**, **Blueprints**, **Custom Fields** and **Assets**, with **Add New Template**. There is no **Permissions** tab. On **Custom Fields** an Editor can choose **Edit Fields**, and on **Assets** an Editor can **Upload** files. |
| **Writer** | **Templates** only, with no **Add New Template**. Each template card shows its details and **Create document**, but not **Edit**. |

**5. Add people to the collection.** Open **Permissions**. There are three groups: Publishers, Editors and Writers.

| Group | What they can do | Licence they need |
|---|---|---|
| **Publishers** | Anything on the collection: change the permissions, add, delete, change and publish templates, or delete the whole collection. | Publisher |
| **Editors** | Add and change templates. They cannot change permissions, update the collection's details or publish templates. | Editor |
| **Writers** | View published templates and create documents from them, including any data connections. They must be signed in. | Writer |

In the **Add members** box of a group, type one or more email addresses, separated by commas or semicolons, and choose the magnifier. Each address appears as a row you can tick. For someone who has not joined yet, the row says **Invite pending**, and "Invited as Editor. They join this group when they accept." Choose **Add Selected**. The person shows in the group with "Joins when they accept the invite", and becomes active when they accept.

![The Permissions tab of a collection, with Collection Publishers, Collection Editors and Collection Writers, each with an Add members box](/assets/images/designer/designer-collection-permissions.png){: .pw-img }

{: .note }
> A member can only use a role their licence includes. A person added as an Editor who only holds a Writer licence works as a Writer until they have an Editor licence.

**6. Give people their licences.** Choose **Manage Licences** on the Permissions tab. The page lists your **Publisher**, **Editor** and **Writer** licences. Each card shows the total you hold, how many are still available, and who has each one.

- To give someone a licence, type their address in **Add members** on that card, choose the magnifier and then **Invite**. An invitation that has not been accepted shows "The invitation is pending", with a button to send it again.
- A person who holds a licence takes one seat. The seats still available are the ones you can give out.

![The Assign licences page, with a Publisher, an Editor and a Writer card, each showing the total, how many are available and who holds one](/assets/images/designer/designer-assign-licences.png){: .pw-img }

**7. Buy more licences, or fewer.** Choose **Buy** on a licence card. The box asks "How many Writer licences would you like in total?" Enter the number you want to hold, not the number to add, and choose **Save**. Raise it to buy more seats, and lower it to give seats up. The card shows the new total after a moment. If it still shows the old number, reload the page.

![The box for Writer licences: How many Writer licences would you like in total?](/assets/images/designer/designer-buy-licences.png){: .pw-img .pw-img-natural }

**8. Manage the subscription and payment.** Choose **Manage Billing** to open the payments page. Payments are handled by Stripe. It lists your plans, each with its price and the date the next payment is due, and the card it uses. Choose a plan to **Update plan**, **Cancel plan** or see the upcoming payment, and use **Change payment method** to change the card. Changing the number of seats part way through a billing period can show a part payment or a credit for the days left.

## Check it worked

- The people you added see the collection under **Shared collections** once they have accepted and signed in.
- The licence cards show the totals you set.
- The templates you published appear in the Viewer for the people in the collection. See [Team templates](/paperwork.view/team-documents.html).

## Next

- [Licences and permissions](/paperwork.design/permissions.html).
- [Publish and share](/paperwork.design/publishing.html), to publish a template to the collection.
