# Layout direction

Working direction, grilled 2026-10-14. One layout for the marketing site.  
Current phase and next job: [docs/NOW.md](../docs/NOW.md).

## Freshness

The built site has to feel new and exciting beside the current public site. Do not open or study that site for visual reference until Tim brings it in. The energy comes from display type, documentary photography, white space, and this sequence.

Decoration is photography, type, and the color fields in `design/tokens/colors.md`.

## Page shell

A white header holds the school mark and name, primary navigation, and a phone link. On a narrow screen the phone becomes a Call button and the navigation moves into the menu. Content sits in a `72rem` column.

The header does not carry a trial button. The `$40 / 2 weeks` offer lives in the homepage trial section and on the start form. Member sign-in stays in the footer markup and is hidden until the family portal is ready.

Documentary photographs sit in the page content. They do not sit inside the title band.

## Homepage regions

1. Hero. Full-body photo, navy text column, bottom wave into the quotes gray. The photo fills the column so the wave covers its bottom edge.
2. From the community. Four quotes on the darker gray, then a wave into the programs field.
3. Programs. Three equal white cards.
4. Local facts. Address and hours on a navy band, with directions and the full schedule.
5. Trial offer. `$40 / 2 weeks`, including uniform and belt.
6. Footer.

Master Kim is not on the homepage. His portrait and credentials are on Instructors.

## Inner pages

Every page other than the homepage opens with a plain navy title band across the full width. The title uses the display type. The same wave used between homepage sections closes the band and reveals the page ground. The band does not include a photograph. Photos, when a page has them, live in the content below.

Schedule, Programs, About, Instructors, Birthday Parties, Contact, and the start form all use this band.

Where a page has one photograph or the contact map, the words sit on the left and the image on the right from the medium viewport up. Below that width the image comes first. About, the three program pages, Instructors, Birthday Parties, Schedule, Privacy, the start forms, member sign-in, the 404 page, and Contact use this arrangement.

**Program detail pages** (Kids, Tiny Tigers, Adults & Families) then continue in one reading column, with `Reserve a class` and a link to the schedule.

**Programs hub** opens with a short introduction across the content width. That block has no photograph, so it does not keep an empty image column. Below it, the page reuses the homepage’s three program cards (photo, title, blurb, “View program”) in a catalog layout, with a trial signal button below the grid. The hub blurbs are a little longer than the homepage cards.

**Schedule** opens with hours beside a close-up of colored belts, then the weekly class table (horizontal scroll on narrow viewports), plus class-level notes and gear.

**Birthday parties** open with the offer beside a close-up of a board break. The stock collage is not used. No face is in the frame.

**Contact** is address, phone, email, Facebook, a static map image, and directions / request buttons. The details sit left of the map from the medium viewport up. The map comes first when the page stacks.

**Start form** is the title band, intro copy, and the lead form beside a photograph. Trial is `/start/`, information is `/start/info/`, and birthday parties are `/start/birthday/`. The site is static, so those are separate pages rather than a query string.

**Privacy** opens with the collection notice beside a close-up of a gold uniform and a parent’s hands. The rest of the policy stays in one reading column.

**Member sign-in** places the coming-soon panel beside a close-up of a white uniform at the door. **Page not found** uses the same arrangement, with a close-up of a uniform and belt, and links back to Home and Start here. Generated photographs on these pages are tight crops with no faces. Where a master appears, the uniform is the gold dobok with a black collar, black pants, and a black belt.

**Instructors** is one page: Master Kim’s name and credential list beside his portrait, then a request button. The foundation mark stays in the footer. The portrait sits on the right from the medium viewport up and comes first when the page stacks.

Narrative inner pages (About and program detail pages) use the signal button for the primary action on that page (trial reserve, party reserve, or request information as appropriate).

## Viewports

- **Narrow:** one column, a menu panel, and the phone as a Call button. Footer contact sits above the school lockup, with the phone and Facebook beside the address and email.
- **Medium:** some sections become two columns. The menu panel remains.
- **Wide:** full navigation. The homepage hero is two columns. Footer contact is right-aligned.
