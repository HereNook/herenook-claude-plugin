# A look sheet: the Nook becomes their own website

The look settings choose colours, typefaces, corners and card edges. They cannot move anything, so a Nook with settings alone is still plainly a Nook: the same page in other colours. A **look sheet** is a stylesheet you write for one Nook. It can reshape every part of the page the owner's content sits in.

## The bar

**Someone who knows HereNook well should not be able to tell this page runs on it.** The footer says "Crafted with HereNook", and that is the only place it shows. The page should look as if a designer made it for this one business.

A page that only has new colours, a new typeface and a rearranged opening has not reached the bar. Hold your picture beside the settings-only picture: if the same skeleton shows through, keep going.

Every Nook with a design of its own gets a look sheet, unless it has a custom design from HereNook (its outline shows one; a custom design draws the page itself and ignores the sheet).

## What gives a Nook away

Deal with every one of these. They are what a visitor's eye reads as "a template".

1. **Every section is the same shape:** a small label, a heading, one line, then a row of boxes. Give each section its own layout (below). Drop the numbered label above each heading, or replace it with something that belongs to this business. And don't open every section the same way: a small label, a very large heading and one line, seven times over, is still a template. Let two or three open differently (a date set large, a heading against a photograph, a quiet one with no line).
2. **Everything sits in a card:** the same box, padding, corner and edge around every block. Take the box away and set the content on the page itself. Keep a box only where a box means something (a ticket, a price tag, a form).
3. **HereNook's small drawings:** the icon at the top of a card, the round coloured circles beside a phone number or an email, the drawn map lines, the chat bubble. Hide them or replace them with the business's own manner.
4. **A card's title that repeats its section's heading.** Show the words once.
5. **The opening:** a round badge, the name, a line, a button, all in a stack. Design an opening instead: a photograph from edge to edge with the name set on it, words beside a picture, or the name alone as large as the page allows.
6. **The top line:** HereNook's mark, the name, a round Share button. Make it this business's header: the name set as its own wordmark, the section links as its menu, the mark small and quiet at the far end, the Share button plain.
7. **Every button alike.** One strong style for the main thing to do. Everything else is a plain link, a line under a word (the contract lists the secondary buttons' names).
8. **The typeface pair** of the standard look, or of the last Nook you made. And every heading the same size: let one section shout and the next speak quietly.
9. **One rhythm from top to bottom.** Change it: a band of colour across the page, a dense section after an open one, a very large figure beside small print.

## Decide each section's layout from the trade

You looked at the best sites in this trade during research, and the builder chose one of your three directions (or brought a look of their own). That direction sets the opening, the main offer and the rhythm. For each section, decide how the best of those sites would show it, then do better. Write one line per section in your notes before any CSS. Patterns that work, to choose from and vary. **They are a menu, not a recipe: a different shape every time.** If the last Nook you made had wide rows that change sides, one dark band and one band in the action colour, this one must not. Say to yourself what the last page's shape was, then choose another:

- **Opening:** one photograph across the page with the name over its lower part; or words and picture side by side; or type only, on the business's colour.
- **Facts and figures:** one line across the page, each figure as tall as it will go, its label in small capitals beneath.
- **Services:** wide rows, picture and words changing sides; or a price list with a rule under each line; or tickets.
- **Their work:** a wall of photographs, the first one large, each name set on its picture.
- **Steps:** one row across a dark band, the numbers large; a single column on a phone.
- **A guided chat:** an invitation said large, its opening lines as a quotation, one button.
- **Booking:** the one band in the action colour, a very large heading, one button.
- **A document:** a single line to open, set large, with a rule under it.
- **Where and how to reach them:** the closing band, dark, the towns as a line of large type, the phone number and email as large links.
- **Products:** a few large items side by side, each picture as tall as the row allows, its name and price beside it. A Products card keeps its items inside a fold, so open the fold in the sheet (`:scope .hn-products-card .hn-more::details-content { display: contents; content-visibility: visible }`, with its summary and its preview hidden) and lay out `.hn-crafted-products`.
- **A menu:** a printed card. **Hours:** a strip. **Reviews:** a few of them as large quotations.

## Set these in the look settings first

The sheet is laid over the look settings and depends on them.

- **A page as wide as the window:** `width: "full"` in the look. Without it the page keeps to a 1,120 pixel column on a large screen, and no photograph or band can reach the edges.
- **The heading face, weight and case,** chosen for this design. A sheet can change them, but the pop-up windows and the other pages take them from the settings.
- **Corners, button shape and card edge to match your design.** Pop-up windows (booking times, a guided chat, a photo opened large) and the booking, sign-up, shop and article pages keep the settings look and never the sheet. A square, flat page over `round` corners and `pill` buttons shows its seam the moment a visitor opens one.
- **Colours** for the same reason: the page, text, action and band colours of your design.
- **A Spacious layout.** A sheet belongs to the layout it was written for.

## Before you write

1. **Look at the page the settings made, all of it:** `view_nook` with `part: "page"`, phone and desktop, then the rest with `start` if it is long. Know what is there before you change it. HereNook already lays some things out well on a wide page (services side by side, lists in columns); if you replace one of those, do it on purpose.
2. **Call `describe_look_sheets` once.** It returns the contract (every part of the page a sheet can style and the names inside each), the rules, and five starting sheets with their CSS (Van livery, Private office, Clear numbers, Paper bag and Monograph). Read one to learn how a sheet is put together. Never start from one: they are other businesses' pages.
3. **Plan from the names, not from the wish.** A sheet can only reshape what the contract names. For each layout you chose, find the names for that card. Where a card lacks the names for what you planned, the same content in another Nooklet often has them: a List in `cards` format makes a wall of projects, each with its photo, title and words, and a Gallery's captions sit in its "See all" fold. Changing the Nooklet is a content change, so say so to the builder first.

## How a sheet works

- The page is cut into **regions**: the backdrop behind the page, the top line, the cover (the opening), each section, and the Next card. Your rules apply inside each region and nothing you write can leave one. A region can only grow or shrink in height, so two sections can never overlap.
- In every rule, `:scope` is the region's own element. `:scope:is(.hn-page-identity)` is the opening itself, `:scope .hn-id-cover` its photo frame, `:scope:is(.hn-page-section)` a section.
- **Pick out one section by what it holds:** `:scope:is(.hn-page-section):has(.hn-booking-card)` is the section with the Booking card, and `:scope:has(.hn-list-facts) h2` is the heading of the section with the facts. Sections have no other names.
- Your rules beat HereNook's own styles and the look settings without a fight. One exception: a colour the owner set on a section or card needs `!important`.
- **To take a card's box away:** background, border, shadow, corner and padding, each with `!important`. Then lay the section out yourself: `:scope .hn-page-grid { display: block }` and your own grid on the section or the card.
- **Large headings:** add `overflow-wrap: normal`, or a long name can break in the middle of a word.
- **Sizes follow the page, not the window**. Use `cqw` and `@container hn-page (min-width: …)`. Never `vw`, `vh` or a width `@media` query: the Studio shows a phone page inside a wide window.
- **With the look's `width` set to `full`, the page is as wide as the window**. HereNook gives each part side room so its words keep to a column: `var(--hn-side)`. A section carries it as `padding-inline`, so its background already reaches the edges; `:scope:is(.hn-page-section) { padding-inline: 0 }` takes its content there too. Use the same variable for anything you set yourself, so the opening lines up with the sections under it. There, `cqw` follows the window; for a size that should follow the column use `calc(9 * var(--hn-look-cq))`.
- Read the look's own values where they fit: `var(--hn-paper)`, `var(--hn-ink)`, `var(--hn-accent)`, `var(--hn-display)`.

A sheet's first moves, from a builder's page: a quiet header, the opening as one photograph with the name on it, every card's box taken away, and the booking section as the one band of colour.

```css
:scope:is(.hn-page-topline) { display: flex; align-items: center; gap: 36px; padding: 26px var(--hn-side, 40px); border: 0; background: var(--hn-paper); box-shadow: none; }
:scope .hn-page-wordmark { margin-right: auto; font: 400 21px/1 Newsreader, Georgia, serif; text-transform: none; }
:scope .hn-page-header-note { display: none; }
:scope .hn-id-brand { order: 4; width: 26px; height: 26px; opacity: .5; }

:scope:is(.hn-page-identity) { position: relative; display: flex; align-items: flex-end; min-height: min(54cqw, 820px); padding: 0; margin: 0; background: #15171a; }
:scope .hn-id-cover { position: absolute; inset: 0; width: 100%; height: 100%; max-height: none; aspect-ratio: auto; margin: 0; border: 0; border-radius: 0; }
:scope .hn-id-cover img { width: 100%; height: 100%; object-fit: cover; border-radius: 0; }
:scope .hn-id-cover::after { content: ""; position: absolute; inset: 0; background: linear-gradient(180deg, #15171a00 30%, #15171af2); }
:scope .hn-id-body { position: relative; z-index: 1; display: block; width: 100%; padding: 0 var(--hn-side, 40px) 72px; text-align: left; color: #fff; }
:scope .hn-id-portrait { display: none; }
:scope:is(.hn-page-identity) h1 { color: #fff; font-size: clamp(52px, 9.4cqw, 152px); line-height: .9; text-align: left; overflow-wrap: normal; }

:scope:is(.hn-page-section) { padding-block: clamp(72px, 9cqw, 152px); margin: 0; border: 0; border-radius: 0 !important; }
:scope .hn-page-number { display: none; }
:scope .hn-page-grid { display: block; }
:scope .hn-page-card { background: none !important; border: 0 !important; box-shadow: none !important; border-radius: 0 !important; padding: 0 !important; }

:scope:is(.hn-page-section):has(.hn-booking-card) { display: grid; grid-template-columns: minmax(0, 1.5fr) minmax(0, 1fr); gap: 56px; align-items: end; background: var(--hn-accent) !important; color: #fff; }
:scope:has(.hn-booking-card) .hn-page-section-heading h2 { color: #fff; font-size: clamp(48px, 7.4cqw, 128px); line-height: .9; overflow-wrap: normal; }
:scope .hn-booking-card .hn-page-text-action { background: #fff; color: #15171a; border: 0; border-radius: 0; padding: 20px 34px; }

@container hn-page (max-width: 759px) {
  :scope:is(.hn-page-identity) { min-height: 132cqw; }
  :scope .hn-id-body { padding: 72px var(--hn-side, 20px) 40px; }
  :scope:is(.hn-page-section) { padding-block: 64px; }
  :scope:is(.hn-page-section):has(.hn-booking-card) { grid-template-columns: minmax(0, 1fr); gap: 32px; }
}
```

## What it cannot do

- **Bring in outside files.** A sheet can't bring in a picture, a typeface or another stylesheet from elsewhere; HereNook refuses a sheet that tries. Pictures belong on the page as the owner's photos (the cover, a section's photo, a Gallery, a List's pictures), not in the sheet. Typefaces are the ones in looks.md, by name, or the generic families.
- **Pin anything to the window**. `position: fixed` is refused. `sticky`, `absolute` and `relative` work inside a region.
- **Reach HereNook's own parts.** The footer with "Crafted with HereNook", the labels that mark sample content ("Example image", "Fictional example", the Sample Nook note), every pop-up window and the pages bar keep the look settings, and so does anything else `describe_look_sheets` lists as HereNook's.
- **Grow past its limits:** 32 KB, 400 rules. A full redesign is usually 100 to 200 rules.

When `set_look_sheet` refuses a sheet it names each line and the reason. Fix those lines and send the whole sheet again.

## Keep the owner's page true

- A sheet changes how the page looks, never what it says. Don't hide a price, a time, a term of an offer, a way to get in touch or a button a visitor needs. Hiding a small drawing, a label or a title that says the same thing twice is design; hiding a fact is not.
- Words you add with `content` are decoration (a number, a label such as "Menu", a mark). Facts about the business belong in the Nooklets, where the owner can see and change them.
- Every button and link must still be easy to tap on a phone, and every word must read: 4.5 to 1 or better.

## Write it, look, fix

A full redesign is built in passes. Each pass sends the whole sheet so far with `set_look_sheet`, then looks.

1. **Pass one, the frame:** the top line, the opening, and the base for every section (its spacing, its heading, the cards' boxes taken away, the small drawings hidden). After this pass the page should already not look like a Nook.
2. **Pass two, each section's own layout,** from your plan.
3. **Pass three, the phone.** Phone first in your checking, always: most visitors are on one. Inside `@container hn-page (max-width: 759px)`, every grid becomes one column, the type steps down, nothing overlaps and nothing scrolls sideways.
4. **Then fix what the pictures show.** After each pass read the advice `set_look_sheet` returns (words that read faintly, text cut off, a part with no height, the page scrolling sideways) and treat each line as a fault. Then look, and spend your looks with care, because an account has only so many an hour: after a pass, the first screen at both widths and the sections that pass changed, each by `sectionId`; the whole page (`part: "page"`, then `start` for the rest) once all three passes are in, and once more when you think you are done. Check:
   - nothing overlaps, nothing is cut off, nothing scrolls sideways;
   - no stray shapes: a photograph can carry a small round button that opens it large, and a card can carry an icon. Each is either styled on purpose or hidden, never left as a blank dot;
   - every sentence is at least 16px on both widths, and nothing a visitor must read is under 12px;
   - every card still shows all of its content and its buttons;
   - each section is at least as good as it was before the sheet. If one got worse, take out the rule that did it;
   - the footer and its credit sit comfortably under the last section;
   - go down the list in "What gives a Nook away". Anything still there is the next thing to fix.
5. **Stop after six rounds** of looking. Show the builder what you have and say in a line what you would still change.
6. Tell the builder in two or three lines what their page now does ("your name sits across a photograph of the Hillcrest house, your three kinds of work are wide rows with the price under each, and booking a site visit is the one orange band"), then preview and publish on a clear yes. Visitors see the sheet only once the draft is published.

`view_nook` shows six phone screens and three desktop screens at a time; `start` shows the rest of a long page, and a sheet reaches the bottom of the page too. It cannot open a pop-up window. If it can't take pictures at all, say plainly that the layout hasn't been checked by eye, and keep the sheet to the frame.

## Changing or removing one

- `get_nook`'s outline says whether a Nook has a look sheet. `get_look_sheet` returns its CSS, whether visitors see it, and any advice. Change it by sending the whole new sheet with `set_look_sheet`.
- **Switch it off and keep it:** `set_look_sheet` with `on: false`. Visitors see the look settings within about a minute, without a publish. `on: true` brings it back.
- **Remove it:** `set_look_sheet` with `css: null`.
- If its state says HereNook holds it, or that it is no longer accepted after an update, visitors are seeing the look settings. Rewrite the sheet against what `describe_look_sheets` returns now.
- A change to the Nook's content can upset a sheet (a new card, a longer name). After adding or removing a Nooklet on a Nook with a sheet, look with `view_nook` before you publish.
