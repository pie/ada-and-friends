---
name: standards-accessibility
description: PIE's visual accessibility and interface standards. P32 to P39 (WCAG 2.2 AA): contrast, colour, text size, reflow, focus, target size, motion, images of text. P50 to P61: forms, states, interactions, loading. Preloaded into Bob and Claudia; load it before designing or reviewing a design. Other P rules: ada:standards; a project's S rules: its .claude/team/STANDARDS.md.
user-invocable: false
---

# PIE standards: accessibility and interface

P32 to P39 are what a page must do so that people with low vision, colour blindness, tremor or
motion sensitivity can use it. The bar is **WCAG 2.2 level AA**, because that's what UK
accessibility law and public-sector clients expect, and what an audit will test against.

P50 to P61 are about how forms, states, interactions and loading behave: what stops a customer
losing what they typed, placing an order twice, or reaching a screen with no way on. The
numbering and citing are the same as in `ada:standards`.

- **Severity:** a WCAG AA failure is "Must fix". Each WCAG criterion is named in brackets on the
  rule or the bullet it covers, and each part that goes further than WCAG is marked **PIE**. In
  P32 to P39 the **PIE** extras are "Should fix". From P50 on, a **PIE** extra is "Must fix" when
  it is broken outright and "Should fix" when it is a judgement call.
- **A design applies P32 to P39 and the States rules (P55 to P57) too.** Colours, sizes and
  states are chosen in the design, not added later in the code. A design that fails one of them
  is sent back before anything is built.
- **Every state is checked:** default, hover, focus, active, visited, error, selected, and on
  each background the component is used on. Disabled controls and logos are exempt from
  contrast.
