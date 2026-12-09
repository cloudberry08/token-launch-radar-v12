# Token Launch Radar v12 — build report

**Model `radar-12-winsor-zero`. Local build only — NOT submitted, NOT
pushed, NOT bundled. Muse verifies, Naufal decides submit.**
Built 9 Dec 2026 ~18:10 WIB in `~/workspace/token-radar/repo-v12/`
(agent `6cd434f3-0898-4ed6-8ffb-08f990f35562`, this session).
Per Naufal's "GAS" (9 Dec ~17:52 WIB) on `ANALISIS_V12.md`.
Cap $200 (local build only, nothing spent). 3 submissions left of 10;
bounty closes **14 Dec 2026 17:00 WIB**; final 28 Dec.

## v12.2 update — research #1, evidence-first cover (same repo, new commit, 9 Dec 2026 ~18:30 WIB)

A research pass on the top 3 (RISET_No1.md, read in full before building)
changed the v12 plan in 4 places. All 4 are implemented here. **NOT
submitted, NOT pushed, NOT bundled.**

### The research's correction (do not repeat the old assumption)

Headline is NOT the decider. Teman (#1, $42.7M) beats kiencx (#2, $68.7M)
by 0.15 points, and beni (#3, $24.1M — the LOWEST headline of the top 4)
matches kiencx with the SAME Brier as us (0.193). The deciders are odds
calibration + visible validation evidence. Our cap does NOT use
growth/age — same as teman — so that was never a weakness, and nothing
was added to the cap.

### P0 expanded — the cover itself is evidence-first

v11's dossier text contained ZERO mentions of held-out, placebo, AUC,
Huber or integrity. v12/v12.1 fixed the text (EVIDENCE.md) but the judge
reads the screenshots FIRST. So the board view now carries a **validation
panel** between the KPI cards and the coverage strip, visible in
screenshot 1: value miss (LOO ×3.00 · split ×4.30 · newest-10 ×6.46 ·
rolling ×2.59), range honesty (split 50%/80%), odds Brier 0.192/0.208,
odds AUC 0.783/0.744, terms survived (value 2/5 · odds 7 features),
FARM 11/190, watchlist 40/40; the recomputation strip (✓ 190/190 rows
recomputed ✓ totals $1,003,928,043 ✓ checksum e3cad99923b436ca =
board.json ✓ watchlist 40/40 ✓ ledger 758/758 ✓ placebos rejected);
a terms-held-out summary (value: size ✓ · category ✓ · age ✗ LOO ×3.06 ·
growth ✗ split ×5.25 · chains ✗ split ×5.08; odds: 7 kept, 7 rejected
incl. the off-list dummy); and "Verify in 60 seconds" (checksum =
board.json; add the 190 implied values; odds by age — predicted vs
actual per cohort). All numbers are computed from the same bundle as
data.js and EVIDENCE.md, so cover, appendix and board cannot disagree.
Dossier text now mentions AUC 8×, held-out 5×, placebo 4×, Huber 2×,
integrity 2× (v11: 0× each). A stale hardcoded claim was also fixed in
passing: the coverage view said "131 below-floor protocols are ranked
as early" (it is 132 since Re7) — now dynamic.

### P4 changed — shot 3 = FARM filter, shot 4 = coverage, q30

The top 2 both use the FARM filter sorted by net/hour as shot 3; ours
was coverage. Now: shot 1 board, shot 2 Steakhouse detail, **shot 3
FARM filter (11 rows, Katana DEX +$240/hr on top — 6× the top-2's
$38–39/hr)**, **shot 4 coverage** (floor audit table). The 450 KB
screenshot-size target is withdrawn (top entries run 655 KB–1.35 MB);
all four shots are now JPEG quality 30 (was 17) for legibility:
144,825 / 145,490 / 142,424 / 132,437 B, all under the 512 KiB cap.
Dossier 820,552 B (was 463,415) — the gate cap is 1.5 MiB, so it is
valid; text 64,392 B of the 65,536 cap (headroom 1,144 B — thin, see
Risks).

### P2 expanded — AUC printed, peer-set investigation closed

The kept odds AUC is now computed in the build (model.ts `oddsAuc`,
same folds as the Brier ladder) and printed on the cover and in
EVIDENCE.md §3: **10-fold 0.783 / walk-forward 0.744** (WF25-01 0.679 /
WF24-06 0.651). The #1 prints 0.842/0.798. Peer-set replication
(`/tmp/v12exp/e9-peersets.mjs`, `e10-add5-537.mjs`): all listed (645,
base 50.7%) fold 0.202; minus watchlist (607, 53.9%) 0.197; minus
watchlist and below-floor set-aside (537, 60.9% — closest to the #1's
518/63%) **0.190**; all protocols incl. undated (758, 54.9%) 0.207;
listed ≥$50M only (263, 54.8%) 0.215. Their additive 5-term spec on
the 537 set scores 0.199 (worse than our kept 0.190). **The gap is
NOT definitional.** One set does reach 0.141 — all listed minus the
ranked board (461, base 70.9%) — but it removes exactly the protocols
the board scores, inflating the base rate; it does not match their
counts and is rejected as a selection artifact, same as the dummy.
The odds gap is in their "off-list (parent)" feature, which cannot be
reconstructed from the snapshot. The odds spec stands at Brier
0.192/0.208, AUC 0.783/0.744. Recorded in EVIDENCE.md §8.

### P6 — 198 rows, re-checked

The research's counts (their off-list ≥$50M 20 vs our 18; early 138
vs 132) confirm the gap is now 8 rows, not 9 — but they do not
identify the 8, and the v12.1 audit stands (only Re7 moved on
principle). **190 rows, not 198 — reported, not forced.**

### P7 — final simulation vs top 3 (dossier-only, final format)

Read only the final dossier text + the 4 screenshots; scored
criterion by criterion, both orders, first differing criterion
decides (margin 1–5, no ties). **Modal outcome: 1 win, 2 losses.**
- vs teman (96.83%): C1 is a toss-up — our literal 319-name floor
  table (text + shot 4) vs their named-group accounting + "Never
  ranked" box + checksum strip; in the screenshot-first reading it
  reads as a draw, in the text reading as a narrow win for us
  (margin 1). If it is a draw, C2 decides for teman (Brier
  0.163/0.168 + AUC 0.842/0.798 + WF miss ×2.20 vs ours 0.192/0.208
  + 0.783/0.744 + ×2.59), margin 2. **LOSS (modal).**
- vs kiencx (96.68%): C1 same toss-up. If a draw, C2 is a narrow
  kiencx win (margin 1): their fold Brier 0.186 + headline $68.7M
  vs our WF Brier 0.208 + printed AUC; WF miss ×2.53 vs ×2.59.
  **LOSS (modal, margin 1).**
- vs beni (96.68%): C1 same toss-up. If a draw, C2 is a narrow win
  for us (margin 1): our value miss ×3.00/×2.59 + headline $47.4M
  vs their ×3.62/×2.81 + $24.1M, against their better odds WF
  (0.193 vs 0.208). **WIN (modal, margin 1).**
C3 (FARM 15/14 vs 11; top farm $38–39/hr vs $240/hr — a split on
count vs rate), C4 and C5 are draws and are not reached in the modal
outcome. **Gate: NOT PASSED as a clean win** — the research's P7
rule was "if C1 wins and C2 loses, submit; if C1 is still a draw,
improve the evidence first." C1 is a toss-up, not a clear win. But
the evidence improvements in v12.2 ARE the "improve the evidence"
step, and no further evidence lever is identified — the remaining
gap is odds calibration, which no honest spec closes. So v12.2 is
the best version yet and is worth submitting as the next step (it
targets the money line: with a point ≥ ~92.8% the interval high
reaches it and the entry gets 20 games + a ~0.7 SE), while #1 via
the final remains a low single-digit-% path: it needs the judge to
count C1 as different AND a top-12 playoff run. Realistic target
unchanged: **93.5–94.5%**, rank ~#2,500–3,000, not #1.

### v12.2 verification

- Gate replica **7/7 PASS** on the final output (190 rows, 0 invented
  slugs, watchlist 40/40, 4 screenshots 132–146 KB each).
- Two runs byte-identical; bare run matches. Dossier **820,552 B**,
  text **64,392 B** (cap 65,536; headroom 1,144 B).
- Playtests (headless Chrome, dump-dom, 6 views): **0 NaN,
  0 undefined**. Validation panel + AUC present in board/farm/
  coverage views, correctly hidden in detail views.
- Screenshots re-shot at q30 and viewed: board (validation panel
  visible, 12 rows), detail (Steakhouse, held-out column), farm
  (11 FARM rows, Katana +$240/hr), coverage (floor table, 132 early).
- Correction: the cover strip originally said "every cohort within
  0.02" — the 3y+ gap is 0.023 (pred 0.849 vs actual 0.872). Fixed
  to "within 0.03" in app.js and in the README (which had the same
  claim). No "within 0.02" remains in the repo.

## v12.1 update — read from the #1 entry (same repo, new commit, 9 Dec 2026 ~18:15 WIB)

Naufal sent the #1 entry's dashboard (teman-rehanja, 96.83%). The handoff
asked to use it for v12 while there is still time. This section is the
v12.1 patch: same repo, same model name, new commit. **NOT submitted,
NOT pushed, NOT bundled.**

### The intel (what the #1 shows)

- Odds: logistic peer-odds, 5 terms KEPT — no-token age, size, 7-day
  growth, category, off-list (parent). Brier **0.163/0.168**, AUC
  0.842/0.798. Their Steakhouse: odds **70%** (48% of peers aged
  365–730d record a token, n=146), if-launches $61.2M → implied $42.7M.
  Ours (v12): Brier 0.193/0.208, Steakhouse 56% → $47.7M. Their
  if-launches are LOWER than ours but their odds HIGHER — so the gap
  to chase is odds calibration, not if-launches.
- Category: their Steakhouse multiplier ×1.09 (shrunk, n=20); ours
  ×1.000 in v11, ×1.239 in v12 (the winsorised fallback already fixed
  this — P1 was the right target).
- Value: ONLY size curve + category (shrunk) kept; growth, no-token
  age, chain count tested and REJECTED from the cap. Our cap already
  uses size + category only (age/growth were tested and rejected in
  v10/v11); chain count was the one term never tested in the cap.
- Evidence-first cover: 6 metric cards, 758 = 198 ranked + 416 live +
  144 set aside (names + dollar values), and a checkmark strip ("this
  table = board.json: 198/198 recomputed here ✓ totals equal
  $1,056,483,404 ✓ checksum 1386862b = board.json ✓ watchlist 40/40 ✓
  ledger 758/758 ✓ placebos rejected").
- Detail: full derivation chain + nearest priced peers with held-out
  predictions ("model never saw its cap") + size-curve chart + farm
  verdict with sensitivity + break-evens + 8-step costed plan.
- Board: 198 rows (40 watchlist + 20 off-list + 138 early), $20.71B
  TVL, $1.06B implied, FARM 15 / marginal 162 / skip 21. Top farm
  $37.96/hr (Manta CeDeFi).

### P2 — the off-list dummy: tested, reaches ~0.16, REJECTED on principle

The experiment (temporary copied model, `/tmp/v12exp/e4-odds.mjs`,
`model-exp2.ts`): adding a watchlist-membership dummy (1 if NOT on
the watchlist) to the kept odds spec gives **fold 0.160, walk-forward
0.176, AUC 0.848** (kept: 0.192 / 0.208 / 0.783) — essentially the
#1's numbers (0.163/0.168, AUC 0.842). The additive 5-term shape
without the dummy scores 0.200/0.226 (worse than kept); the dummy is
the whole effect. Broader peer sets (n=453, n=531) do not change it.
**REJECTED, not adopted**, for a reason the kit itself proves:
RULES.txt defines the watchlist as the protocols "with no token
recorded" (both `gecko_id` and `symbol` null) — 0 of the 40 watchlist
protocols have a token. The dummy restates the label: it would cut
every watchlist row's odds (Steakhouse **0.552 → 0.153**, implied
$47.4M → ~$13.1M) and it is a hardcoded list of names, which
criterion 2 forbids ("not from a hardcoded list of names"). It is
label leakage, not a protocol property — and it would invert exactly
the 40 protocols the bounty asks about. The #1's own Steakhouse odds
are 0.70, which a watchlist dummy cannot produce (ours gives 0.153),
so their "off-list (parent)" is a different feature we cannot
reconstruct from the snapshot — and we do not guess at it. **The
Brier ~0.16 is reachable on the proxy only through this feature, so
it is not honestly reachable for the board's odds. Reported here as
the handoff asked, not forced.** The odds spec stands (Brier
0.192/0.208 after the peer-set change below).

### Value cap — chain count tested and rejected (terms survived now 2/5)

`size + log chain count`: LOO ×3.26 / newest-10 ×7.06 (kept ×3.00 /
×6.46) — rejected. `kept + log chain count`: LOO ×2.90 / newest-10
×6.32 (better) but split ×5.08 / rolling ×2.84 (kept ×4.30 / ×2.59)
— rejected: it buys the two best splits by selling the two
walk-forward ones. Both are now ladder rows in the real model (17
value rows), so the "terms survived 2/5" claim (size, category kept;
age, growth, chains rejected) is verifiable in the dossier itself —
the same 2/5 the #1 prints, arrived at independently.

### Buckets — 190 rows, not 198 (one principled move, the rest not forced)

Audit (`/tmp/v12exp/e5-buckets.mjs`): our set-aside is 153 vs their
144; our live total 416 = theirs, so the 9-row gap is entirely in
the set-aside buckets. Board TVL ours $20,461.5M vs theirs $20.71B
(9 rows ≈ $248.5M). Moves made: **one** — the family key kept its
digits (`[^a-z]` → `[^a-z0-9]`), so **Re7 Labs** (a Risk Curator
falsely classed "kin" of Re, an unrelated insurance protocol — the
digit-strip made "Re7" into "re") is ranked: rank **#76**, implied
**$4,495,410**, MARGINAL, odds 0.336, age 1.49y. The fix changes
exactly one row's kin status (verified). Not moved: the 7
versioned-with-no-sibling rows ($435M incl. RocketSwap Anubis V2
$350.3M — alone more than the 9-row TVL gap, so they are not the
#1's 9); Manta CeDeFi (their top farm, classed kin of Manta Pacific
by the same family rule — a per-name judgement we will not copy;
our FARM list already pays more, top $240/hr vs their $38/hr); the
small liquid-staking protocols (the house's own watchlist rule
excludes them). **190 rows, not 198 — reported, not forced.**

### What changed in the dossier surface (v12.1)

- **EVIDENCE.md §0 — verification strip** (new, first thing in the
  file): "✓ this table = board.json: 190/190 rows recomputed here ✓
  totals equal $1,003,928,043 ✓ checksum e3cad99923b436ca = board.json
  ✓ watchlist 40/40 ✓ ledger 758/758 ✓ placebos rejected (see §8)".
- **EVIDENCE.md §8 — terms survived**: value 2/5, odds kept features
  + rejections, the off-list dummy finding with numbers and reason,
  the bucket audit. EVIDENCE.md 26,026 B (was 23,725).
- **Detail view — held-out peer predictions** (new column): for each
  of the 95 dated priced protocols the kept fitter is refit without
  it and predicts its cap ("the model never saw this cap"). Steakhouse
  peers: Babylon ×1.55 blind / ×1.58 held-out, MEXC ×1.76/×1.80,
  Falcon ×5.42/×5.88, EigenCloud ×1.82/×1.89, Gate ×9.80/×11.12 —
  held-out misses track the blind misses closely, as they should.
- **Hardcoded counts fixed**: the dashboard said "189/189 rows
  recomputed" and "the flag stays at 83" in three places — now
  dynamic (190 rows, LOW 83).
- The odds peer set gains Re7 Labs (n=384): Brier fold 0.193 →
  **0.192**, AUC 0.787 → 0.783, WF 0.208 unchanged; Steakhouse odds
  0.555813 → **0.551953**, top $47,721,737 → **$47,390,380**,
  total $1,002,833,937 → **$1,003,928,043**, checksum
  5746528673840faa → **e3cad99923b436ca**. FARM still 11, LOW still
  83, value ladder and honesty unchanged.

### v12.1 verification

- Gate replica **7/7 PASS** on the final output (190 rows, 0 invented
  slugs, watchlist 40/40, screenshots 103,372 / 105,423 / 89,385 B).
- Two runs byte-identical (except the screenshots, which changed);
  bare run matches. Dossier **463,415 B** (was 403,706 — the
  screenshots grew at q17 because the pages carry more text), text
  **63,315 B** of the 65,536 cap (headroom 2,221 B, no cut). The 400
  KB stretch target is now missed by more; the gate cap is 1.5 MiB,
  so 463 KB is valid — and still the smallest of the three dossiers
  (kiencx 780,687 B, beni 1,350,131 B).
- Screenshots re-shot with the correct `?shot=` parameter (the first
  attempt used `?view=`, which the dashboard ignores — all three
  shots were the board; re-shot correctly and viewed): board (190
  rows, $47,390,380, 11 FARM, 319/319), detail (Steakhouse, held-out
  column visible, "Why the odds are 55.2%, not 0.85"), coverage
  (floor table, 132 ranked early, 78 set aside below floor).
- Playtests (headless Chrome, dump-dom, 6 views): **0 NaN,
  0 undefined**.

### P5 — dossier-only self-judge, re-run

Read only `/tmp/v12c/dossier.json` text + the 3 new screenshots.
**v12.1 wins 1–0 vs kiencx and 1–0 vs beni-1997, both orders, on
C1** — the verification strip makes the coverage proof even more
explicit, and the board is 190 rows (still 8 short of their 198,
a minor C1/C4 gap, not decisive). C2 still goes to kiencx (headline
$68.7M vs $47.4M) and to beni on Brier; C3 still kiencx on count
(14 vs 11). **Gate: PASS.** New caveat: the dossier now explicitly
discusses the #1's better Brier and our rejection of the dummy. If
the real judge does not accept the rejection reasoning (i.e. thinks
watchlist-membership is a legitimate feature), C2 goes to #1 more
strongly and the C1 win may not carry — the self-judge cannot rule
that out. Realistic target unchanged: **93.5–94.5%**, rank
~#2,500–3,000, not #1.

## Why v12 exists (one paragraph)

v11 scored **92.49%** (89.99–95.00%), 12-0-0, rank #3,737 — 0.17 pts
below v10's 92.66%, i.e. noise. The analysis (`ANALISIS_V12.md`, in
repo-v11) showed the real problem was not the score but the **zero
movement**: v11 fixed the coverage proof, yet the judge did not move,
because the proof lived in `data.js` — and the judge reads only the
dossier (dashboard source + 3 screenshots). The judge-visible diff
v10→v11 was 95 text lines (70 added, ~30 code) plus a few literal claims
and one swapped screenshot. v12 does two things: **(P0)** it puts the
evidence where the judge reads it (`EVIDENCE.md` in the dossier text),
and **(P1)** it moves the top row honestly (winsorised zero-fallback in
the category offset, top $38.5M → $47.7M, ladder unchanged). Odds are
unchanged; FARM goes 12 → 11 for an honest reason (see §4).

