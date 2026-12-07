---
name: deep-unslop
description: Use when writing or editing prose, or building decks and marketing websites, to remove AI-sounding text and AI-looking design. Includes our running list of recurring mistakes.
---

# Deep Unslop

Strips the AI sound from text and the AI look from decks and marketing websites. Out of scope: SaaS web apps and dashboards. When a new mistake slips through, add it to Part 3.

## Process
1. Draft.
2. Audit against the rules below and list every break.
3. Fix by restructuring the sentence or layout, not by swapping a word.
4. Before sending: search for U+2014, check that sentence and paragraph openers differ, confirm no idea appears twice, and confirm facts and numbers are unchanged. For a website, finish Part 4 first.

## Part 1: Content

### Punctuation and rhythm
- Zero em dashes (U+2014). Rebuild with a period, comma, colon or parentheses.
- Replace inversion pairs ("It isn't X. It's Y.", "Not X, but Y") with one sentence stating Y.
- Paragraphs of four or more sentences: at least one under 8 words and one over 20.
- Mix paragraph lengths, from one-liners to six sentences. Never three similar paragraphs in a row.
- Consecutive sentences open with different words (subject, time or place phrase, dependent clause, verb).
- Mix simple, compound and complex clauses. Front a dependent clause in some sentences and end on one in others.
- If three sentences in a row run subject-verb-object, move a clause or the object forward in one.
- Use the real number of items: two, four or one, not a reflexive three.

### Voice and tense
- Active by default. Passive only when the actor is unknown or beside the point.
- Tense follows content: present for general claims, past for events, future for plans.

