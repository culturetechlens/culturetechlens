STATUS: DRAFT

# CultureTechLens — Capture Plan: What We Have vs What's Missing
## Stats · Polls · Questionnaires · Census · API · Datasets

**Built:** 2026-11-26, by Sterling, at William Maxey's commission ("Build the capture plan — what we have vs what's missing")
**Prompt:** William's Circana question, 2026-11-26 — should CTL capture stats, polls, questionnaires, census, API, and datasets the way Circana captures consumer behavior?
**Answer in one line:** Yes — and CTL already owns three of the six layers. The missing work is not starting from zero; it is (1) fixing the API's identifier layer, (2) landing the censuses already commissioned, and (3) building the one layer CTL has never owned: its own questionnaire, poll, and community panel.
**Status rule:** This plan is DRAFT. It binds nothing, publishes nothing, and prints no new public number. Every count below is copied from its governing record, named beside it, with its as-of date. Only William's ruling promotes any part of this plan.

---

## 1. At a glance — the six layers

| # | Layer | Job in plain English | State | Evidence |
|---|-------|----------------------|-------|----------|
| 1 | **Census** | Count a whole universe once, completely: who exists, who is missing | **HAVE — running, unfinished** | VERIFIED — see §2.1 |
| 2 | **Datasets** | Freeze a census/count into a citable, downloadable edition with an ID and a DOI | **HAVE — running, unfinished** | VERIFIED — see §2.2 |
| 3 | **API** | Let machines (libraries, AI engines, researchers) query CTL directly instead of scraping it | **PARTIAL — live, with a known identifier hole** | VERIFIED — see §2.3 |
| 4 | **Stats** | Publish trusted numbers and rankings from layers 1–3 and 5–6 | **PARTIAL — governing sheet exists, audience stats not yet published** | VERIFIED — see §2.4 |
| 5 | **Questionnaires** | The instrument: the exact questions, consent wording, and fields CTL asks people | **MISSING — no CTL-owned instrument on record** | VERIFIED absence in the layers searched — see §2.5 |
| 6 | **Polls / Panel** | Ask the same people the same core questions on a repeating cycle, so change over time becomes CTL data | **MISSING — no CTL-owned poll or panel on record** | VERIFIED — POLSURV gap printed on its own face — see §2.6 |

**Score, in one unit:** 2 HAVE · 2 PARTIAL · 2 MISSING, out of 6 capture layers. Do not sum this with dataset counts, DOI counts, or database counts — those are different units, governed on their own registers.

**The Circana lesson, translated:** Circana's power is not its reports. It is its capture — point-of-sale feeds plus a consumer panel no competitor can copy. CTL's equivalent capture is: the archive/graph census (who exists) + a community panel (what the community experiences, discovers, and trusts). CTL has built the first half for a year. The second half is the new build.

---

## 2. Layer by layer — receipts, gaps, next build

### 2.1 Census — HAVE, running