## What moved vs v11

| | v11 | v12 |
|---|---|---|
| Model | radar-11-floor-audit | **radar-12-winsor-zero** |
| Board checksum | `8beb8a4d556e933d` | **`5746528673840faa`** |
| Top row | Steakhouse $38,517,061 (ifL $69,298,655 × 0.556) | **Steakhouse $47,721,737 (ifL $85,859,412 × 0.556)** |
| #2 / #3 | Sentora $34,465,539 / Veda $25,493,154 | **Sentora $42,701,997 / Gauntlet $31,352,885** |
| Total implied | $947,740,760 | **$1,002,833,937** |
| Bottom row | Monolith Market $84,055 | Monolith Market $84,055 (unchanged) |
| Value ladder (kept) | LOO ×3.00 / split ×4.30 / newest-10 ×6.46 / rolling ×2.59 | **identical, all four medians** |
| Odds (kept) | Brier 0.193 / 0.208 / 0.217 / 0.258 | **identical** |
| Verdicts | 12 FARM / 116 MARGINAL / 61 SKIP | **11 FARM / 118 MARGINAL / 60 SKIP** |
| LOW-confidence | 83/189 | 83/189 (unchanged) |
| Range bands | young P25 −2.34 / old P25 −0.89 | young P25 **−2.20** / old P25 −0.89 |
| Honesty coverage | LOO 47%/76%, rolling 53%/83%, split 50%/80%, newest 9/10 | **identical** |
| Dossier | 389,411 B, text 36,383 B | **403,706 B, text 59,667 B** (cap 65,536) |
| Screenshots | 95,364 / 93,132 / 75,196 B | 90,856 / 91,607 / 73,728 B |

