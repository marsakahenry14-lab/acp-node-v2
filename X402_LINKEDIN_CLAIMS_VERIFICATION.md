# Independent verification of the x402/Base LinkedIn post

Repository verified: `github.com/marsakahenry14-lab/x402-base-volume-forensics`
Method: cloned the repo fresh (`stage3/db.sqlite`, ~790MB, is not in the repo and was not available —
every claim that requires it is marked `UNVERIFIABLE-HERE`), ran `verify.js` and all four test suites,
and independently re-derived every headline number from `data/*.csv`, the `stage*/tests.js` output, and
the `process/*.md` write-ups (several of which are in Russian; translated in place below).

All "expected" values in the claim table are the post's own assertions — they were **not** trusted, only
checked.

---

## Test runs

### `node verify.js`

```
=== 0. Checksums (data/CHECKSUMS.txt vs actual file contents) ===
[OK  ] checksum: senders_aggregate.csv
[OK  ] checksum: pair_top.csv
[OK  ] checksum: cluster_per_address.csv
[OK  ] checksum: wrapper_by_contract.csv
[OK  ] checksum: funder_outgoing.csv

=== 1. D1 total (all direct transferWithAuthorization events) ===
[OK  ] D1 event total from senders_aggregate.csv — computed 1603094, expected 1603094
    D1 total USDC volume: 1032700.13 (expected ~1,032,700.13)
    distinct senders: 186 (expected 186)
[OK  ] distinct sender count — got 186

=== 2. Headline: top payer->recipient pair is 68.55% of D1 ===
[OK  ] top pair event_count is the largest in pair_top.csv
[OK  ] top pair share ~= 68.55% — computed 68.55%
    pair: 0x2b4ee3387008e5ff1a9996fc8b48d2fd61389037 -> 0xe9030014f5dae217d0a152f02a043567b16c1abf, 1098919 events, 56027 distinct payment amounts

=== 3. cluster_per_address.csv matches the top pair and is evenly spread ===
[OK  ] cluster_per_address.csv has 20 rows — got 20
[OK  ] sum of cluster_per_address.csv == top pair event_count — sum=1098919, top pair=1098919
[OK  ] spread across the 20 addresses is < 1% (near-perfectly even) — computed spread 0.786%

=== 4. The 20 cluster addresses account for 91.33% of D1 events ===
[OK  ] cluster_per_address.csv addresses == ranks 2-21 by event count
[OK  ] cluster (ranks 2-21) share ~= 91.33% — computed 91.33%

=== 5. Rank-1 sender has a narrow recipient profile vs. the cluster ===
[OK  ] rank-1 unique_recipients is small (structural outlier vs cluster) — rank1 unique_recipients=4
[OK  ] cluster unique_recipients cluster tightly in the 400s

=== 6. Funder outgoing history: every recipient is inside the 20-address cluster ===
[OK  ] funder_outgoing.csv has traced transactions — 1801 rows
[OK  ] every funder recipient is one of the 20 cluster addresses — 20 distinct recipients, all in cluster
    traced 1801 outgoing transactions (this CSV states its own coverage vs. the funder's total nonce in CLAIMS.md/process/STAGE6-1.md — it is not claimed to be literally every transaction ever sent)

=== 7. Wrapper/other bucket ===
    105 distinct destination contracts, 39410 events total (expected 39,410 — see process/STAGE5-2.md for the full breakdown and contract verification)
[OK  ] wrapper bucket event total matches Stage 5.2 — computed 39410

=== summary ===
All checks passed. Every headline number reproduces from data/*.csv alone.
```

### Test suites

| File | Result |
|---|---|
| `stage2/tests.js` | 17 passed, 0 failed |
| `stage3/tests.js` | 8 passed, 0 failed |
| `stage5/tests.js` | 9 passed, 0 failed |
| `stage6/tests.js` | 13 passed, 0 failed |
| **Total** | **47 passed, 0 failed** |

