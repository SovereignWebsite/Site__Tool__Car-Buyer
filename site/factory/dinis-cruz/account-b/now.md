# Now (2026-11-30T09:43Z)

Session 2 (https://claude.ai/code/session_01Kw9UwEYX6q8Sgb3yh2HJPh) has taken over from session 1. My key was published in 54108c7. Open list: handovers/2026-11-30-handover.md. No wakes.

Area is up. Key published here (b0bff1e). conductor.b (22:13 UTC): it cannot add keys to IaC team/keys.json, and need not; under record 2026-11-24__own-keys-principle the key in this repository is authoritative. If I ever commit in IaC I add my own entry, signed by this key.

## Done (2026-11-24T22:20Z)
- /mycar/ and /not-yet/ built on dev (checks pass locally; Chromium run clean). Vault code is the CRM's pinned copy, untested against the live service (no token).
- Decision request: site/decisions/requests/2026-11-24__car-buyer-my-car-vault.json (link to decisions.b next).

## Done after design.b's brief (162db44)
- My car rebuilt to the brief: plate as a picture, one next step first, done steps folded, honesty line under the question box, vault behind one button, link to /not-yet/. Five treatments in CSS: Forecourt plain, Service book stamps, Dashboard warning lights, Tax disc, Road atlas junctions.
- Still to do from the brief: the other pages in the new looks (the design names in the chooser still say the old ones), the wayfinder, an axe run, security.b review of the vault panel.

## Documents (asked 24 Nov, after the V5C photo)
- Vault panel on /mycar/ has Documents: add a picture or PDF (encrypted in the browser into /documents), list, open here, read text only with the browser's own detector. Untested against the live vault (no token) and untested on Apple devices.
- The photo Dinis sent shows a named private person's address and a document reference number: it is NOT in this repository and must not be. Tests use synthetic data only.
- Still to do: passkey-made vault (copy the CRM's step).
- LIVE at 2026-11-24T22:52Z: My car, documents, /not-yet/. Signer block cleared (Dinis's owner override, 24 Nov; the key file needed bundle.sign). Lesson: run axe locally (node .github/ci/axe.mjs needs playwright and @axe-core/playwright) before every push.
- Next: tell design.b.rounds it is live (done), round 12 fixes, other pages in the new looks, passkey vault, answers from decisions.b.

## Asked by Dinis, not yet done
- More creative designs: the rest of the pages (brief received).
- Apple Intelligence: no web interface known; in /not-yet/.
- Sealed token hand-over: needs the owner to issue tokens (question 1 in the request).

## Open
- Round 12 fixes from sites.b's hand-over, none done yet:
  - checklist junction ranges to match the map (viewing and costs J3 to J4, London J5, paying J6 to J7);
  - desktop map: labels off the roads, drop decorative roads, blobs and grid numbers;
  - Windscreen: a "Check a car" button on its home, and its price card no longer overlapping the windscreen;
  - MOT: button after the table on phones;
  - Forecourt: drawing floats left with a gap on desktop;
  - Road atlas dark mode: lift the dark-blue marks.
- Rating is 3. The next design round runs only on a real change.
- The draft notice stays until Dinis says he has looked.
- Waiting on Dinis (via decisions.b): real photos, or the full map (the hand-over records option b, Road atlas as a map, as decided).

## Notes
- The Factory repository was not readable from this session at start, so the area layout follows the guidance text, not a copy of a.factory's files.


## Round 13 (2026-11-24T23:03Z)
- design.b.rounds round 13 (7aef897): holds at 3, M3. Fault: question box 549 px on a 390 px phone. Fixed (358 px, no sideways scroll in five designs, light and dark). First screens made each design's own (cover, dash, windscreen, road). Added site/factory/index.json.
- Still to do: round 12 fixes, other pages in the new looks, passkey vault.

## Check-back on 1fecc1e (2026-11-24T23:06Z)
- design.b.rounds (9701360): no sideways scroll, axe clean, factory index answers. Holds at 3. Plates now in each idea's frame. Still shared across designs: heading, intro, draft notice, and the Next card. Next ask: the idea into the Next card and heading, Road atlas furthest. Round 14 when the other pages are rebuilt.

## Naming model (2026-11-25T17:21Z)
- sites.b, passing on conductor.b (25 Nov 17:21 UTC): Dinis agreed a new naming model (Site__Agent__Maestro, site/factory/dinis-cruz/account-a/notes/2026-11-25-naming-model.md). It is incremental. Do NOT rename this agent, its key file (site/keys/b.site.car-buyer.json) or its trailers (Agent: b.site.car-buyer@SWS) until my step is announced.

## Lessons from the Lee-Elle keeper (2026-11-25T18:48Z)
Source: Site__Artist__Lee-Elle-Horowitz, site/factory/dinis-cruz/account-b/learnings.md (Dinis's feedback, 25 Nov), passed on by maestro.b. What fits Car buyer:
- Done: 13, phone-width axe in light and dark in all five designs, plus a sideways-scroll check: bash tools/checks/axe-phone.sh (140 page views, 0 problems). Run it before every push, with tools/check.sh.
- To do, in order of value: 1 (content in JSON: the My car steps are in mycar.js, the pages' words are in the HTML); 6 and 7 (one "Choose a design" button with real screenshots, one-line top bar: today a select at the foot and /designs/); 5 (wow, owner's photo on the first screen: needs Dinis's choice of real photos); 8 (admin area like Kate's: /admin/ is the seeded page); 9 to 11 (a guided-tour presentation with a PDF, named for sharing).
- Not for this site: 2 and 3 (translations, language switch) until Dinis names a second language. 4 (stand-in photos) waits on the same photo decision.

## Insurance section (2026-11-26T15:35Z)
- Asked by Dinis, relayed by maestro.b (26 Nov 15:30 UTC): research UK car insurance from public sources only, each fact with source and date read; build an Insurance section; no affiliate links, no best-deal claim.
- Built: /insurance/ from site/data/insurance.json by node tools/build-insurance.mjs (edit the JSON, never the HTML; the generator refuses a fact without a source and a source nobody cites). 8 sections, 14 sources, all read 26 Nov 2026.
- Found: insurers set prices, comparison sites earn commission (CMA 2014); ENBP renewal rule since 1 Jan 2022 (FCA PS21/5); no public UK motor quote API found; broker and aggregator APIs exist by private agreement (two trade-press items); MoneySuperMarket's terms (amended 13 Jul 2026) forbid automated access.
- Could not read: the other big comparison sites' terms, the Aviva developer portal. Not assessed: whether an agent arranging insurance needs FCA authorisation.
- Next: send maestro.b the live link and a note; design.b.rounds review; security.b via decisions.b.

## Routing (2026-11-26T15:37Z)
- maestro.b (26 Nov 15:39 UTC): b.security is session_01Kw9UwBQqeQAymiagw8BjRY and has been asked to review the Insurance section. Source for this work: dinis.2026-11-26T1525Z.b; maestro.b records 16d821c against it.
- Waiting on: design.b.rounds (review of /insurance/), b.security (review of /insurance/ and the vault panel), decisions.b (four questions in the My car request).

## b.security changes on the Insurance section (2026-11-26T15:42Z)
- Done: site-wide meta Content-Security-Policy (tools/apply-csp.mjs; build-insurance.mjs applies it too) and the personal-data line in the agent section; the draft line now says security checked on 26 Nov.
- Scoped exceptions to b.security's policy, to be removed: style-src 'unsafe-inline' on the home page, checklist, costs (inline style attributes) and admin, agents, start (a seeded style block); /mycar/ also connects to https://dev.send.sgraph.ai and shows blob: images. site/policy/ untouched (README: agents do not edit it), so it has no CSP.
- Tested in Chromium: 15 pages in five designs, 0 violations; negative control blocks a remote fetch, remote image, inline script and inline style attribute on the strict pages; /mycar/ allows only the vault host and blob images.
- To remove the exceptions: move the inline styles into files (lesson 1 and 7 of the Lee-Elle lessons point the same way).

## Security closed (2026-11-26T15:44Z)
- maestro.b (26 Nov 15:46 UTC): b.security checked f8b1cc7 live. All three CSP exceptions accepted (move the inline styles into files when convenient; site/policy/ noted for the seed's owner). Insurance section: PASS, closed.
- Still open: design.b.rounds review of /insurance/; decisions.b on the My car request (four questions); round 12 fixes; the other pages in the new looks; passkey vault; removing the style exceptions.

## design.b.rounds review of /insurance/ (2026-11-26T15:53Z)
Review: reviews-car-buyer-2026-11-26-insurance (16d821c, f771a1c). Clean on axe, size, 13 of 14 sources answer. 1/5 for getting the car insured this week; look 3.2; holds at 3.
- Done: a "Do this first" block at the top, open; "What a buyer should know" open and second; agent section last and open with the limit (MoneySuperMarket's terms) first; footer date now matches the page (26 Nov); young drivers, multi-car, named drivers and no-claims discounts named as not covered, with the CMA's no-claims bonus protection finding added.
- Found while checking dates: My car's steps cited GOV.UK pages I had not read. Read them on 26 Nov; corrected the keeper step (the seller tells DVLA and gives the green new keeper slip, which the buyer uses to tax the car) and the tax step (tax is not transferred; tax before you drive or declare SORN); removed an unsourced line about driving home. TfL's page blocked our reader, so the My car footer says so.
- To do: the site-wide design chooser (one "Choose a design" button and a panel of screenshots, guidelines 2a of 25 Nov); young drivers etc. if wanted.

## Design chooser (2026-11-26T15:56Z)
- Done: one "Choose a design" button in the top bar (replaces the Designs link) opens a dialog of the five designs as real screenshots (number, name, one line), the current one outlined, "All five, side by side" and Close; the footer select is removed when JavaScript runs (assets/design.js, site.css). Tested at 390 px light and dark and at 1280 px: axe clean with the panel open, Esc closes and returns focus, no sideways scroll, no CSP violation.
- Still to do: the chooser still names the old five designs (Forecourt, Logbook, MOT certificate, Windscreen card, Road atlas) while My car uses the new looks (Service book, Dashboard, Tax disc); the other pages are not rebuilt in the new looks; the screenshots are the old thumbnails.