**What CTL has (VERIFIED):**
- **Graph Census commissioned** — Work Order WO-ATLAS-GRAPH-CENSUS (R26, founder-commissioned 2026-11-25), lane: Atlas. It counts, from the master export only: entities, entities by type, Entity Stamp states (VERIFIED / STRONG EVIDENCE / UNSTAMPED), relationships, relationships by type, both-endpoints-stamped, and dangling links. It has **not yet landed** on the record Sterling checked; until it does, all public graph counts still anchor to 2026-10-19: 4,111 graph entities / 2,527 relationships (Numbers of Record; Numbers at a Glance, STATUS: DRAFT view, 2026-11-25).
- **Wikidata existence censuses, lane by lane** — rows 1–600 of William's register audited by 2026-11-26 (including Music rows 401–500: 24 STANDS · 76 GAP; Volume 6 rows 501–600: 51 STANDS · 44 GAP · 3 UNLINKED ARTICLES · 2 SPECIAL), plus the Politicians Lane (Illinois/Chicago first, then governors and senators). Creations verified by Sterling's API read-back stand at **386 net standing (387 gross, 1 merged)** and the Links Register at **560 rows (386 CREATED · 173 ATTACHED · 1 MERGED)** as of 2026-11-26, after the Politicians Lane attach pass and the Burnett/Chico alderman creations — a different unit from graph entities; never blend them.
- **Geographic census ground** — Chicago Geographic Foundation Phase A COMPLETE (2026-11-11): 77 community areas / 50 wards / 789 census tracts / 2,138 block groups, CMAP context reconciling to population 2,711,120 / Black population 743,738 (ACS 2020–2024, labelled EXTERNAL). Phase B COMPLETE (2026-11-19): 33 verified features, 29 photo records joined, 13 of 77 areas carrying archival depth, 64 of 77 at zero.
- **Other censuses on file** — Drive census, missing-assets census, have-assets census, physical-holdings census instrument, and the NOT-on-Wikipedia census (CTL-QID-SPRINT, 2026-11-23).

**What's missing:**
1. The Graph Census result itself — the by-type split has never been run; every type split on record reads UNKNOWN.
2. A standing census calendar — censuses currently happen lane by lane on commission, not on a named repeating cycle (e.g., graph census quarterly, Wikidata lane census per 100-row block, geo depth annually).
3. A single census register line tying them together — today they live in separate folders and work orders.

**Next build:** Land the Atlas Graph Census, verify its sums at Sterling's desk, and propose its line to William for Numbers of Record. Then set the cycle in §4.

### 2.2 Datasets — HAVE, running

**What CTL has (VERIFIED):**
- **CTL-DATA-REG v1.4 (governing register, 2026-11-21): 24 datasets — 7 HAVE (3 need finishing), 17 TO BUILD (1 in build).** The 7 HAVE: #1 Knowledge Graph, #2 CTL Index, #3 Playlist Registry, #4 Ranked Lists Collection, #5 Sound Award Scores, #6 October New-Music Wave, #7 Archive Metadata. #22 Geospatial Historical Layers additionally carries a Have (v1) status from Phase B. #23 Music and Black Health Research Index is IN BUILD (batch 1: 22 studies, 18 VERIFIED / 4 PARTIAL).
- **Deposits:** Zenodo deposits finished Tier 4 at **50** (2026-11-26, DOI Register v1.2, STATUS: GOVERNING), including Dataset-typed deposits; Hugging Face mirrors stand at 8 datasets (2026-11-25). Dataset license R-1 ruled CC BY 4.0 (2026-11-25).
- **Adopted priority + moat:** the sweet-spot ranking 1–23 and the 14-layer moat stack were ADOPTED 2026-11-19 and govern effort allocation on the register.
- **Databases are a separate unit:** CTL-DB-REG v1.0 counts 3 named databases (1 in build · 1 not commissioned · 1 designed/empty), 0 with a published canonical version. Never sum databases, datasets, and DOIs.

**What's missing:**
1. 17 of the 24 registered datasets are still TO BUILD — the biggest are #12 Sports Encyclopedia (1,212 entries planned, Phase 1 not started), #11 Black Music extract, #13 Chicago Black Culture extract (~300 records proposed), #10 Black Television (ranked FIRST in the Build Queue — the only dataset with a proven audience signal).
2. #2 CTL Index has no Dataset-typed Zenodo deposit of its edition data — the verified reason it is absent from the NLM Dataset Catalog.
3. #19 Audience and Engagement Dataset is TO BUILD — see §2.4. This is the dataset line a CTL poll/panel would feed.
4. #1 Knowledge Graph still needs one clean downloadable edition with the DOI split labelled by edition (concept DOI 10.5281/zenodo.23403147 governs).

**Next build:** No new register lines are needed for capture. The poll/panel build (§2.5–2.6) should be registered as the capture engine *behind* existing line #19, not as a new dataset — unless William rules otherwise.