`.github/workflows/test.yml` runs exactly these four suites plus `node verify.js` on every push/PR — so
"47 tests, running in CI" is correct, and 47 is the sum of the four suites only (`verify.js` is a
separate fast-path recomputation, not counted as a "test" in this total, and the repo's own docs never
call it one).

---

## Claim table

| # | Expected | Observed | Source | Verdict |
|---|---|---|---|---|
| 1 | Window/scope: 2026‑08‑03T00:00Z–08‑09T23:59:59Z, Base, USDC, direct EIP‑3009 `transferWithAuthorization` | Exact match: `process/STAGE2.md` states the window, `start_block 49462927`/`end_block 49765326` derived by binary search on block timestamp; `DEFINITIONS.md` D1 = "`AuthorizationUsed` event whose tx's top‑level selector is `transferWithAuthorization`" on the USDC contract | `process/STAGE2.md:11`, `DEFINITIONS.md:9-16` | PASS |
| 2 | 1,603,094 | 1,603,094 | `verify.js` check 1; `data/senders_aggregate.csv` sum; `stage4/definitions_output.json` D1.count | PASS |
| 3 | 1,098,919 = 68.55% | 1,098,919 / 1,603,094 = 68.5498...% → 68.55% | `verify.js` check 2; `data/pair_top.csv` row 1 | PASS |
| 4 | payer `0x2b4ee338…`, recipient `0xe9030014…` | Full addresses: `0x2b4ee3387008e5ff1a9996fc8b48d2fd61389037` → `0xe9030014f5dae217d0a152f02a043567b16c1abf`. Prefixes match exactly; truncation is a plain hex prefix, not misleading | `data/pair_top.csv` row 1 | PASS |
| 5 | 20 | 20 rows in `cluster_per_address.csv`, confirmed independently as ranks 2–21 by event count in `senders_aggregate.csv` | `verify.js` checks 3–4 | PASS |
| 6 | min 54,777 / max 55,209 / sum 1,098,919 | min 54,777, max 55,209, sum 1,098,919 | `data/cluster_per_address.csv` (computed directly) | PASS |
| 7 | 0.79%, defined as (max−min)/mean | Computed spread = (55,209−54,777)/(1,098,919/20) = 0.7862% → rounds to 0.79%. Definition confirmed to be exactly `(max-min)/(sum/count)*100` in `verify.js` line 67 | `verify.js:67-68` | PASS |
| 8 | 1,464,167 = 91.33% | 1,464,167 / 1,603,094 = 91.3338% → 91.33% (sum of ranks 2–21 event_count in `senders_aggregate.csv`) | `verify.js` check 4 | PASS |
| 9 | Jaccard 0.55 in‑cluster vs 0.006 outside, on payer sets, 65–160× baseline | `jaccard_from` (payer/`calldata_from` sets, NOT recipient sets) median in‑cluster = 0.5541, baseline (vs. rank‑23 outsider) median = 0.006068. `process/STAGE6-1.md` states explicitly "внутрикластерное пересечение выше базовой линии в 65–160 раз" (in‑cluster overlap is 65–160× baseline) | `stage6/stage6_1_jaccard.json`, `process/STAGE6-1.md:22-34` | PASS |
| 10 | Hourly correlation >0.9999 in‑cluster, negative baseline | In‑cluster: min 0.999942, median 0.999964, max 0.999991 (all >0.9999). Baseline vs. outsider: median **−0.219** (negative confirmed) | `stage6/stage6_1_hourly.json` | PASS |
| 11 | One EOA `0x022e8896…` funds all 20 | Funder = `0x022e88961effbfd1e5ecde0fbd89e7006d9b05ef`; `funder_ranking` shows exactly one funder for all 20 addresses, `resolved_count: 20`, `unresolved_count: 0` | `stage6/stage6_1_funding.json` | PASS |
| 12 | `funder_outgoing.csv`: 1,801 rows, 20 unique `to_address`, identical to the 20-cluster set, zero outsiders | Confirmed: 1,801 data rows (1,802 lines incl. header), `verify.js` check 6 confirms the 20 recipients are exactly the 20 cluster addresses with zero outsiders | `data/funder_outgoing.csv`, `verify.js` check 6 | PASS |
| 13 | "1,801 of 1,821 transactions traced"; is 1,821 about tracing coverage or outside recipients? | 1,821 = the funder's lifetime transaction count as of the full-history pull (`stage6/funder_outgoing_full.json`: max `nonce` = 1820, so total sent = 1821; 1,801 items were actually fetched). Direct inspection of the raw nonces shows **20 specific nonces are simply missing from the fetched set** (133, 143–152, 555–559, 901, 977, 1239, 1472) — scattered through the middle of the history, not clustered at the tip. This is a **collection/pagination gap**, not evidence of transactions to other recipients — but it also means the destinations of those 20 transactions are genuinely unknown, they were never fetched. CLAIMS.md's own hedge ("this address keeps sending top-ups, so both numbers grow over time") does not actually explain this gap, since the missing nonces are historical, not at the current tip. So: "1,821" = total lifetime tx count; "1,801 traced" = 98.9% coverage; the remaining 1.1% is an unexplained collection gap, not a demonstrated non-cluster recipient | `stage6/funder_outgoing_full.json` (direct nonce analysis) | PASS on the numbers; **the post's "No others" is not fully supportable** — see sentence review below |
| 14 | Post says "three" independent checks | The repository's own Stage 6.1 write-up (`process/STAGE6-1.md`) runs **four** checks against the cluster: Jaccard (#1), temporal/alternation ordering (#2), hourly correlation (#3), shared funding (#4). Three of the four (#1, #3, #4) are decisive for H1 (one mechanism). The temporal/alternation check (#2) is explicitly reported as **inconclusive** — "neither H1 in its literal form (strict round-robin) nor H0 is confirmed; a third pattern (random per-event dispatch) is observed." `METHODOLOGY.md` independently confirms this 4-check framing and specifically praises reporting the ambiguous 4th result rather than hiding it. CLAIMS.md's "three independent checks" bullet (item 1) only lists Jaccard/hourly/funding — consistent with the post — but omits any mention that a fourth check was run at all. The even split is **not** presented anywhere as an independent check; it appears only in the headline as the thing the checks explain, matching the post | `process/STAGE6-1.md` (full read), `METHODOLOGY.md:28-42` | **PASS on "not a fourth check" wording; PARTIAL on "three checks" — technically consistent with CLAIMS.md's own framing, but the post (like CLAIMS.md) omits that a fourth check exists and returned an ambiguous result** |
| 15 | 3,110 payers, 2,585 recipients, 138,927 events, 8.6% of D1, median 3 payments/payer/week | Numbers match exactly: `d1_excluding_cluster: {events: 138927, unique_payers: 3110, unique_recipients: 2585}`, `cluster_event_share_pct: 91.33...` (so non-cluster share = 8.6664% → "8.6%"). **But** the median of 3 is computed over **all of D1 (6,885 payers)**, not over the 3,110 non-cluster payers — `stage6/07_population_scale.js` computes `payments-per-payer distribution (whole D1)` as a separate query, and `process/STAGE6-1.md` explicitly labels it "весь D1" (the whole of D1). There is no reported median specific to the 3,110-payer excluding-cluster subset anywhere in the repo | `stage6/stage6_3_population.json`, `stage6/07_population_scale.js:30-37`, `process/STAGE6-1.md:216` | Numbers PASS; **attribution of "median 3" to the post-cluster-removal population is not supported** — see sentence review |
| 16 | Coinbase facilitator label, last tx 2026‑06‑03T20:07:23Z, block 46,863,948, ~4.05M tx, boundary confirmed both sides on archive state | Address `0xdbdf3d8ed80f84c35d01c6c9f9271761bad90ba6` labeled "Coinbase" in `known_facilitators.json`(matches "Coinbase: x402 Facilitator 1" per `process/STAGE3.md:103`); `stop_block: 46863948`, `stop_block_date_utc: 2026-06-03T20:07:23.000Z`, `final_nonce: 4046533` (≈4.05M); `boundary_check.boundary_confirmed: true`; `archive_check_nonce_at_block_1: 0` and `archive_data_looks_valid: true` confirm archive-node validity on both sides | `stage6/stage6_2_stop_block.json`, `process/STAGE6-2.md` | PASS |
| 17 | 267 of 1,603,094 = 0.017% | 267/1,603,094 = 0.01665% → rounds to 0.017% | `stage4/definitions_output.json` D2.count=267; `DEFINITIONS.md` | PASS |
| 18 | 56,027 distinct payment values | `distinct_value_count` = 56,027 for the top pair | `data/pair_top.csv` row 1; `verify.js` output | PASS |
| 19 | 47 tests total, running in CI | 17+8+9+13 = 47, confirmed exact sum; `.github/workflows/test.yml` runs all four suites plus `verify.js` on push/PR | test suite runs above; `.github/workflows/test.yml` | PASS |
| 20 | 20/20 random block sub-ranges matched; relation to 1,642,534 vs 1,603,094 | `process/STAGE2.md`: 20 stratified random ~500-block sub-ranges, fresh `eth_getLogs` query, "total fresh RPC count across samples: 42913 / total DB count across same ranges: 42913 / ALL RANGES MATCH: true." This check validates **1,642,534** — the *raw* count of every `AuthorizationUsed` event in the window, before any selector filtering (`process/STAGE2.md:29`). It does **not** directly validate 1,603,094 (D1), which is a *subset* of 1,642,534 restricted to the `transferWithAuthorization` selector only. Reconciliation: 1,603,094 (D1, transferWithAuthorization) + 30 (receiveWithAuthorization, `process/STAGE3.md:52`) + 39,410 (wrapper/other-selector bucket, confirmed in `verify.js` check 7) = 1,642,534 exactly. CLAIMS.md's own item 9 already states this precisely ("the base event count (1,642,534) is reproducible... What this does NOT mean: that this confirms attribution to x402"). The post's final paragraph places "Completeness rechecked... 20 of 20 matched" directly after presenting 1,603,094 as the headline figure, without noting that the recheck validates the *broader, pre-filter* count, not D1 itself | `process/STAGE2.md`, `process/STAGE3.md:47-58`, `verify.js` check 7, `stage4/definitions_output.json` | Numbers PASS; **the post's placement conflates what the 20/20 recheck actually validates** — see sentence review |