### Words
- Use the fewest words that keep the meaning. Cut pairs like "each and every" and "end result".
- Vary linking words. Drop Moreover, Furthermore, Additionally. Use and, but, so, still, then, or nothing.
- Plain over academic: use, show, help, start, need.
- Replace inflated verbs: leverage, utilize, facilitate, showcase, underscore, foster, harness, delve, elevate, streamline.
- Replace stock phrases and stacked phrasal verbs (game changer, at the end of the day, dive into, tap into, lean into, unlock the power of, in today's fast-paced world) with one specific verb or a concrete detail.
- Banned: tapestry, landscape, realm, testament, pivotal, crucial, seamless, robust, vibrant, journey.

### Structure
- Each idea appears once. Never explain a point and then restate it in the next sentence.
- End sections on their last content. No "In short", "Overall" or "To summarize".
- A closing conclusion only if the piece runs past one page, two sentences at most.
- Open with the point. No "Great question", no "I hope this finds you well", no closing offer unless a real next step exists.
- Prefer a number, name or example to a general claim.

### Sounding like a person
- First-person text: include one or two judgments ("I'd pick the second").
- Informal text (blog, email, social) with no defined terms: name the same thing two ways ("the tool", then "the app") and allow an occasional fragment.
- Legal, spec or defined-term text: keep terms fixed and skip those irregularities.

## Part 2: Design (decks and marketing sites)

Hard rules first, then audit, direction and passes.

### Hard rules (always apply)
- No pills anywhere: badges, tags, chips, buttons, toggles, status labels. Use plain text or a rectangle with a small radius.
- Flat colors. No gradients unless the brief or the brand direction names one.
- No eyebrow headings (the small label above a heading). Each section opens with its heading.
- No borders on cards. Separate with spacing or a surface tint. Borders appear only on form fields and on dividers between dense rows.
- No one-sided borders (left, top or bottom accent bars) on cards, callouts or quotes.
- Two or three font sizes for the whole page or deck. Build hierarchy with weight and color.

### Audit: slop signs
Check the hard rules first, then list each of these with its location before changing anything.
- Color: glows, gradient text, neon on dark, purple or indigo-to-blue anything.
- Type: one default sans (Inter, Roboto, Arial, system) everywhere, all-caps shouting.
- Icons: emoji as icons, one outline icon in a rounded square on every card.
- Layout: centered hero over a gradient blob, three equal cards, logo strip, CTA band, everything centered.
- Spacing: uneven padding, arbitrary gaps, the same gap everywhere so groups do not read as groups, a heading sitting as far from its own content as from the section above.
- Copy: shouty headlines, superlatives, anything that breaks Part 1.
- Imagery: stock people, abstract 3D blobs, generic dashboard mockups.
- Motion: everything fades up on scroll.
- Decks: title plus five bullets on every slide, topic titles ("Overview"), clip art, decorative gradients, drifting alignment.

### Direction
Write down, from the actual product: character (three adjectives that rule other directions out), world (real objects and materials), one accent moment, and one signature detail a competitor would not have. State why the brand exists and its core metaphor. Pick the aesthetic on purpose.

### Passes, in order
1. Spacing: one 4 or 8 scale, consistent gutters. Group by proximity: the gap between groups or sections is clearly larger than the gap between items inside one group, at every level (items, then groups, then sections). Go up at least one step on the scale per level, and keep a heading closer to the content it labels than to what comes before it.
2. Color: flat base, text, one sparing accent. Check contrast.
3. Icons: one set, one weight, only where they carry meaning.
4. Copy: apply Part 1. Headlines state a claim. Buttons name the action.
5. Type: two families at most, two or three sizes in total, hierarchy by weight and color, sentence case.
6. Layout: vary section structure, left-align by default, break the grid once on purpose.
7. Details: radii and shadows from one small system, with the hard rules above holding.
8. Visuals: the real product, real photos or purpose-made illustration. Ask before paid image generation.
9. Motion: only where it explains something, one easing, short durations.

If the audit finds fewer than three signs, say so and limit changes to small refinements.

### Decks
- One idea per slide. The title is a full-sentence claim.
- Under 30 words of body. Use a chart, image or one big number for the rest.
- One template: same margins, title position and alignment.
- Type stays at two or three sizes: title, body, and at most one caption size.

## Part 3: Our recurring mistakes

Format: pattern, then fix.

- **Em dashes.** Fix: none, rebuild the sentence.
- **Short inversion sentences** ("It's not X. It's Y."). Fix: state Y directly.
- **Pills, default gradients, eyebrow headings, card borders, one-sided card borders, too many font sizes.** Fix: the Part 2 hard rules.

## Part 4: Pre-launch checklist (marketing sites)

Looking finished is not launch-ready. Go in order and tick each box, or note why it was skipped. The agent fixes most items from one prompt, but a person must verify the result. Responsiveness rarely passes on the first try.

### Responsive
- [ ] Desktop, tablet and mobile presets, then the local URL in a real browser and on a phone (serve on a local IP).
- [ ] No horizontal scroll on any page, including signup and login.
- [ ] No squished or distorted graphics. Mobile menu and its CTA aligned.

### Links and forms
- [ ] Every nav, footer, anchor and CTA link lands where its label says.
- [ ] Toggles and accordions work.
- [ ] Required fields error and block submit, optional ones do not, and error and focus states show one border.
- [ ] A valid submission reaches a real backend. Confirm where it goes.
- [ ] Run a web design guidelines audit skill once (Vercel publishes one) and fix its findings.

### Content
- [ ] No placeholder copy, images, logos or lorem ipsum. Example customer logos replaced or removed.
- [ ] Verify every claim, contact detail, date and price yourself.
- [ ] Part 1 and Part 2 audits run on the final copy and design.

### SEO
- [ ] Run an SEO audit skill, or prompt "audit this site's SEO and fix all issues", and re-run it after the fixes.
- [ ] Unique title and meta description per page, one h1 with headings in order, structured data, sitemap, robots file.

### Performance
- [ ] Measure first (Lighthouse, core web vitals) and name the biggest bottlenecks.
- [ ] Optimize images, video, fonts and scripts. Rank fixes by real-user impact, keep the design unchanged, favor core web vitals over a Lighthouse score.

### Privacy
- [ ] List every cookie, tracker, pixel and embed.
- [ ] If there is non-essential tracking, add a consent banner that loads first and blocks it until accepted. Test reject, accept and mobile.
- [ ] Privacy policy linked in the footer.

### Deploy and verify live
- [ ] Host (Vercel, Netlify and Cloudflare have free tiers): free subdomain first, custom domain for launch.
- [ ] Live site matches local. Designed 404 page. Favicon set and tab title names the brand and what it does. Analytics (GA4) receiving data.
- [ ] On a phone and on cellular, every link and major interaction works (iOS and Android if possible).
- [ ] No test data, no console errors, footer, legal and contact links work, every form retested.
- [ ] Read the live copy once more for leftover placeholders and awkward wording. Redeploy and recheck after any change.