### 2.3 API — PARTIAL, live with a known hole

**What CTL has (VERIFIED, KB article 038, read live 2026-11-23):**
- **Static JSON API, no key required:** 7 endpoints — six data files (dataset index, all entities, all relationships, one entity, all sources, all photos) plus the OpenAPI description. Files are generated from the canonical master, never hand-edited.
- **OAI-PMH feed:** 458 records across 6 sets (verified live 2026-11-21) for library harvesters.
- **IIIF feed:** photograph records served as IIIF manifests, so image + evidence travel together.
- **Terms (the Shield):** reading and citing free; bulk by request; commercial use by written license.

**What's missing (VERIFIED):**
1. **R24 — No Wikidata QIDs in the master/API.** William reported it 2026-11-25; Sterling reconciled it: the QIDs exist in the house but were never written back. The Atlas crosswalk (deposited, DOI 10.5281/zenodo.24537764) carries 1,141 rows / 1,016 unique QIDs, and the Links Register is a second source — but the crosswalk has no clean join key to the master (its `api_kg_id` is blank / `api_match` "not_sampled" on sampled rows). **CORRECTION (2026-11-26, on William's inconsistency note): R24 was RULED by William on 2026-11-25** — "Ship the QID field now with a dated coverage count" — and executed on paper in SUPPLEMENT-R24-QID-WRITEBACK.md; the Malcolm packet (FOR-MALCOLM-SITE.zip, rebuilt with the supplement) is ready for William to pass by hand. **The write-back itself has NOT been executed by Malcolm yet.** This plan's first draft wrongly carried the pre-ruling "pending" status forward from an earlier memory entry that the ruling had superseded — corrected here. The field spec is now detailed in SUPPLEMENT-R24A-FIELD-SPEC.md (STATUS: DRAFT): preserve `kg_id` (e.g. CTL-PL-0002), add `wikidata_qid` separately, actual individually matched QIDs only, never invent one, and — PROPOSED, awaiting adoption — companion `wikidata_url` + `wikidata_match_status` fields. Proof row 0: CultureTechLens itself, Q141705779, already published in the GitHub identity block while the API admits no QIDs — the inconsistency in one row. This remains the single highest-leverage capture fix: without QIDs in the API, AI engines and libraries cannot join CTL entities to the global graph CTL itself built on Wikidata.
2. API source-reference count correction (8,300 → 8,388, owner-confirmed 2026-11-04) was still a Phase 0 fix item on the Numbers of Record sheet.
3. No usage capture on record: no API request counts, harvest log, or citation-from-API tracking feeding Dataset #20 (Press and Claim-Check; external citations still stand at 0).

**Next build:** William passes the Malcolm packet by hand; Malcolm ships the `wikidata_qid` field per the R24 ruling, with the dated coverage count printed on the API page, tranche by tranche.

### 2.4 Stats — PARTIAL

**What CTL has (VERIFIED):**
- **Numbers of Record (established 2026-11-04, governing):** 8,534 archive records · 4,111 graph entities · 8,388 source references — three different counts, never interchangeable, never printed bare. One Home Rule (ADOPTED 2026-11-20): numbers print only on that sheet and, in public, on /by-the-numbers and /api/.
- **The CTL Index** — monthly, 10 ranked subjects per edition, methodology CTL-IDX-001 v1.1; archived editions form the adopted longitudinal Attention vs. Archival Depth Benchmark.
- **The Lens Score** (ADOPTED) — Craft 40 / Cultural Resonance 30 / Evidence & Archive Value 30; no pay-for-review. The **Lens Aggregate** (ADOPTED 2026-11-19) is a separate statistic and is never blended with the Lens Score.
- **Numbers at a Glance** (STATUS: DRAFT view, 2026-11-25) — the founder's one-page view over the governing records; it holds no number of its own.

**What's missing:**
1. **Dataset #19 Audience and Engagement — TO BUILD.** Edition 1 (the Oct 2026 snapshot: IG 13, FB 2,252, Listal 920 views, YouTube figures as audited) exists *inside* the Oct 22 audit but has never been published as a dated edition. The register's own verdict: "12 monthly snapshots a year — the unbroken streak is the value." The streak has not started in public.
2. No CTL-original population statistics — every population-level stat CTL cites today is EXTERNAL (ACS/CMAP, SPPA, CES). CTL-original stats begin only when CTL captures its own responses (§2.5–2.6).
3. Unresolved counts still on the Numbers of Record sheet: briefs (25 vs 26, with the "41" figure pulled by William's 2026-11-14 ruling) and YouTube subscribers (8 vs 111).

**Next build:** Publish #19 edition 1 from the existing audit snapshot (cheapest win in this plan — the data is already captured), then run it monthly.

### 2.5 Questionnaires — MISSING (the instrument)

**What CTL has:**
- **External instruments catalogued, not owned:** CTL-POLSURV-CHI-CULT-REG v1.0 (2026-11-19) registers 24 external datasets/surveys for Chicago cultural-policy legislation (22 VERIFIED · 2 PROVISIONAL) — Chicago Arts Census, Ingenuity/CPS, DataArts, SPPA, GSS, CES, ANES, ACS/CMAP, and others. Its CES cut (v1.0, 2026-11-19) is a worked CTL extraction: Illinois N=8,258, pooled 2014–2020.
- **One internal instrument on file:** the physical-holdings census instrument (2026-11-21) — proof CTL can write an instrument, but it counts objects, not people.

**What's missing (the whole layer):**
1. No CTL questionnaire for people — no question bank, no consent wording, no field schema, no ID system (a `CTL-SURV-####` respondent ID is PROPOSED in this plan, not registered).
2. No demographic discipline on record for CTL-collected responses (what may be asked, what is never asked, how race is recorded — the house rule from Dataset #23 applies as the model: record demographics only as explicitly reported, never infer).
3. No collection channel chosen (in-room paper/QR at gatherings, web form, or both) and no privacy notice for respondents.

**Next build:** The pilot instrument in §3 of this plan — 10 core questions, written to be repeated unchanged every cycle so the answers can be compared over time.

### 2.6 Polls / Panel — MISSING (the repeating capture)

**What CTL has:**
- Nothing CTL-owned. This is not Sterling's inference — the gap is printed on CTL-POLSURV's own face (2026-11-19): *"No Chicago-only, representative, general-population cultural policy poll for 2025–2026 was found"* and *"No published Black-Chicago-only arts participation table was found."* CTL today must build city claims from pooled external cuts (CES, SPPA) or commission a poll.

**What's missing:**
1. A **panel**: a named, consented group of community members who agree to be asked repeatedly. Recruitment ground is CTL's original convening purpose — people in rooms around Black culture — plus DJs, artists, librarians, teachers, and readers already in CTL's orbit.
2. A **cycle**: quarterly is PROPOSED in this plan (monthly is too heavy to carry solo; annual is too slow to show movement).
3. A **publication rule**: every CTL poll result prints with its N, its dates, its population ("panel members," never "Chicagoans" unless the sample earns it), and its evidence grade. A small pilot is PROVISIONAL by definition and wears the label.

**Why this layer matters most:** a census can be copied once it is published; a panel cannot. It is the only capture layer that compounds — the same question asked in Q1 and Q4 is a trend, and a trend is a product libraries, media, funders, and brands will pay to cite.

---

## 3. The pilot — first questionnaire (PROPOSED, awaits William's ruling)

**Name (PROPOSED):** CTL Community Culture Panel — Pilot 1
**Population:** Adults attending a CTL gathering or reached through CTL channels in Chicago. This is a convenience panel, labelled as such — never presented as a representative sample of Chicago.
**Target:** 50–100 completed responses for Pilot 1 (PROPOSAL — sizing is William's to rule). A pilot at this size proves the instrument and the workflow; it does not support citywide claims.
**Channel (PROPOSED):** QR code in the room + paper twin (large type, per CTL accessibility practice), same questions, same order, both channels feeding one file.
**Consent line (DRAFT wording, for William's approval):** "CultureTechLens is a Chicago nonprofit research organization. Your answers are counted without your name unless you choose to give it. Counts may be published as group totals with the number of responses printed. You can skip any question."

**The 10 core questions (PROPOSED — the point is that they never change wording once adopted):**

1. In the last 30 days, where did you first hear about a Black book, song, film, or show that was new to you? (friend/family · social media · radio/DJ · library · church · AI/search · other)
2. In the last 30 days, did you look up who created a work — the artist, author, director, or producer — before or after you experienced it? (yes/no)
3. When you search or ask AI about Black culture, how often is the answer right about names and facts? (always · usually · sometimes · rarely · never used it)
4. Name one Black Chicago cultural place, person, or work you believe is missing from the public record. (open text — this feeds the census/gap queue)
5. In the last 12 months, which of these have you attended? (concert/club · museum/exhibit · library program · church cultural program · festival · theater · none)
6. Do you own, borrow, stream, or buy — which is your main way of getting music? And books? (two-part, fixed choices)
7. How much do you trust each source to get Black cultural facts right? (libraries · CTL · Wikipedia · social media · AI chatbots — 1–5 each)
8. What should CTL document next? (music · film/TV · Chicago places · sports · food · health · other)
9. Optional: your community area (one of the 77) — never an address.
10. Optional: may CTL ask you again next quarter? If yes, one contact method. (This answer is what turns a questionnaire into a panel.)

**Fields per response (PROPOSED schema):** response ID (CTL-SURV-####) · date · channel (room/web) · Q1–Q10 as asked · community area if given · panel consent (yes/no) · contact held separately from answers, never in the analysis file.

**Outputs from Pilot 1:** (a) a one-page stats sheet, STATUS: PROVISIONAL, N and dates on its face; (b) Q4 answers triaged into the Knowledge Gap List queue; (c) Q10 yeses become Panel Roster v0.1; (d) the response file, frozen and dated, becomes the first capture behind Dataset #19.

---

## 4. Sequence — the build order (PROPOSED)

| Phase | Work | Owner lane | Needs William |
|-------|------|------------|---------------|
| **0 — Fix the pipe** | R24 QID write-back into master/API (RULED 2026-11-25; packet ready to pass by hand); API source-reference correction 8,300 → 8,388 | Malcolm (site build) + Edison (verification); Sterling verifies counts | Packet pass by hand; adoption of R24-A point 5 (URL + match-status fields) |
| **1 — Land what is commissioned** | Atlas Graph Census lands; Sterling verifies sums; new graph line proposed for Numbers of Record. Publish Dataset #19 edition 1 (Oct 2026 audience snapshot) | Atlas; Sterling | Approval of the census line when proposed |
| **2 — Pilot the instrument** | Adopt the 10 questions + consent line; run Pilot 1 at one gathering; freeze the file; publish the PROVISIONAL one-pager | Sterling drafts; William carries/runs in the room | **Adopt questions + consent wording** |
| **3 — Become a panel** | Quarterly cycle on the same 10 questions; Panel Roster grows from Q10; trend line starts at cycle 2 | Sterling (register + counts) | Go per cycle is standing once adopted — or per-cycle, as William rules |
| **4 — Productize** | Dataset-typed Zenodo deposit of Index edition data (closes the NLM gap); poll/panel results feed #19 monthly and a quarterly CTL Panel Report; API usage/harvest log feeds #20 | Deposit desk; Sterling | Deposit approval per batch (standing practice) |

**Carrying rule:** William runs CTL solo. Phases 0–1 finish work already commissioned before any new capture starts. Phase 2 is one room, one time — not a launch. Nothing in this sequence requires a vendor, a paid panel company, or new software.

---

## 5. Governance that rides with every layer

1. **Numbers of Record or it doesn't print.** Every stat carries its noun, its as-of date, and its home register. Poll results are no exception: N, population, and dates ride on the face.
2. **Units never blend.** Census counts ≠ dataset counts ≠ DOI counts ≠ poll responses ≠ API records. Each prints in its own unit, from its own register.
3. **Evidence grades on every claim:** VERIFIED · PROVISIONAL · DISPUTED · UNKNOWN · NEEDS REVIEW. A pilot poll is PROVISIONAL until its method earns more.
4. **Status on every artifact:** DRAFT · DEMO · PROVISIONAL · GOVERNING — spoken every time the artifact is named. This plan is DRAFT.
5. **Privacy:** no names in analysis files; contact details held separate from answers; no street addresses from living respondents; demographics only as explicitly reported, never inferred (the Dataset #23 discipline).
6. **The Shield:** read and cite free; bulk by request; commercial use by written license. Panel microdata is never sold as individuals — group totals only.
7. **Demographics and the Divine Nine / HBCU rule** carry over unchanged: tribute framing, never versus, in any question CTL asks.

---

## 6. Decisions for William (nothing above moves without these)

1. **R24-A point 5 — ADOPTED 2026-11-26 by William:** the companion `wikidata_url` + `wikidata_match_status` fields in SUPPLEMENT-R24A-FIELD-SPEC (now STATUS: GOVERNING) are in force; FOR-MALCOLM-SITE.zip was rebuilt once, with R24-A inside, the same day. R24 itself was already RULED 2026-11-25 (ship the field now). Remaining action is William's hand-pass of the rebuilt packet to Malcolm.
2. **Pilot adoption:** Adopt the 10 core questions and the consent line in §3 as drafted, amend them, or send them back?
3. **Pilot sizing and room:** Rule the target (50–100 PROPOSED) and name the first gathering/channel.
4. **Registration:** Confirm the panel registers behind Dataset #19 (Audience and Engagement) with respondent IDs CTL-SURV-#### PROPOSED — or rule a separate register line.
5. **Cycle:** Quarterly PROPOSED once Pilot 1 is adopted — standing go, or per-cycle go?

---

## Sources checked for this plan (2026-11-26)

- CTL-DATA-REG v1.4 (governing dataset register, 2026-11-21) — 24 datasets, statuses, adopted ranking and moat.
- Numbers of Record (established 2026-11-04) + Numbers at a Glance (STATUS: DRAFT, 2026-11-25).
- CTL-POLSURV-CHI-CULT-REG v1.0 + CES Cut v1.0 (2026-11-19) — 24 external datasets; gaps printed on its face.
- KB article 038, "How do I use the CTL API and data feeds" (2026-11-23; API page read live 2026-11-23; OAI verified 2026-11-21).
- WO-ATLAS-GRAPH-CENSUS (R26, commissioned 2026-11-25).
- R24 record (2026-11-25) — API QID gap, crosswalk 1,141 rows / 1,016 unique QIDs; **ruled by William 2026-11-25** (ship the field now, dated coverage count), supplement written, packet rebuilt; execution by Malcolm not yet done. R24-A field spec (STATUS: DRAFT, 2026-11-26) adds the kg_id-preservation line, proof row 0 (CTL itself, Q141705779), and the PROPOSED URL + match-status fields.
- CTL-DB-REG v1.0 (2026-11-21) — 3 named databases, separate unit.
- MEMORY.md, 2026-11-26 entries — creations 386 net standing, Links Register 560 rows, deposits at 50, Wikidata lane audits rows 401–600, Politicians Lane attach pass 76 of 76 verified.
- Circana, circana.com (read 2026-11-26) — the comparison frame only; no Circana figure is a CTL figure.