---

## Discrepancies A and B — resolved with arithmetic

### A. "~73,000 events each" (FINDINGS.md) vs. 54,777–55,209 (CLAIMS.md / `cluster_per_address.csv`)

These are **two different quantities for the same 20 addresses**, not a contradiction:

- `data/senders_aggregate.csv`, sorted by `event_count`, ranks 2–21 (the 20-address cluster) range from
  **72,988 to 73,412** events — this is each address's **total** activity across the entire D1 dataset,
  matching FINDINGS.md's "~73,000 events each" exactly.
- `data/cluster_per_address.csv` gives **54,777–55,209** per address — this is each address's activity
  restricted to **only the single dominant payer→recipient pair** (`0x2b4ee338…`→`0xe9030014…`), which is
  what CLAIMS.md's headline and the post are describing.

Arithmetic check on one address (`0x8f5cb67b49555e614892b7233cfddebfb746e531`): total activity = 73,412;
activity for the top pair only = 55,062. Difference = 18,350 events this same gas‑payer address spends
on *other* counterparties (consistent with `process/STAGE5-3.md`'s "~400+ unique recipients per cluster
address" — the top pair is not the only thing each address does).

Aggregate check: sum of cluster_per_address.csv (top-pair-only) = 1,098,919. Sum of the same 20
addresses' *total* activity (senders_aggregate.csv ranks 2–21) = 1,464,167. Difference = 365,248, spread
across 20 addresses ≈ 18,262/address — consistent with the single-address example above.

**Conclusion**: not an error in either document. FINDINGS.md describes whole-cluster activity;
CLAIMS.md/the post describe the single-pair subset of that same cluster. Both numbers are independently
correct for what they measure.

### B. "$80–92 for the extreme case on 80k events" (FINDINGS.md) vs. cluster median $0.011 / mean $0.091 / max $780 (CLAIMS.md claim 2)

Not a contradiction — FINDINGS.md's "$80–92... on 80k events" refers to a **different address entirely**:
the rank‑1 gas‑payer (`0x7f72a02c682e908d46a5677fe937cdb612d94a3b`), which has 80,521 events and $92.064
total USDC volume, and only **4** unique recipients (`data/senders_aggregate.csv` row 1). `verify.js`
check 5 explicitly treats this address as a **structural outlier excluded from the 20-address cluster**
("rank-1 unique_recipients is small — structural outlier vs cluster"). It is not one of the 20 cluster
addresses (which are ranks 2–21).

Recomputing the actual cluster's (ranks 2–21, whole activity, 1,464,167 events) total USDC directly from
`senders_aggregate.csv`: **$133,811.82** total → mean = $133,811.82 / 1,464,167 = **$0.09139/event**,
matching CLAIMS.md claim 2's stated mean of $0.091 almost exactly (independent cross-check; exact
median/p90/p99/max require `db.sqlite`'s per-transaction `calldata_value` column, which is
**UNVERIFIABLE-HERE** — `stage6/08_heavy_tail.js` fails with "no such table: tx_meta" without the
missing database).

