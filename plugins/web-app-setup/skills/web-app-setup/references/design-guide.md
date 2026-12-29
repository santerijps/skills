# Design guide

Aim: a first-time user knows what a view is for, and what to do next, within five seconds.
The usual failure is too much on the screen, so leave things out by default.

The numbers are defaults. A dense tool for daily expert use may need smaller spacing and more
per view than a casual phone app; decide which it is from discovery, and note any deviation in
the spec. The user's own wishes and existing brand win over this guide, but not over
accessibility.

## Before drawing a view

Write these down in `docs/spec.md` for each view:

- **Job**: "The user comes here to ___." One sentence, one job. If it needs an "and", consider
  two views.
- **Primary action**: the one thing most users do here, or "none" for a view that is only read.

## Restraint

- **One primary button per view.** Other actions are visually quieter; rare ones go in a menu.
- **Every element serves the view's job or an item in the spec.** Do not invent stats, activity
  feeds, settings, or search and filters for short lists.
- **No filler copy.** No taglines, no subtitles that repeat the title, no text explaining
  obvious controls. If a view needs instructions, simplify the view first.
- **Disclose progressively.** Show what most users need now; put advanced options one step away.
- **Do not hide what people need.** Navigation and the primary action stay visible. Icons get
  text labels unless universal (close, search); icon-only buttons need an accessible name.

**Removal pass**, after drawing each view: for every element ask "does the job still work
without this?" If yes, remove it. Keep whatever accessibility, orientation or feedback needs.

## Look

Start from the design tokens (`assets/tokens.css` in the skill, `src/tokens.css` in a
project). Do not use raw colours, sizes or spacing where a token exists.

- **Spacing**: less space within a group than between groups. When unsure, add space.
- **Grouping**: whitespace first, then a divider, then a card. No cards inside cards.
- **Type**: one family, four sizes, two weights. Body text at least 16px, in lines of about
  45–75 characters. Emphasise with size, weight or muted colour, one at a time.
- **Colour**: neutrals plus one accent, used only for interactive, selected or focused things.
  Red, amber and green mean status only, and never carry meaning alone.
- **Alignment**: left-align by default; right-align numbers in tables, with
  `font-variant-numeric: tabular-nums`.
- **Consistency**: one corner radius, one icon set; shadows only on things that float.
- **Width**: cap content width on desktop. Extra room is not a reason to add content.

## Behaviour

- **Open on the task**, not on a landing page, tour or sign-up, unless the spec needs one.
- **Defaults over settings.** Pick a good default and remember the user's last choice.
- **Empty states**: one line saying what goes here, and the button that adds it.
- **Undo over "Are you sure?"** Confirm only what cannot be reversed.
- **Respond to every action** within about 100 ms. Show a loading state only when the wait is
  noticeable, and keep the layout stable.
- **Forms**: one column, visible labels (a placeholder is not a label), only the fields needed,
  the right `type`, `inputmode` and `autocomplete`. Put errors beside the field, say how to fix
  them, and never lose input.
- **Button text names the result**: "Save recipe", not "Submit" or "OK".
- **Navigation**: show where the user is; the browser's back button works.

## Avoid: generic AI look

- Decorative gradients, glass effects and glows
- Emoji as icons
- A hero section inside a tool
- Rows of identical icon cards
- Pills and badges that carry no needed information
- Everything centred
- Entrance animations, and hover effects on things that cannot be clicked