- **How to measure:** work out the contrast ratio from the actual colours (the CSS, `theme.json`
  or the design's tokens), not by eye. In a browser, use the DevTools contrast checker or a
  script that reads the computed colours. When the project's palette has been checked, list the
  pairs that pass in `.claude/team/STANDARDS.md`, so later reviews don't have to measure again.

## Contrast

**P32. Text contrast is at least 4.5:1, or 3:1 for large text** (WCAG 1.4.3). Large text means
at least 24px, or at least 18.66px when bold. This covers body text, links, buttons, labels,
placeholder text that carries meaning, error messages, and text inside images or video.

- Text over a photo or gradient is measured against its **lightest (or darkest) part**, not the
  average. To pass, add an overlay or a solid panel behind the text, or move the text off the
  image.
- Brand colours that fail as text can still be used for borders, backgrounds and decoration.
  Pick a darker shade for text and record it as a token.

**P33. Controls, icons and focus rings have at least 3:1 contrast** (WCAG 1.4.11, 2.4.7, 2.4.11).
Whatever someone needs to see to use the control must reach 3:1 against what's next to it:
an input's border, a checkbox, a toggle's state, a meaningful icon, a chart's lines and
segments.

- **Focus is always visible.** Never set `outline: none` or `outline: 0` without putting an
  indicator of at least 3:1 in its place. Use `:focus-visible`.
- **Focus is never hidden.** A sticky header, cookie banner or chat widget must not cover the
  focused element. Use `scroll-padding-top` to keep the header clear.

## Colour

**P34. Colour is never the only signal** (WCAG 1.4.1). Whatever a colour tells you has to be
shown some other way as well.

- **Links in body text are underlined.** Links in navigation, buttons and cards don't need an
  underline, because where they sit already shows they're links.
- **Errors and required fields** say so in words or with an icon, not just a red border.
- **Charts and status badges** use labels, patterns or shapes as well as colour.
- **The selected or current item** (a tab, page or filter) is marked by more than its colour:
  weight, an underline, a border, or `aria-current`.

## Text and layout

**P35. Text resizes and respaces without breaking** (WCAG 1.4.4, 1.4.12).

- Font sizes are set in `rem` (or `clamp()` with a `rem` in it), so a reader's browser setting
  and zoom take effect. Never `px` alone for type.
- At 200% zoom, nothing is cut off or overlaps. Containers that hold text have no fixed height;
  use `min-height`.
- Text still fits when a reader overrides the spacing to: line height 1.5, paragraph spacing 2×
  the font size, letter spacing 0.12em, word spacing 0.16em.
- The viewport meta tag never has `maximum-scale=1` or `user-scalable=no`.
- **PIE:** body text is at least 16px (`1rem`), and no text is smaller than 14px (`0.875rem`),
  legal small print included. Body text has a line height of at least 1.5, and lines are at
  most about 80 characters long. WCAG sets no minimum font size; this is PIE's floor.

**P36. Pages reflow to 320px wide** (WCAG 1.4.10, 1.3.4). At 320 CSS pixels (a 1280px screen at
400% zoom) the content fits in one column with no horizontal scroll. Data tables, maps and
diagrams are exempt, but a table scrolls inside its own container, not the page. Don't lock the
page to portrait or landscape.

**P37. Targets are at least 24×24px** (WCAG 2.5.8). Any button, link or control that isn't a
link inside a sentence is at least 24×24 CSS pixels, or has enough space around it that a
24px circle centred on it doesn't touch another target.

- **PIE:** the main touch controls (menu toggle, add to basket, form submit, quantity steppers,
  carousel arrows) are at least 44×44px on mobile.

## Movement and things that appear

**P38. Movement can be stopped, and pop-ups behave** (WCAG 2.2.2, 2.3.1, 1.4.13).

- Anything that moves, scrolls or updates by itself for more than 5 seconds (carousels, tickers,
  background video) has a visible pause control. Nothing flashes more than three times a
  second.
- Content that appears on hover or focus (tooltips, mega-menus) stays up while the pointer moves
  onto it, stays until the reader moves away, and closes with Esc.
- **PIE:** under `prefers-reduced-motion: reduce`, parallax, auto-playing carousels and large
  transitions are turned off, and animations shrink to a fade.

## Images

**P39. Text is real text, not part of an image** (WCAG 1.4.5, 1.1.1). Headings, offers, prices
and buttons are HTML text styled with CSS, so they resize, reflow and can be translated. Logos
are the only exception. Every meaningful image has alt text that says what it shows or does.
Decorative images have empty alt text (`alt=""`) or are set as CSS backgrounds.

## Forms

Checkout, account, registration and contact forms are where these matter most.

**P50. Every field has a label and the right type.**

- Each field has a visible `<label>` tied to it, with `for` and `id` or by wrapping the field
  inside the label (WCAG 1.3.1, 3.3.2), so a screen reader reads it out with the field and a tap
  on the label puts the cursor in the field. A placeholder is not a label: it disappears as soon
  as someone types.
- `autocomplete` names what the field holds (WCAG 1.3.5), so the browser fills it in:
  `autocomplete="email"`, `autocomplete="tel"`, `autocomplete="postal-code"`,
  `autocomplete="cc-number"`.
- **PIE:** `type` and `inputmode` match it too, so a phone shows the right keyboard:
  `type="email"`, `type="tel"`, `inputmode="numeric"` for a card number.
- WooCommerce core's own forms (checkout, account, registration) are not flagged under P50:
  their markup is core's, and a project doesn't patch it. A custom form, or one that replaces
  core's, follows P50.

Why: a field without a label leaves a screen reader user guessing what goes in it, and a field
with the wrong type or no `autocomplete` makes people on a phone type by hand, on the wrong
keyboard, what the browser could have filled in.

**P51. Fields take what people type or paste.**

- Paste is never blocked in a password field (WCAG 3.3.8). **PIE:** nor in a confirm-email field.
  People paste from password managers and from their own notes, so blocking it makes them type
  a long password or an email address by hand, and mistype it.
- **PIE:** leading and trailing spaces are trimmed before the value is checked and saved, so an
  email pasted with a space after it isn't rejected. A password is kept exactly as typed.

**P52. Errors are shown beside the field, and focus moves to them.** This follows the GOV.UK
Design System's error pattern.

- Each field in error is identified and the error is described in text (WCAG 3.3.1). The
  message says how to put it right ("Enter a postcode, like SW1A 1AA"), not just that it's wrong
  (WCAG 3.3.3).
- **PIE:** each message sits next to its field, is tied to it with `aria-describedby`, and the
  field has `aria-invalid="true"`.
- **PIE:** on submit, focus moves to the error summary when there is one: a box at the top of
  the form that links to each field in error. Without a summary, focus moves to the first field
  in error.
- **PIE:** what the person typed is kept. A failed submit never empties the form.
- WooCommerce core's own forms (classic checkout shows its notices at the top of the page) are
  not flagged under P52: their behaviour is core's, and a project doesn't patch it. A custom
  form, or one that replaces core's, follows P52.

Why: an error shown only away from its field leaves people hunting for what went wrong, and a
screen reader may never read it out.

**P53. A form is sent once** (**PIE**).

- Submit is not disabled before it is pressed. Pressing it shows what's missing (P52); a greyed
  button doesn't say why.
- Once pressed, it is disabled and shows progress (P58) until the response comes back, so an
  order can't be placed or a payment taken twice. If the request fails, it is enabled again and
  the error is shown.
- WooCommerce's own checkout blocks its form while it is processing. A custom form, or a
  checkout button that replaces the core one, has to do the same, because the core blocking
  doesn't reach it.

**P54. Unsaved changes aren't lost without a warning** (**PIE**). Leaving a page with a changed
form (account details, an address, a message half-written in a contact form) asks first, with
the browser's `beforeunload` prompt. There is no prompt on a form nobody has changed, and none
once the form is submitted: the handler is removed on submit, because `beforeunload` fires as the
page starts to leave, before anyone knows whether the submit worked. Checkout never prompts,
including on the redirect to a payment gateway, because a prompt there stands between the
customer and paying. WooCommerce core's own account and address forms, which don't prompt, are
not flagged under P54; a custom form, or one that replaces core's, follows P54. Why: a swipe back
or a stray click can throw away minutes of typing, and few people type it all again.

## States

**P55. Every state is designed** (**PIE**). Each screen and component has a design for:

- **Empty:** no orders yet, an empty basket, a search with no results.
- **Error:** the request failed, the item has sold out, the page doesn't exist.
- **Very long content:** a long name, product title or address, a basket with many items. Long
  text wraps, or is truncated with the full text still reachable. Nothing overflows its box.

Why: a state left out of the design is made up in the code, or not handled at all, and empty
lists and long names are where layouts break.

**P56. Empty and error screens have a next step or a way to recover** (**PIE**). An empty or
error screen says what happened and offers a way on or back: an empty basket links to the shop, a
failed payment returns to checkout with the basket intact, a missing page offers search and the
home page. No dead ends. Why: a screen with nowhere to go leaves people to find their own way
out, and many leave the site instead.

**P57. Money and dates are formatted for the locale** (**PIE**). Prices go through the
platform's formatter (`wc_price()` in WooCommerce) and dates through `wp_date()`, so the currency
symbol, separators and date order follow the site's settings. In JavaScript, use
`Intl.NumberFormat` and `Intl.DateTimeFormat`, or take the formatted value from the server (P5).
Never build a currency symbol or a date order by hand.

## Interactions

**P58. A busy button says so and keeps its label** (**PIE**). While it works, a button shows
progress (a spinner) beside its label. The label stays, and the button keeps its width, so
nothing jumps.

**P59. Destructive actions are confirmed or can be undone.** Removing, cancelling and deleting
are confirmed first, or can be undone afterwards ("Item removed. Undo").

- For orders, payments and account data, this is WCAG 3.3.4: cancelling an order or a
  subscription, deleting a saved card, an address or the account.
- **PIE:** everything else too, such as removing an item from the basket.

Why: a mis-tap on a small screen is easy, and a cancelled subscription or a deleted address
can't always be put back by hand.

**P60. Filters, tabs and pagination live in the URL** (**PIE**). A chosen filter, sort order, tab
or page is in the URL (a query argument, a path or a hash), so the view can be shared and
bookmarked, and Back returns to the previous one. When JavaScript changes the view without a
page load, it updates the URL with `history.pushState()` or `history.replaceState()` and restores
the view on `popstate`. `replaceState()` often suits tabs, so each click doesn't add a step to
Back.

## Loading

**P61. Images and fonts don't shift or hold up the page** (**PIE**).

- Every image has explicit `width` and `height` attributes, or a CSS `aspect-ratio`, so the page
  doesn't jump as it loads. `wp_get_attachment_image()` adds them (P6).
- Images below the fold have `loading="lazy"`. The first image in view (a hero, the main product
  photo) never does. Why: the browser holds back a lazy image until it has laid out the page, so
  lazy-loading the first one delays the main thing people came to see.
- The main web fonts (the body font and the heading font) are preloaded with
  `<link rel="preload" as="font" crossorigin>`. Why: without it the browser finds a font only
  once it has read the CSS, and the text appears late or swaps font as it loads. This is for font
  files the project serves itself; a font from another host, such as Google Fonts, has a file URL
  that can change, so it isn't preloaded by hand.