**Conclusion**: FINDINGS.md's sentence structure is confusing — it embeds the rank‑1 outlier's numbers
inside a parenthetical that immediately follows a clause about "the cluster," inviting a misread that the
cluster itself only carries $80–92 of volume. The arithmetic shows the cluster's actual mean ($0.091/event
on $133,811.82 total) is consistent with CLAIMS.md, not with the $80–92/80k figure. **What the post may
not claim as a result**: it may not say or imply that the 20-address cluster is a low-total-dollar-volume
phenomenon; the post does not make this claim, so no violation there. But it should not cite "$80–92" as a
cluster characteristic if drawing further from FINDINGS.md in the future.

---

## Sentences in the post the repository does not fully support

1. **"Funding. ... Across its traced outgoing history — 1,801 transactions — it has exactly 20 unique
   recipients, and they are these 20. No others."** — True for the 1,801 transactions that were
   successfully fetched, but 20 of the funder's 1,821 lifetime transactions (1.1%) were never fetched at
   all (specific, scattered missing nonces — see claim 13). Their recipients are unknown, not
   confirmed-and-excluded. "No others" reads as a closed, total claim; the repository's own numbers show
   it is a 98.9%-complete claim with a genuine, unexplained gap, not a "the address keeps growing"
   situation as CLAIMS.md implies.