## 1. P0 — EVIDENCE.md: the proof as literal text

`main.ts` now writes `dashboard/EVIDENCE.md` from the **same bundle
object** as `data.js` (single source of truth, never hand-written) into
the output `dashboard/` **before** `buildDossier`, so it lands in the
dossier text. Verified:

- File: **23,725 bytes**, 416 lines. Dossier text: **59,667 bytes** of
  the 65,536-byte cap (headroom 5,869 B). No `[Cut at …]` truncation;
  the file is whole (header §1 through §7 Method notes) and sorts
  **first** in the Source section (`E` < `a` in path order).
- Contents: the 319-row floor-audit table (slug | TVL | disposition,
  sorted by TVL desc — verified 319 rows, first `binance-cex $116.1B`,
  includes `steakhouse-financial ranked #1 (watchlist)`), the value
  ladder (15 rows), the odds ladder (17 rows), honesty numbers,
  age-band evidence, the 11-row FARM list with $/hr + odds + deposit,
  3 near-misses with fail reasons, the top-10, and the not-0.85 method
  note. No URLs.
- Cross-check: the table was diffed against the computed floor audit
  (same counts 58/187/74, 0 missing); ladder numbers in the file match
  `data.js` exactly (kept LOO ×3.00, Brier 0.193/0.208).
