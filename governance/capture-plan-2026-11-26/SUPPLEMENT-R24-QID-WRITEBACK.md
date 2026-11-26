# SUPPLEMENT R24 — QID write-back: ship the field now (FOUNDER RULED 2026-11-25)

**Ruling:** Add `wikidata_qid` to the master entity record and the API output now, populate it from the governing sources in verified order, and print the coverage count — dated — where the API documentation currently admits no record holds a QID. Coverage climbs in public, in passes. Do not hold the field for complete coverage.

## Lane split

- **Malcolm (site/API):** the schema field, the API output (including /api/v1/entities.json), the write-back execution, and the coverage line.
- **Atlas (crosswalk owner):** the per-row match table for crosswalk rows whose API match is not already recorded — requested through William as a named input to tranche 2. Atlas does not edit the site.

## Population order

1. **Tranche 1 — verified and matched:** crosswalk rows with wikidata_status at a verified grade (listed_register_verified / authored-verified) AND a recorded API match. Write directly.
2. **Proof rows (include in tranche 1 even if hand-matched):** Beyoncé — master CTL-P-0739 → **Q36153** (crosswalk CTL-KG100-047, listed_register_verified 2026-11-24) · Muddy Waters — master CTL-E-0001 → **Q220707** (verified by Sterling against the live Wikidata API, 2026-11-25).
3. **Tranche 2 — identity-matched:** crosswalk rows with a QID but no recorded API match (api_match blank / not_sampled). Each row is identity-checked against the master record (name + type + dates) before its QID is written; a row that cannot be matched with certainty stays unwritten and is listed in the read-back.
4. **Tranche 3 — Links Register joins:** QIDs from the Wikidata Links Register (404 rows) for program entities present in the master.
5. **Residue:** entities with no QID in any governing source queue a verification pass under the entity-verification discipline (multi-form search + identity check). Nothing is written from an unverified match, ever.

## The coverage line (API documentation, replacing the admission sentence)

> Wikidata QIDs present: **N of 4,111** entity records, as of [ship date].

N is counted from the shipped data at ship time — never estimated, never projected. Update the count and date at each tranche.

## Read-back owed

Per tranche: rows written, rows held with reasons, the new coverage count, and three sample records read back from the live API showing the field populated.
