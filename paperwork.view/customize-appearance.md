---
layout: default
render_with_liquid: false
title: Customise the style
parent: Customise
parent_url: /paperwork.view/customise.html
grand_parent: Paperwork.Viewer
grand_parent_url: /paperwork.view/
nav_order: 2
has_children: false
has_toc: false
description: "Give your portal's Paperwork Viewer its own colours, fonts and corners with a few lines of CSS in Portal Configuration. Only the frame around the document changes."
---
# Customise the style
{: .no_toc }

## What you'll do

Give the Viewer on your portal its own colours, fonts and corners, by adding a few lines of CSS in Portal Configuration. Only the frame around the document changes: the header, the toolbar, the buttons, the side panel and the dialogs. The pages of the document are never touched.

This is for the people who run a portal. The people who use the Viewer do nothing: they open the same links and embeds as before, and see your look.

![The Viewer by default, and with the custom CSS below, in dark and light](/assets/images/viewer/customize-before-after.png){: .pw-img }

## Before you start

- You run the portal, as its owner or administrator, so **Portal configuration** shows in the Designer's menu.
- You know the colours and the font you want. Colours are written as hex codes, such as `#0f3550`.

## Steps

**1. Open the Custom CSS.** In the Designer, open **Portal configuration**, find **Custom CSS** and choose **Edit**.

![The Custom CSS section of Portal Configuration, with an Editor box and a Viewer box](/assets/images/viewer/customize-css-portal-config.png){: .pw-img }

**2. Add your CSS to the Viewer box.** The box is labelled **Viewer (also saved to the viewer)**. The **Editor** box next to it styles the Designer for your portal in the same way, and can stay empty.

Start with the example below, and change the colours to yours.

**3. Save.** Choose **Save**, then open your Viewer and reload the page. Check it in both the dark and the light theme, with a document open and with the **Fill in** form open.

## An example

This example gives the Viewer a navy header with a sand rule and button, and a serif font for the headings.

```css
/* Tidewell theme for the Paperwork Viewer */
:root {
  --pv-accent: #e9bc87;            /* sand: rules, links, highlights */
  --pv-on-accent: #0f3550;         /* ink on a sand button */
  --pv-header-bg: #0f3550;         /* navy header */
  --pv-header-rule: #e9bc87;
  --pv-header-name-accent: #e9bc87;
  --pv-logo-colour: #e9bc87;
  --pv-avatar-bg: #e9bc87;
  --pv-avatar-ink: #0f3550;
  --pv-font-head: "Source Serif 4", Georgia, serif;
  --pv-radius: 4px;
  --pv-rule: 3px;
}
:root.light {
  --pv-accent: #0f3550;
  --pv-on-accent: #ffffff;
  --pv-canvas: #f3f1ec;
  --pv-header-bg: #0f3550;
  --pv-header-rule: #e9bc87;
  --pv-header-name-accent: #e9bc87;
  --pv-logo-colour: #e9bc87;
  --pv-avatar-bg: #e9bc87;
  --pv-avatar-ink: #0f3550;
}
```

The first block applies to both themes. The second, `:root.light`, applies only when the visitor has chosen the light theme. It sets a navy accent, because a pale accent such as sand is hard to read on white.

## How it works

The Viewer is built from CSS variables, so you can change its look with a few lines and no selectors. There are two layers.

- **Base variables** set the accent, the surfaces, the text colours, the lines, the fonts and the sizes. Change one and everything that uses it follows.
- **Component variables** set one part of the Viewer, such as the header or the buttons. Each one starts from a base variable, so you only set the ones you want to differ.

Write them on `:root` to change both themes. The Viewer is dark by default, and a visitor can switch it to light. Write them on `:root.light` to change only the light theme.

### Base variables

| Variable | What it sets |
|---|---|
| `--pv-accent` | The main colour: rules, highlights, links and the primary button. |
| `--pv-on-accent` | The text colour on an accent button. |
| `--pv-surface` | The background of the toolbar, the side panel, cards and menus. |
| `--pv-raised` | The background of form fields. |
| `--pv-canvas` | The area behind the document. |
| `--pv-ground` | The background of the list of templates and collections. |
| `--pv-ink`, `--pv-muted` | The text colour, and the quieter text colour. |
| `--pv-divider`, `--pv-control-border` | The lines between areas, and the border of controls. |
| `--pv-warn`, `--pv-danger`, `--pv-success` | The colours for warnings, errors and success. |
| `--pv-font`, `--pv-font-head`, `--pv-font-mono` | The body, heading and code fonts. |
| `--pv-radius` | The corner rounding of buttons, fields and cards. The default is square. |
| `--pv-rule` | The thickness of the rule under the header and on top of cards. |

### Component variables

| Part | Variables |
|---|---|
| Header | `--pv-header-bg`, `--pv-header-ink`, `--pv-header-muted`, `--pv-header-rule`, `--pv-header-control-border` |
| Name and logo | `--pv-header-name-ink`, `--pv-header-name-accent`, `--pv-logo-colour` |
| Signed-in avatar | `--pv-avatar-bg`, `--pv-avatar-ink` |
| Toolbar | `--pv-toolbar-bg`, `--pv-toolbar-line` |
| Buttons | `--pv-button-bg`, `--pv-button-ink`, `--pv-button-border`, `--pv-button-hover-bg`, `--pv-button-hover-ink`, `--pv-button-hover-border`, `--pv-button-on-bg`, `--pv-button-on-ink`, `--pv-button-primary-bg`, `--pv-button-primary-ink` |
| Fields | `--pv-input-bg` |
| Side panel | `--pv-panel-bg`, `--pv-panel-line`, `--pv-panel-tab-ink`, `--pv-panel-tab-on-ink`, `--pv-panel-tab-on-line`, `--pv-thumb-current` |
| Cards and menus | `--pv-card-bg`, `--pv-card-line`, `--pv-card-top-rule`, `--pv-card-shadow`, `--pv-menu-bg` |

The variables change the colours of the Paperwork name and logo in the header, not the words.

{: .note }
> Use the variables where you can. The class names inside the Viewer may change, so a rule written against one can stop working. The variables are the part meant to stay.

## Check it worked

- Open your Viewer, such as your portal's address with a template. The header, buttons and fonts show your look.
- Switch between the light and dark themes with the button in the header, and check both.
- Open the **Fill in** form, the **More** menu and the side panel. These use the same variables.
- Open the Viewer in a web page with an [embed](/paperwork.view/embedding.html). It is the same Viewer, so it shows the same look.

![A web page with the Viewer embedded, showing the portal's custom colours, fonts and buttons around a credit note](/assets/images/viewer/customize-embedded.png){: .pw-img }

## If nothing changes

- Check you chose **Save**, then reload the page. The browser may keep the earlier look until it is reloaded.
- Check the variables are inside `:root { }` or `:root.light { }`, and that every `{` has its `}`. A mistake can stop the rules after it from applying.
- If a colour looks wrong in only one theme, set it in both `:root` and `:root.light`.
- If a font does not show, use one that is on the visitor's device, or one your CSS loads.

## Next

- [Viewer options](/paperwork.view/options.html), to choose the theme, the toolbar and the side panel from a link or an embed.
- [Embed with HTML](/paperwork.view/embedding.html), to put the Viewer on a page.