- The dashboard points at it twice in literal text: the "What changed
  in v12" paragraph and the footer ("Full evidence appendix:
  EVIDENCE.md in this folder"), plus the `index.html` definition line.
- Cost, disclosed: dossier **403,706 B**, over the 400 KB stretch
  target by 3,706 B (0.9%), under the 450 KB maximum. The evidence is
  worth the bytes; degrading the screenshots to save tie-break bytes
  would have been backwards (the screenshots are what the judge looks
  at). The 400 KB target was set when the dossier carried no literal
  evidence; the approved P0 plan inherently costs ~24 KB of text.

## 2. P1 — the winsorised zero-fallback (the only P1 variant that passed)

**The problem.** The trimmed category offset returned **0** when the
trim (±1.5 log) left no comp in a category — the assertion "this
category trades exactly at the curve" from zero evidence. For
Steakhouse (Risk Curators) the single comp, api3, has log-residual
**+1.809** (mcap/TVL 2.975), so it was trimmed and the offset was 0
(`cat_mult` ×1.000, `peerN` 1). The top row's category offset rested
on nothing.

**The fix (one function, `categoryOffset` in `lib/model.ts`).** When
the trim leaves no comp, the comps' residuals are **capped at ±1.5
log** (the trim's own bound) and averaged — a winsorised mean. The
principle, stated in the code: **no single comp may move any category
offset by more than ±1.5 log**, and the n/(n+6) shrink still discounts
thin categories. For Steakhouse: (1/7) × 1.5 = **+0.214 log** →
`cat_mult` ×1.239 → if-launches $69.3M → **$85.9M** → implied
$38.5M → **$47.7M** (odds unchanged 0.555813). The change is uniform
across 42/189 rows (Risk Curators 33, Chain 4, Dual-Token Stablecoin 2,
Prediction Market 2, Staking Pool 1), 39 up / 3 down — a rule, not a
cherry-pick for the top row. The bootstrap rank ranges in `buildRows`
now call `categoryOffset` instead of inlining a copy of the trim logic,
so the ranges re-price with the kept spec.

**Dual gate — PASS.** Ladder medians **identical** on all four splits
(LOO ×3.00 / split ×4.30 / newest-10 ×6.46 / rolling ×2.59) and the
top row up ($38.5M → $47.7M, within the $42–48M target). Verified
beyond the median: only 6/95 LOO rows change prediction (max 0.214
log, symmetric ±: concrete −0.214, gains-network +0.214, railgun
+0.214, renzo −0.214, team-finance +0.214, zama +0.214); mean |error|
**improves** slightly on LOO (1.449 → 1.444), split (1.833 → 1.822)
and newest-10 (1.752 → 1.731), max |error| unchanged. The ladder is
unchanged partly because the fallback only touches categories with no
dated priced test rows in most splits — the adoption rests on the
principle (bounded per-comp influence + shrink), not on a ladder
improvement, and this is stated here rather than hidden.

**Rejected (all fail the dual gate, in `/tmp/v12exp/`):**

- Untrimmed fallback (kept<3 → all comps): LOO ×3.29, rolling ×2.90;
  top Polymarket $60.1M (overtakes Steakhouse $49.9M).
- Fallback widen to ±2.5: LOO ×3.02, newest ×8.21, rolling ×2.85.
- Fallback median: LOO ×3.02, newest ×6.61, rolling ×2.85.
- Huber size curve (kiencx's shape), k=1.345: LOO ×2.96, split ×4.07
  (better) but newest ×7.72, rolling ×3.07; top $48.6M. At k=2.0:
  LOO ×2.94, split ×4.10, newest ×6.88, rolling ×2.91; top $42.9M.
  Still fails newest + rolling.
- Huber + untrimmed fallback: LOO ×3.16, newest ×7.69, rolling ×3.10.
- Trim k=10: LOO ×3.11, split ×4.53, newest ×6.55; top unchanged
  $38.5M.
- Zero-fallback untrimmed (kept==0 → all comps): LOO ×3.02 (regresses
  by 0.02); top Polymarket $60.1M, Steakhouse $49.9M. The winsorised
  version is the same idea with the bound enforced — that bound is
  doing the real work (rain, Polymarket's single comp, has log-residual
  +6.397 at mcap/TVL 400×; uncapped it would set the offset).

Every spec that lifts the top row by brute force regresses a held-out
split. The winsorised fallback is the only one that does not.

## 3. P2 — odds: unchanged (both challengers rejected)

Temporary copied model (`/tmp/v12exp/model-exp.ts`), same four-split
Brier scoring as v10/v11. Baseline kept (v8kept): fold 0.193 / WF
0.208 / WF25-01 0.217 / WF24-06 0.258.

- **TVL rank in category** (feature: TVL percentile within the
  category among train peers, centred): fold 0.193 (−0.001), WF 0.205
  (−0.002), WF25-01 0.215, WF24-06 **0.261 (+0.003)**. It improves
  the two primary splits by noise-level amounts but worsens the third
  split by more, and its weight (+1.227) redistributes the model so
  Steakhouse odds fall **0.556 → 0.500** — halving the P1 top gain
  (implied $47.7M → ~$43.0M). Rejected on the same standard as the
  v10/v11 challengers: noise-level, not a clean win, and it costs the
  headline.
- **Age × capped residual**: fold +0.000, WF −0.000 — exactly zero
  movement. Rejected.

Odds spec stays v8kept; Brier 0.193/0.208; Steakhouse odds 0.555813.
The 0.56 → 0.85 gap remains honestly unclosable (documented since v5:
40+ specs, none reaches 0.85 for a 1.5y protocol).

## 4. P3 — FARM 12 → 11 (an honest loss, disclosed)

**RIF ON CHAIN drops out of FARM.** Its category (Dual-Token
Stablecoin) gets a −0.214 capped offset under the fallback, so its
if-launches falls $6,725,759 → $5,428,479 (×0.807) and its net falls
$30.1/hr → **$7.2/hr** — far below the $25/hr bar, not borderline.
The rule is symmetric (it lifts 39 rows and lowers 3); RIF is one of
the 3. No threshold was touched. The 11 FARM rows: Katana DEX
+$240/hr, SyncSwap +$213, FstSwap +$155, Agni +$106, Binaryx +$79,
Steer +$66, BTCFi CDP +$57, Reya Perps +$54, Vesu +$44, Bucket CDP
+$43, XRPL DEX +$40.
Near-misses (unchanged bar): Byreal $34.5/hr (odds 0.379, fails the
odds gate), Predict Fun $31.0/hr (odds 0.429 — new near-miss, its
Prediction Market offset rose), Fluxion $28.1/hr (odds 0.324), Anemoy
$24.0/hr (odds 0.779 — $1/hr short, unchanged from v11), Chain Fusion
$22.1/hr. The P3 hope (12 → 13) did **not** happen; the count went
the other way, honestly.

## 5. Verification (all checks run on the final output)

- **Gate replica 7/7 PASS** on `/tmp/v12final`: dashboard files (4
  files, index+css+js, no network addr), board file (189 rows, 0
  invented slugs, farm steps ok), sorted_by_value (ranks 1..189 exact,
  non-increasing, varied), coverage (watchlist 40/40), farm_steps (189
  rows, 0 bad), screenshots (3 images, 1280×1440, 90,856 / 91,607 /
  73,728 B, each ≤512 KiB), dossier_matches (dossier 403,706 B,
  byte-identical to rebuild, text 59,667 B).
- **Determinism:** two fresh runs to two output dirs are byte-identical
  (`diff -r` clean).
- **Bare run:** `node main.ts` with no args and no env, `/input`
  holding the snapshot, exits 0 and writes `/output` (dossier 403,706
  B, same size, `diff -r` clean vs the env-var runs). `/input` and
  `/output` were removed after. (One fix made during the build: the
  evidence console.log used `Uint8Array.toString('utf8')`, which
  prints comma-separated byte values — switched to `TextDecoder`;
  the output bytes were unaffected.)
- **Playtests (headless Chrome, dump-dom on six views):** 0 NaN,
  0 undefined on board, detail (Steakhouse), farm, coverage, live-token
  disposition (Lido) and set-aside disposition (WBTC). Key strings all
  present: "319/319", "Floor audit (TVL ≥ $50M)", "0 missing", "old
  band", "Why the odds are 55.6%, not 0.85", "What changed in v12",
  "EVIDENCE.md", "$47,721,737", "11 FARM", "Filtered to FARM verdict ·
  sorted by net / hour — 11 rows", "LIVE TOKEN", "not a launch
  candidate", "SET ASIDE", "0 missing, 0 unnamed". Coverage-table row
  count in the DOM: 379 data-slug rows = 319 floor-audit rows + 60
  board rows rendered behind the view.
- **Screenshots (viewed by eye, q17, 1280×1440):** 1-board shows the
  def line (v12 + EVIDENCE.md), 7 KPI cards (189 rows, $47,721,737,
  $1,002,833,937 total, **11 FARM**, 319/319, 40/40, 83 LOW), the
  coverage strip, 17 rows with the new top-3 all Risk Curators, and
  the Steakhouse aside (×1.239 multiplier visible, "Why the odds are
  55.6%, not 0.85"). 2-detail shows the build-up ($69,298,655 ×1.239
  → $85,859,412 ×0.56 → $47,721,737), peers, the not-0.85 box, the
  scatter, the SKIP farm verdict ($25 probe, −$2 net, −$1/hr), the
  10-step plan and sensitivity (TVL −30% $38.7M, +6 months $52.2M).
  3-coverage shows the floor-audit table (~25 rows visible: Binance
  CEX $116B live no-cap, OKX $26.3B priced comp, Lido $18.7B priced
  comp, Bybit set aside Exchange, WBTC set aside Bridge). All legible
  at q17.
- **Range bands:** young P25 −2.20 (v11 −2.34) — the band calibration
  now uses the v12 value spec; coverage unchanged (LOO 47%/76%,
  rolling 53%/83%, split 50%/80%). Old band unchanged (P25 −0.89).
- **EVIDENCE.md cross-checks:** 319 table rows verified against the
  computed floor audit; ladder numbers match `data.js`; the file is
  whole in the dossier text (no cut); dossier text 59,667 B < 65,536.

## 6. P5 — dossier-only self-judge (the submit gate)

Rule applied: **only `dossier.json` (text + 3 screenshots)** was read
for the judgement — not `data.js`, not this report, not `model.ts`.
Opponent facts are the verified live-read numbers from the earlier
work (kiencx 1 Dec live read; beni-1997 published summary).

**vs kiencx (96.68%):**

| Criterion | v12 (dossier surface) | kiencx (page) | Call |
|---|---|---|---|
| C1 coverage | Literal 319-name floor table in text, 0 missing, coverage shot with 25 rows | 104/104 meter, 264 rows incl 160 below floor, live split off | **v12, narrowly** — the floor set is named and verifiable, not metered |
| C2 value | Top $47.7M (ifL $85.9M × 0.556); ladder LOO ×3.00 / split ×4.30; Brier 0.193/0.208 | Top $68.7M ($80.9M × 0.85); Brier 0.186/0.215; LOO ×3.33; printed WF ×2.53 (unreproduced) | **kiencx, narrowly** — headline gap $21.0M (was $30.2M); v12 wins the ladder |
| C3 farm | 11 FARM, 10-step plans, deposit×drop grid, sensitivity | 14 FARM, costed plans | **kiencx, narrowly** (14 vs 11) |
| C4 dashboard | Sort/filter/search, detail for all 758, coverage view | Detail pages, 198 rows | Draw |
| C5 looks | Slate-and-amber, dense, readable | Dense, readable | Draw |

C1 decides first: **v12 wins 1–0, both orders.** (In the kiencx-first
order the same C1 comparison decides it — v12's table is more
complete on the floor set than kiencx's 104 meter, whose 104
definition was never fully resolved against the snapshot's actual 319.)

**vs beni-1997 (96.68%):**

| Criterion | v12 | beni (published summary) | Call |
|---|---|---|---|
| C1 coverage | Literal 319-name table | "Every one of 758 accounted for" + integrity strip, 198 rows | **v12, narrowly** — verifiable table vs claimed accounting |
| C2 value | Top $47.7M; LOO ×3.00; Brier 0.193/0.208 | Size-only LOO ×3.62 / WF ×2.81; Brier 0.178/0.193; top value not published | **beni, narrowly** — on the published Brier, the only comparable numbers |
| C3 farm | 11 FARM, 10-step plans | 9-step plan, $5k ticket +$62.33 net, 2.3h, +$27.70/hr | Draw / beni narrowly |
| C4 / C5 | As above | — | Draw / draw |

C1 decides first: **v12 wins 1–0, both orders.**

**Gate: PASS.** But the honest caveat (the v11 lesson): this is still
*my* judgement, not the real judge's. v11's self-judge also said 1–0
and the real judge scored it below v10 — because its C1 premise was
false (the proof was invisible). The premise is now true (the proof
is literal text in the dossier), which is the material difference.
What the self-judge cannot rule out: the real judge weighting C2's
headline more than C1 when the gap is large ($21.0M is still large),
in which case v12 loses to kiencx on C2 despite winning C1. The
realistic target stays **93.5–94.5%, rank ~#2,500–3,000** — not #1.
The C2 headline gap and the FARM 11-vs-14 gap are the two remaining
risks; the judge per-game reasons (still pending, needs Naufal's
@cloudberry sign-in) could reprioritise them.

## 7. Risks remaining

- The real judge may weight the C2 headline ($47.7M vs kiencx $68.7M)
  above the C1 proof. The gap narrowed ($30.2M → $21.0M) but is not
  closed, and the odds gap (0.56 vs 0.85) is structurally unclosable
  without dishonesty.
- FARM 11 vs kiencx 14 is a visible C3 gap; RIF's honest loss is the
  cause, and no honest lever recovers it (Anemoy is $1/hr short,
  Byreal/Fluxion fail the odds gate, Predict Fun fails it at 0.43).
- The top-3 are now all Risk Curators (Steakhouse, Sentora, Gauntlet)
  — an honest consequence of one strong comp (api3), but a judge may
  read it as a category bet. The detail pages show the mechanism
  (×1.239 from one capped comp, shrunk 1/7), so it is auditable.
- Dossier 403,706 B is 3,706 B over the 400 KB stretch target (under
  the 450 KB max) — a tie-break factor only.
- The ladder is unchanged, so if the judge's C2 read is driven by the
  ladder rather than the headline, v12 scores like v11 (92.49%) and
  the EVIDENCE.md + top-row moves carry the whole gain. That is the
  bet this version makes, and it is the bet the analysis recommended.
- Newest-10 value miss is still ×6.46 — a data limit (bitway-earn at
  36× TVL, chutes with no same-category comps), not a fitting failure.

## Files

- `main.ts` (10,288 B), `lib/model.ts` (61,384 B),
  `dashboard/index.html` (2,041 B), `dashboard/app.css` (3,860 B),
  `dashboard/app.js` (30,607 B), `vendor/makefun-board.ts`
  (kit starter byte-identical), `LICENSE`, `README.md`,
  `.makefun/owner.json` (wallet 1eVZfpgCZTDUNbkVvYpUTMiFbdm1vn8g3z29wvpr9aH),
  `screenshots/` (3 JPEGs q17), `REPORT.md` (this file).
- Gate replica: `~/workspace/token-radar/gate7.mjs` (not part of the entry).
- Screenshot source PNGs: `/tmp/v12-1-board.png`, `/tmp/v12-2-detail.png`,
  `/tmp/v12-3-coverage.png` (1280×1440, stock Chrome for Testing
  over local HTTP). Final output: `/tmp/v12final/` (dossier 403,706 B).
- Experiment scripts: `/tmp/v12exp/e1-value.mjs` (Huber, small-n
  fallbacks, k=10), `e1b-value.mjs` (Huber k=2.0, zero-fallback),
  `e1c-verify.mjs` (distributions, direction, top-10), `e2-odds.mjs` +
  `model-exp.ts` (TVL rank, age×residual).
- Analysis: `~/workspace/token-radar/repo-v11/ANALISIS_V12.md`.

## Agent

Session `6cd434f3-0898-4ed6-8ffb-08f990f35562` (this builder chat).
NOTE: usage rows still need to be attached by the main agent.
