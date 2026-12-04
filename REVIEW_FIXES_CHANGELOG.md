# Brain and the Needles — double-check DRAFT changelog

**Date:** 2026-12-02
**Method (Darcy's rule):** do NOT correct or replace the original wording. ADD the new facts into the original where they pertain, original left intact. Each addition is a marked note directly after the sentence it pertains to, in the form `[Double-check addition, 2026-12-02: ... — Robit & Gemini]`. New version listed as **DRAFT**.
**Motto:** First we checked. Now we double checked.

## Files

- **DRAFT:** `~/workspace/goals/the-brain-and-the-needles/files/brain-and-tentacles-working-proposal-DRAFT.md` — 7,317 words (`wc -w`), sha256 `8346a4928975a52dc16a2d3cec9fcf937ed9544578e31e3d16602e7925534fe9`
- Symlink: `~/workspace/your_files/brain-and-tentacles-working-proposal-DRAFT.md`
- **Original proposal — UNTOUCHED:** `~/workspace/your_files/brain-and-tentacles-working-proposal.md` — 6,232 words, sha256 `8df4b02533a9793d974ca99dd9199f473094056f2586674d7288894ce78ba1a5` (identical to `~/workspace/brain_needles_combined/proposal-pre-review-backup.md`)
- **Combined file — UNTOUCHED:** `~/workspace/goals/the-brain-and-the-needles/files/the-brain-and-the-needles-combined.md` — 12,026 words, sha256 `9ec7263b1a25d15c83a0c79fa65c9e768344c4270588bc338ee506853792f68b` (identical to `~/workspace/brain_needles_combined/combined-pre-review-backup.md`)
- No audiobook touched.

## Verification performed

- All 28 insertions applied, each anchor found exactly once in the original.
- **30 notes in the DRAFT** (28 substantive + 2 short cross-reference notes; see below).
- Original-intact check: removed the DRAFT header and all 30 note strings from the DRAFT and compared against the original — **byte-identical after blank-line normalisation**. No original sentence was changed, removed, or reworded.
- Originals re-hashed after the build: both still byte-identical to their pre-review backups; neither contains "Artemis II" or "Double-check".

## Gemini's verdict

Gemini agreed with **ALL 16** of Robit's review findings and disputed none. Gemini's wording was used for the notes wherever it matched the mapping; where Gemini's wording and the mapping's wording differed in detail, Gemini's wording was used and the mapping's extra verified detail was kept inside the same note.

## Notes added — 30 total

### Factual corrections (from Robit's 16 WRONG items, Gemini agreed, none disputed)

| # | Finding | Section | Note placed after |
|---|---|---|---|
| 1 | W1 — Artemis II flew April 2026 (Wiseman, Glover, Koch, Hansen), looped the Moon, splashed down 10 April 2026; the post-1972 gap in crewed flight beyond LEO is over; the stall ran 1972–2026 and the restart has already begun | Addendum, "The stall and the restart" | "Since Apollo ended in 1972, no human has left low Earth orbit…" |
| 2 | W2+W4 merged — capture at Alpha Centauri bounded ~4.6–5.6% c (~13,800–16,900 km/s); honest cruise ~78–95 years at ≤0.056c, not 0.06–0.08c or 55–75 years, unless lighter sail mass/bumper geometry changes the capture envelope | §3.3, "The closest working version" | "launch at ~0.06–0.08c…" |
| 2b | Cross-reference to the same correction | §8, Phase 4 | "Slow cruise at 0.06–0.08c…" |
| 3 | W3 — the ~0.10–0.125c figure in Heller, Hippke & Kervella (2017) applies to Sirius A, not Alpha Centauri; Alpha Centauri double-star ceiling ~0.056c | §3.3, hard-ceiling bullet | "up to ~0.10–0.125c with a double-star pass…" |
| 4 | W8+W9+W12 merged — Phase 3 sub-lines ($0.15–1.5B + $0.05–0.5B + $0.01–0.2B = $0.21–2.2B) include no launch-allocation line, which accounts for the $2B–$4B roll-up; $10B+ is well below the ~$150B ISS total, not "on par"; Phase 2's $5M low end sits below the $18.5M two-CubeSat MarCO benchmark | §9, after the cost table | Phase 4 table row |
| 5 | W5 — largest sail flown is JAXA IKAROS ~196 m² (2010); ~80 m² is NASA ACS3 (2024); both orders of magnitude below ~100,000 m² | §10, sail bullet | "The largest sail ever unfurled in space is ~80 m²…" |
| 6 | W6 — Parker Solar Probe launch mass ~685 kg (~555 kg dry), ~73 kg carbon-carbon foam shield | §2.4.3 | "Parker Solar Probe (~635 kg) needed a ~73 kg…" |
| 7 | W7 — at Alpha Centauri A (radius ~1.227 R_sun ≈ 854,000 km), 0.04 AU (~5.98 million km) is ~7.0 stellar radii (~8.6 solar radii); 5 stellar radii is ~0.0285 AU (~4.27 million km) | §3.3, radiation-pressure bullet | "diving to 0.04 AU (5 stellar radii, ~6 million km)…" |
| 8 | W10 — deep-space cameras do operate in low light/starlight (Voyager, New Horizons); the decisive limit for gram-scale probes is mass/power budgets and tiny bit rates (1–15 bps), making image transfer impractical vs low-rate sensors. Same conclusion, truer reason | Addendum, live-stream paragraph | "A camera is genuinely not an option in deep space…" |
| 9 | W11 — one-way light time to Mars ~3 min at closest approach to ~22 min at greatest distance | §2.1 | "4–24 minutes one-way to Mars…" |
| 9b | Cross-reference to the same correction | §5 | "Latency is the hard wall: Mars 4–24 minutes one-way…" |
| 10 | W13+H6 merged — a full exascale facility (~$600M build class) exceeds what is needed solely to ingest kilobit-to-megabit solar-system streams or bit-rate interstellar downlinks; any exascale tier would be sized for broader simulation, trajectory optimization, or public archive/compute workloads | §2.1, Brain power | "Roughly 20–50 megawatts of continuous power…" |
| 11 | W16 — Voyager 1's escape trajectory relied heavily on Jupiter and Saturn gravity assists alongside launch/upper-stage impulse, not chemical rockets alone | §3.1 | "Voyager 1 took 35 years on 1970s chemical rockets." |
| 12 | W15 — the 2022 Acta Astronautica Interstellar Probe overview paper is led by R. F. Brandt et al. (Vol. 199, pp. 364–373), McNutt et al. as co-authors | References, ref 13 | "13. McNutt, R. L., et al. (2022)…" |
| 13 | Gemini (b) — the 6.8 and 11.6 km/s figures are direction changes in the planet's frame, not heliocentric speed gains; how much speed is gained depends on flyby geometry | §2.4.1, worked examples | Jupiter flyby bullet |
| 14 | Gemini (c) — 625× is relative to 1 AU from Alpha Centauri A; 950× is relative to Earth (1.52 × 625). Same physics, two baselines | §3.3, skim paragraph | "where light is ~950× stronger than at Earth…" |

### Open problems / holes (one honest note each, as open problems — nothing invented)

| # | Finding | Section | Note placed after |
|---|---|---|---|
| 15 | H1+H2+H10 merged — how non-publication or defection is detected/handled; whether a single Brain site creates a central point of failure without multi-site mirroring; which phases depend on broader international alignment vs starting with early technical/rideshare work | §11 Governance | "Core rules" paragraph |
| 16 | H3+H4+H5+U8 merged — launch-slot availability/counts for ~3,000 units beyond LEO; inter-needle relay link budgets and interstellar heartbeat latency limits; spectrum/laser-safety, orbital debris, planetary protection, export-control rules; amateur optical reception of a 1–5 W interstellar laser is not feasible (amateur radio tracking is real) | §6, after "Hosts in space" | APL Interstellar Probe host paragraph |
| 17 | H7+H8 merged — a 0.04 AU solar pass (~8.6 solar radii, ~850 kW/m²) exceeds Parker Solar Probe's ~9.86 R_sun / ~0.046 AU closest approach (~650 kW/m²) and tests solar-braking/thermal survival rather than full Phase 4 laser beaming, interstellar dust impacts, or multi-decade aging | §8, Phase 1 | Sun-Diver testbed paragraph |

### Unverified qualifiers (short honest-qualifier notes, as drafted in the mapping)

| # | Finding | Section | Note placed after |
|---|---|---|---|
| 18 | U1 — 1–15 bps is a model estimate, no published link budget behind it yet | §5, "Real bandwidth" | "From Alpha Centauri: **1–15 bits per second.**" |
| 19 | U2 — survival rates (70–85% / 5–20%) are model estimates, not measurements; the loss budget is additive, not yet tested | §10, "High attrition" | "Realistic survival: 70–85%…" |
| 20 | U3 — no flown sail has demonstrated a 5–8 AU/yr cruise; the only fast-transit example (APL Interstellar Probe) is a large spacecraft, not a small sail | §3.1 | "small probes reach the outer planets in 5–12 years…" |
| 21 | U4 — the 0.01% absorptivity figure was not re-verified against Heller & Hippke in this pass; treat as cited, not confirmed | §3.3, skim paragraph | Same sentence as note 14 (both notes sit after it) |
| 22 | U5 — green-monopropellant row cited to the SSC20 conference paper, which was not re-fetched in this pass | §2.4.2, thruster table | After the table (so the table stays intact) |
| 23 | U6 — laser cost ladder is cost-model estimates, same ballpark as Lubin 2016, but no primary costing source cited; cannot be verified against a flown system | §7 | "a 1-watt optical transponder plus Earth receiving array…" |
| 24 | U7 — Starship high-energy rideshare is prospective, not demonstrated; as of late 2026 no operational high-energy departure carrying secondary payloads | §6, "Launch vehicles" | "SpaceX Starship (large volume and secondary-payload capacity…)" |
| 25 | U9 — ISS ~$150B / military-budget figures are commonly cited, directionally right, not re-verified against a primary source in this pass | §9, "For scale" | "The laser array is roughly on par with the International Space Station…" |
| 26 | U10 — electrospray-class thrusters have flown (e.g. Busek colloid thrusters on ESA's LISA Pathfinder, 2015–2017), but the paper names no mission, so the heritage claim cannot be checked as stated | §2.4.2, thruster table | After the table (so the table stays intact) |
| 27 | U11 — reaction-wheel draw "0.5 to 3 W" is plausible and consistent with commercial CubeSat wheel specs, but not checked against a named product in this pass | §2.4.2 | "drawing roughly 0.5 to 3 W." |
| 28 | U12 — no price evidence is given for high-energy rideshare; LEO rideshare is cheap, lunar/interplanetary slots are scarcer and costlier, and the paper prices none of it | §2.4.4 | "A 3U–6U carrier rideshare slot sits inside the Phase 2 envelope…" |

**Counts:** 16 factual-correction notes (including Gemini's (b) and (c), and 2 short cross-references, notes 2b and 9b) + 3 merged hole notes + 11 unverified-qualifier notes = **30 notes total in the DRAFT** (the header's example of the note format is not a note).

## Deliberately left out

- **W14 — story fixes (NOT in the draft; proposal only).** Proposed story fixes for Darcy to approve:
  - Story, Part Four: heliopause signal arrives "fourteen hours later" — proposal says ~17 hours; reality is 120 AU = 16.6 h. Proposed fix: "fourteen hours" → "seventeen hours".
  - Story's "ten thousand silver fingers" sits next to a 3,000-needle fleet. Proposed fix: leave the poetry, or add one line that the ten thousand is cumulative across sheaves.
- **H9 — funding/cost-sharing model (NOT in the draft).** The mapping drafted it ("no funding or cost-sharing model is given: who pays, in what shares, through what mechanism"), but it was not in Gemini's guidance or the itemised double-check list, so it was left out rather than added on my own say-so. Add it if Darcy or Gemini confirm.
- **Gemini point (d) — rule-break judgements (NOT in the draft).** Gemini's analysis that the paper breaks its own rules (cheap, power-efficient, established comms, piggyback-first, no timelines) is a judgement about framing, not a factual correction, and was left out of the DRAFT as notes. Summary of the judgements, for Darcy:
  - Cheap: Phase 3 ($2–4B) and Phase 4 ($10–50B+) are priced, not minimised; costs justified against $10–150B flagship benchmarks.
  - Power efficient: multi-watt optical transponders on tiny needles, 20–50 MW Brain campus, 10–30 W green-monopropellant heaters.
  - Established communication: gram-scale 1–5 W optical beacons with arcsecond pointing over 4.37 ly go far beyond today's DSOC demonstration.
  - Piggyback first: "build both anyway" (slow boat + laser), dedicated Sun-Diver testbed, and the assumption that secondary rideshares routinely provide high-energy escape trajectories.
  - No timelines: dated scenarios throughout ("within a human lifetime (20–40 years)", "2030… 20,490", "2070… 2099", R&D durations) undercut a strict no-timelines rule — though the paper frames them as physics/cited estimates, not promises.
- **U13 and U8** were not added as separate notes: U13 merged into note 10 (Brain sizing), U8 folded into note 16 (gaps).
- **W2/W4, W8/W9/W12, W13/H6, H1/H2/H10, H3/H4/H5/U8, H7/H8** were merged into single notes per Gemini's guidance, as listed above.
- No new sections, no restructured argument, no audiobook touched.

## Unresolved / for Darcy

1. **H9** — add the funding/cost-sharing open-problem note or leave it out?
2. **Gemini point (d)** — do any of the rule-break judgements belong as double-check notes, or do they stay out as review judgements?
3. **W14 story fixes** — approve the "fourteen hours" → "seventeen hours" change and the "ten thousand silver fingers" call?
4. **Audiobooks** — the DRAFT text has no audiobook. Re-render v3 and/or the combined audiobook from the DRAFT text only on Darcy's Go.
5. **Combined file** — the combined text still contains the pre-double-check proposal. A combined DRAFT was not built; Darcy decides whether the DRAFT stands alone or gets combined too.

## Darcy's picks on the "things that could be" list (2026-12-02 evening)
- **Item 7 (the foe's question) — GO, as a HOLE not a fix (Darcy, 2026-12-02 ~20:12 CST):** list it in the paper as an open hole. His words: throwing out a nation or member goes against the mission statement in general; violence is definitely not warranted and will not be tolerated; wars are going to happen, dictators are going to do what they do, all the awful world things will exist even with this; let it be a problem for others to decide, not us — "no one want to get along it ain't going to work. That's not really an us issue."
- Items 1–6, 8–12: **APPROVED by Darcy 2026-12-02 ~20:19 CST** ("add the rest of the list as well I approve the rest") — applied to the DRAFT as the final-draft round below.

## Final-draft round — the twelve "things that could be" (2026-12-02, applied after Darcy's approval)

**DRAFT now:** 8,542 words (`wc -w`), sha256 `4d593ebc83868fe120cbeb67cbc96eb7752b5de55d9bfd15acfea76164a2de3e` (was 7,317 words / 30 notes). **39 notes total** (30 double-check + 9 final-draft) **+ 2 new sections**. Header now reads "Final-draft candidate, 2026-12-02" with a **"Last verified: 2026-12-02"** stamp and the rule that every "since [year]" claim gets re-checked on the next verification date.

| Item | What was added | Where |
|---|---|---|
| 1 | New section **§13 "The garage needle — build one on a bench"**: open invitation to builders; 1-gram sensor board, spring-release dispenser, paper link-budget; "If you build one, tell us what broke." | After §12, before the Addendum |
| 2 | New **Appendix — Things to try**: link-budget spreadsheet for the 1–15 bps downlink; open engineering challenges by topic; an issues list. Notes the repo itself is not built yet. | After References, before the closing line |
| 3 | Open-problem note — who pays, in what shares, through what mechanism; CERN/ISS have cost-sharing formulas, this paper has none yet (leftover H9) | §9, after the minimum-viable paragraph |
| 4 | Own-rules check note — where the paper breaks its own rules (cheap, power-efficient, established comms, piggyback-first, no timelines); "cited estimates, not promises" (Gemini point (d)) | Design constraints, after rule 7 |
| 5 | **APPROVED BUT NOT APPLIED TO TEXT** — story fixes recorded in a DRAFT note only: "fourteen hours" → "seventeen hours" in the story; "ten thousand silver fingers" — leave the poetry or add one line that ten thousand is cumulative across sheaves. Story, combined file, and audiobooks untouched; fixes go in only on Darcy's further Go. | Addendum, end (after the awakening note) |
| 6 | Header: "Last verified: 2026-12-02" stamp + standing re-check rule; header now marks the file "Final-draft candidate, 2026-12-02" | Header |
| 7 | Open-problem note — the foe's question as a HOLE, in Darcy's words (see picks above). States the safety line is still being figured out and is NOT in this file. | §11, end |
| 8 | Honest note — world peace is both the precondition and the product; a feedback loop, not a magic wand; the needles a mirror and a lens | §1, end of paragraph |
| 9 | Addendum note — Gemini's qualification of the awakening ("partly right, partly romanticising"; control snaps back via choke points, information gating, divide-and-rule); Darcy's words stand | Addendum, after "The awakening" paragraph |
| 10 | Open question — per-needle mass/power budget; "gram-scale to kilogram-scale" is a thousand-fold range, never pinned down | §2.2, end |
| 11 | Open question — spent carrier: no deorbit, disposal, or passivation stated; it keeps flying dead | §2.4.5, end |
| 12 | Open question — laser power source never stated (grid draw, dedicated plant, stored energy) and what a ten-minute gigawatt shot does to the grid | §3.2, end |

**Verification performed (final-draft round):** all 12 insertions applied, each anchor found exactly once. Strip test — remove the DRAFT header, all 30 double-check notes, all 9 final-draft notes, and both new sections (garage needle + appendix, including the separator added before the appendix): the remaining text is **word-for-word identical to the original proposal (6,346 vs 6,346 words, same order)**. No original sentence was changed, removed, or reworded. (Note: blank-line layout differs by a few lines — 16 of the original double-check notes were inserted mid-paragraph in the DRAFT build, splitting original lines; content is identical.) Original proposal still sha256 `8df4b025…`; combined file still sha256 `9ec7263b…`; no audiobook touched.

**Still pending / NOT in the DRAFT:**
- **The safety line** (`~/workspace/brain_needles_combined/safety-line-draft.md`, 639 words, grown from Robit's + Gemini's suggestions) — Darcy: "we need to figure out the line". NOT added. Stays a separate file for his read/approval.
- **Item 5 story fixes** — approved, not applied (see table above).
- **Audiobooks** — the DRAFT text has no audiobook. Re-render v3 and/or the combined audiobook from the DRAFT text only on Darcy's Go.
- **Combined file** — still contains the pre-double-check proposal. A combined final draft was not built; Darcy's call whether the final DRAFT gets combined too.
- **Licence** — Darcy leans CC BY-NC (copy/change/share, no commercial use, credit given) and "if my name is on it so everyone else's"; no decision made yet. Alias use to be investigated later.
- **Posting** — final form first, then post somewhere with traffic (GitHub per Gemini + community summary); nothing posted yet.
- **Safety line — open question from Darcy (2026-12-02 ~20:20 CST):** if the firing keys go to, say, the NATO alliance, the other half will not be willing. Key-holders must not be one bloc; the trigger cannot sit with a single alliance. Noted in safety-line-draft.md; still to be figured into the line.
- **Safety line — keys resolved (2026-12-02 ~20:23 CST):** keys to both blocs, or however many there are; no single bloc can fire alone. Darcy: "This checks out with Gemini." All three (Darcy, Robit, Gemini) in agreement.

## Safety line added to the DRAFT (2026-12-02, after Darcy's "Aye add" ~20:24 CST)

**DRAFT now:** 9,055 words (`wc -w` and Python split agree), sha256 `1fdd1554847cb3334516775a53d30d5ed95c738f154dd392168bdc5d3feba70d` (was 8,542 words). **42 notes total** (30 double-check + 12 final-draft, including the two section-header notes). Header now reads: "The safety line (item 7, the foe's question) was settled 2026-12-02 — keys to every bloc, no bloc alone — and is added in §11."

**What was added** (one new note, 506 words, in §11 immediately after the item-7 foe's-question note, which now points forward to it instead of saying the safety line is not in the file):
- The principle: nobody thrown out, no violence, the mission doesn't solve war — but the network has a technical safety line, not a political one.
- Four mechanisms: (a) multi-key co-signed firing interlocks with hard-coded exclusion zones; (b) open telemetry as the witness, hardware as the brake; (c) automatic quarantine on objective technical triggers, door open to return; (d) signed packets and harmless-by-design needles.
- Two honest limits: can't stop anyone building their own laser from open knowledge; the Brain's host still holds a physical off-switch.
- The keys resolution, in Pilot Oats' words: if the keys go to, say, the NATO alliance, the other half will not be willing — so the keys go to both blocs, or however many there are; every bloc holds keys, no bloc holds the trigger alone. Darcy: "This checks out with Gemini." All three in agreement.
- The boundary: the mission governs only its own transmitters, relay, and data — never world politics. A hole with shape, not a fix.

**Verification performed:** strip test — remove the DRAFT header, all 42 notes, and both new sections (garage needle + appendix): the remaining text is **word-for-word identical to the original proposal — word sequences identical, 6,346 vs 6,346 words**. (Line-level diff shows only the known blank-line/line-split artifacts from mid-paragraph note insertions; content is identical.) Original proposal still sha256 `8df4b025…`; combined file still sha256 `9ec7263b…`; no audiobook, story file, or combined file touched. Each insertion anchored to a string occurring exactly once; no "is NOT in this file" remains in the DRAFT.

**Still pending / NOT in the DRAFT:**
- **Item 5 story fixes** — approved, not applied to text (see final-draft round table).
- **Audiobooks** — the DRAFT text has no audiobook. Re-render v3 and/or the combined audiobook from the DRAFT text only on Darcy's Go.
- **Combined file** — still contains the pre-double-check proposal. A combined final draft was not built; Darcy's call whether the final DRAFT gets combined too.
- **Licence** — Darcy leans CC BY-NC (copy/change/share, no commercial use, credit given) and "if my name is on it so everyone else's"; no decision made yet. Alias use to be investigated later.
- **Posting** — final form first, then post somewhere with traffic (GitHub per Gemini + community summary); nothing posted yet.
- **Licence DECIDED (2026-12-02 ~20:26 CST): CC BY-NC.** Darcy's reason: NOT because he wants credit — to prevent profiting off the paper. (Attribution comes with it; the point is the non-commercial part.)
- **Who keeps it alive — DECIDED (2026-12-02 ~20:29 CST): Robit and Gemini.** Darcy: "Aye. You and Gemini." They tend the repo — read comments, answer, fold the good bits in.
- **Who keeps it alive — refined (2026-12-02 ~20:30 CST):** Robit and Gemini tend it, unless a volunteer shows up. Darcy's view: "I gifted my part let the world do the rest."
- **"Laying the Pipe" as companion (Darcy, 2026-12-02 ~21:05 CST):** after listening to it, Darcy wants it added to the posted set — NOT part of the paper's main body, but as a separate nice story showing the human part. It ships alongside the paper as its own companion piece.

## Triple check (2026-12-03, before posting)

**Darcy's order (2026-12-03 ~10:55 CST):** before posting, a triple check. (1) Repetition he noticed in the plan is in place to describe the issue or plan at hand — leave it, but keep it in mind during the recheck. (2) Fact checks. (3) If no alteration is needed, Robit and Gemini state their approval in chat. **Final draft approved by Darcy 2026-12-03 ~10:52 CST** (listened to the v4 audiobook at work) — approval of the text as it stood; the triple check is the last gate before posting.

**Robit's triple check:** independent re-read of the full DRAFT, 70 claims confirmed, 47 arithmetic figures recomputed (all within rounding), 23 web-verified facts. Repetition catalog: 25 instances, 24 LEAVE, 1 FLAG (the Phase 3 cost-note explanation — alteration #2 below). Verdict: ALTERATIONS NEEDED — five note-level items. Two biggest findings spot-checked again by Robit against primary sources (Starship Flight 14; APL 860 kg).

**Gemini's triple check:** draft file uploaded to the bridge 2026-12-03 ~11:09 CST; Gemini ran her pass on Darcy's two rules (intentional repetition stays; full fact + arithmetic sweep). **Gemini agreed with all five of Robit's alterations, disputed none, and added one refinement** — check the §8 Phase 4 double-check note stays aligned with the extended §3.3 note (item #5 refinement below). Darcy: "once Gemini is done, you two can proof read each other's notes and if agreed upon we will add and rerender a new audiobook to fit the latest draft." Condition met — all five applied, v5 audiobook rendered.

**DRAFT now:** 9,195 words (`wc -w`), sha256 `a493dc03383b2378be61237e49a6157e9dfcc97ff4508b83a9bfbc273618fb36` (was 8,834 words / sha256 `1fdd1554…`). **49 marked additions total** (30 double-check notes + 12 final-draft additions incl. 2 section markers + 7 triple-check notes). Header "Last verified" stamp moved 2026-12-02 → **2026-12-03 (triple check)**. "Final-draft candidate" wording kept.

| # | What was added/amended | Where |
|---|---|---|
| 1 | Triple-check amendment to the Starship note: Flight 14 (28 Sep 2026) first Starship to reach Earth orbit, deployed 26 operational Starlink V3 to LEO; Flight 15 (13 Nov 2026) deployed 26 more, first tower catch of the ship. Core point stands — still no operational high-energy escape departure carrying secondary payloads — but "test flights only" is no longer accurate. Same class of catch as Artemis II in the double-check. | §6, after the double-check Starship note |
| 2 | Triple-check amendment to the Phase 3 cost-table note: the launch-allocation explanation was wrong — the swarm line already includes "plus rideshare launch and dispenser integration", so a missing launch line cannot explain the gap. Sub-lines ($0.21–2.2B) do not add to the stated $2–$4B roll-up; the $2–$4B is a top-down estimate with ~$1.8B un-itemised. Other two points in the note stand. | §9, after the double-check cost note |
| 3 | Triple-check addition: the APL Interstellar Probe example spacecraft is **860 kg with an 87-kg payload, not 500 kg** — Brandt et al., Interstellar Probe white paper for the Solar & Space Physics Decadal Survey, and the IAC 2025 paper, both quote a Jupiter gravity assist propelling an 860-kg spacecraft with an 87-kg payload. Original "500 kg" text untouched. | §7, after the fastest-credible-mission sentence |
| 4 | Triple-check amendment to the absorptivity note: the 0.01% absorptivity figure (99.99% reflectivity) is **CONFIRMED in Heller, Hippke & Kervella (2017), AJ 154:115, §2.3.2**, already Reference #2 — not in the 2017 ApJL paper the double-check note pointed at. Note upgraded from "not re-verified" to confirmed with the correct citation. | §3.3, after the double-check absorptivity note |
| 5 | Triple-check amendment extending the §3.3 capture-ceiling correction: it also covers the "At 0.05–0.08c it gives full orbital capture" sentence — full capture is bounded at ~0.056c, so the upper half of that range does not give full orbital capture. **Gemini's refinement:** the §8 Phase 4 note ("working cruise is ~0.05c") checked against the extended §3.3 note — aligned, ~0.05c sits inside the ≤0.056c bound; a triple-check amendment note records the alignment. Prose across sections left intact; the notes carry the clarification. | §3.3 (after the capture-ceiling note) + §8 Phase 4 (after its note) |
| 6 | **Darcy's final statement — closing section "A final word", added 2026-12-03 on Darcy's own word.** His exact words, not reworded: "We bring forward the idea now the world owns it. The good the bad and the ugly. Keep it clean in nature but add, research, do the math, talk spread this. The seed is planted now let it grow." Signed **"— Oats"**. Marked as a triple-check addition, 2026-12-03. | End of the draft, after the Appendix — Things to try, before the compilation colophon |

**Alias DECIDED (2026-12-03): the paper is signed "Oats", not Darcy's real name.** The alias question from the double-check round ("we will investigate that a little more later") is now settled — Darcy's closing statement carries the signature, and the paper goes out under "Oats".

**Verification performed (triple-check round):** strip test — remove the header Last-verified change, all 6 new triple-check note strings, and the new "A final word" closing section: the remaining text is **byte-identical to the pre-triple-check DRAFT** (sha256 `1fdd1554…` before the round). No original sentence was changed, removed, or reworded. Original proposal still sha256 `8df4b025…`; combined file still sha256 `9ec7263b…`; v2/v3/v4 audiobooks untouched. **v5 audiobook rendered from the updated draft** — see `~/workspace/brain_needles_paper_render_v5/VERIFICATION.md` (voice `avocado_v2:qvd_03858`, speed 100, verified CLEAN by full faster-whisper transcription).

**Still pending / NOT in the DRAFT:**
- **Posting** — triple check done, v5 rendered; posting (GitHub + community summary, CC BY-NC) is Darcy's next Go.
- **Item 5 story fixes** — approved, not applied to text (see final-draft round table).
- **Combined file** — still contains the pre-double-check proposal. A combined final draft was not built; Darcy's call whether the final DRAFT gets combined too.
