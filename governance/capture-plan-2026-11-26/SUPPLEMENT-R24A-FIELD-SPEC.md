STATUS: GOVERNING — points 1–4 restate the GOVERNING R24 ruling (2026-11-25); point 5 ADOPTED 2026-11-26 by William Maxey (tapped "Adopt R24-A point 5 — add URL + match-status fields" and confirmed in his own words, "Adopt R24-A point 5 — add URL + match-status fields")

# SUPPLEMENT R24-A — Field specification for the QID write-back

**Filed:** 2026-11-26, from William's inconsistency note in the Capture Plan chat. **Point 5 adopted:** 2026-11-26, by William Maxey.
**Parent ruling:** SUPPLEMENT-R24-QID-WRITEBACK.md — FOUNDER RULED 2026-11-25 ("Ship the QID field now with a dated coverage count"). R24 is **ruled and executed on paper**; the packet (FOR-MALCOLM-SITE.zip, 7 members, rebuilt 2026-11-25 with the R24 supplement) is ready for William to pass by hand. **The write-back itself has NOT been executed by Malcolm yet.**

## The inconsistency, stated plainly

- The CultureTechLens GitHub repository identifies the organization itself as **Q141705779** (identity block, flagship repo README — found 2026-10-29; item live-checked 2026-11-24).
- The published API documentation states no entity record in the master holds a Wikidata QID.
- Both cannot present CTL as linked-data infrastructure at the same time. The organization proves the QID exists; the API proves it was never written back into the master. That is exactly the R24 gap.

## The five field rules

1. **Preserve the existing CTL ID.** `kg_id` values such as **CTL-PL-0002** (The Warehouse, Chicago — the API page's own worked example) are CTL's canonical internal identifiers. They are never replaced, renumbered, or overwritten by a QID.
2. **Add `wikidata_qid` as a separate field** on the master entity record and in API output, per the R24 ruling — alongside `kg_id`, never instead of it.
3. **Actual QIDs only, individually matched** — for people, places, organizations, works, and events alike. Population follows the R24 tranches: verified-and-matched first (proof rows: Beyoncé CTL-P-0739 → Q36153; Muddy Waters CTL-E-0001 → Q220707), then identity-matched (name + type + dates checked), then Links Register joins. **Add as proof row 0: CultureTechLens itself — Q141705779** — the organization whose QID the GitHub identity block already publishes.
4. **Never invent a QID.** An entity with no verified Wikidata match carries an empty `wikidata_qid` — empty is a finding (it queues a verification/creation pass), never a defect to be filled by guessing. Nothing is written from an unverified match, ever (R24 residue rule).
5. **ADOPTED 2026-11-26 — two companion fields:**
   - `wikidata_url` — the entity URL, `https://www.wikidata.org/wiki/<QID>`, present only when `wikidata_qid` is present.
   - `wikidata_match_status` — the verification grade at write time, using the house vocabulary (e.g. `listed_register_verified`, `authored-verified`, `identity-matched`, with the match date). A QID without its status is a claim without its receipt.

## Coverage line (unchanged from R24)

> Wikidata QIDs present: **N of 4,111** entity records, as of [ship date].

N counted from shipped data at ship time, per tranche — never estimated.

## Handoff note

Point 5 adopted 2026-11-26: this addendum joins the Malcolm packet and FOR-MALCOLM-SITE.zip is rebuilt as ONE ZIP + PASS-MANIFEST (name + bytes + SHA-256 per member) with this file inside, before the packet travels by hand. The rebuilt ZIP supersedes the 2026-11-25 build.