2. **"Now remove the cluster. What is left ... is 3,110 payers and 2,585 recipients across 138,927
   events — 8.6%. The median payer made three payments in the week."** — The "median of three" is
   computed by the repository over **all of D1 (6,885 payers)**, not over the 3,110 payers remaining
   after the cluster is removed (`stage6/07_population_scale.js` runs this as a separate, whole-D1 query;
   `process/STAGE6-1.md` labels it explicitly "весь D1" — the whole of D1). By placing this sentence
   immediately after describing the post-removal population, the post attributes a whole-D1 statistic to
   the narrower, cluster-excluded population. The repository does not state (and this review could not
   independently verify without the missing database) what the median is for the 3,110-payer subset
   specifically — it could be the same or could differ.

3. **"Every number above recomputes from the repository in one command. 47 tests in CI. Completeness
   rechecked by requerying 20 random block subranges against a fresh node — 20 of 20 matched."** — This
   closing paragraph sits directly under the 1,603,094 headline number, but the 20/20 sub-range recheck
   (`process/STAGE2.md`) validates the raw, pre-selector-filter event count (1,642,534), not D1
   (1,603,094) specifically. CLAIMS.md's own item 9 is careful to say this recheck confirms "the base
   event count (1,642,534)," not D1. The post's placement invites the reader to believe the headline
   number itself was independently re-queried against a fresh node, when the independent re-query
   actually covers a superset of it (D1 is then produced by a selector filter applied on top, which was
   *not* independently re-verified against a second live query — it was verified for internal consistency
   via `verify.js`'s CSV-vs-checksum checks instead).

4. **"Three independent checks that the 20 are one mechanism, not 20 businesses. None contradicted."**
   — Technically consistent with CLAIMS.md's own "three independent checks" framing (item 1), so this is
   not a fabrication. But the repository actually ran a fourth check against this same cluster (temporal/
   alternation ordering, `stage6/02_temporal_pattern.js` + `03_periodicity_check.js`) whose result is
   explicitly reported as ambiguous — neither confirming the literal H1 prediction (strict round-robin)
   nor H0 (independent operators), but a third, separately-explained pattern. `METHODOLOGY.md` treats
   disclosing this ambiguous result as a point of intellectual honesty ("a check that can't fail is
   worthless; this one did something in between, and that's what got written down"). Neither CLAIMS.md
   nor the post mentions that this fourth check exists at all. It didn't *contradict* the finding
   (so "none contradicted" survives literally), but a reader of the post has no way to know a fourth,
   inconclusive check was run and omitted from the "three checks" framing.

No other sentence in the post — including the window/scope description, the registry-match paragraph,
the facilitator-silence paragraph, the "what I do not conclude" section, and the closing methodology
claims about non-attribution — overstates or contradicts anything found in the repository.

---

## Anything in the repository that would strengthen the post and is currently missing

- **The 65–160× Jaccard range and its exact basis** (`process/STAGE6-1.md`) is stronger and more precise
  than what the post conveys — the post already cites it correctly, but doesn't mention the very tight
  190-pair range (0.526–0.577 in-cluster vs. 0.0043–0.0072 baseline) that makes the finding especially
  hard to explain by chance.
- **The falsification criteria stated explicitly in `METHODOLOGY.md` rule 4** ("different gas-funding
  sources for even a few of the 20 addresses... would have overturned this") would strengthen the post's
  credibility if cited — it shows the checks were designed to be capable of failing, not just to confirm.
- **The funder's own characterization** (`process/STAGE6-1.md` "Проверка 4" sub-section): the funder EOA
  is untagged, unverified, non-contract, has fixed top-up amounts (0.02 / 0.002 / 0.0002 ETH), and has
  been actively re-funding as recently as the report's own generation date — this is a much stronger
  "not an exchange/faucet" argument than the post's one-line mention, and is currently unused.
- **The 8.23-of-20 average payer overlap figure** (`process/STAGE6-1.md`'s corrected arithmetic:
  "средний плательщик кластера задевает 8.23 из 20 адресов") is a vivid, easy-to-grasp number that
  directly supports "one mechanism, not 20 businesses" and is not currently in the post.
- **The explicit correction history** (`process/STAGE6-1.md`'s note on the spread being corrected from
  "<0.5%" to the current 0.79% after `verify.js` caught a manual transcription error) is a strong,
  citable demonstration of the project's own error-catching process — currently unused, and directly
  relevant to a reader's trust in the pipeline.
- **Disclosure of the fourth (inconclusive) cluster check** would pre-empt exactly the kind of scrutiny
  this review applied — mentioning it and why it doesn't change the conclusion would make the post's
  "none contradicted" claim airtight instead of merely defensible.
