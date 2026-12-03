# Reference campaign — P2

The campaign the protocol was derived from, described so that an implementer can judge how far it
generalises. It is one asset of one type; clause 12 states the consequence.

## Asset

Ship-to-shore gantry crane (portainer), dismantled and removed at a Brazilian port terminal.

## Measurement

Restated for version 0.5 after the campaign's primary documents were re-read in November 2026.
Version 0.4 published 808.0 t in 107 dispatch records. Neither figure survives the re-read.

| Quantity | Value | Basis |
|----------|-------|-------|
| Structural take-off | 692.64 t | Cut plan sealed by an engineer registered with CREA-RJ |
| Mass in the operator's control ledger | 800.0 t | 34 itemised loads (458.7 t) and one aggregate line (341.3 t) entered as a balance |
| Mass in the main buyer's own weighing records | 390.38 t in 58 loads | Two purchase reports and eight individual weighbridge tickets, June 2021 – January 2022 |
| Mass on retained terminal weighbridge tickets | 39.17 t in 2 loads | Both match the ledger to the kilogram |
| Ledger ratio to take-off | **1.155** | 800.0 / 692.64 |

By buyer:

| Stream | Ledger | Third-party record | Not documented |
|--------|--------|--------------------|----------------|
| Heavy scrap, main buyer | 408.12 t | 390.38 t, 58 loads | 17.74 t |
| Sections sold for reuse, two buyers | 391.88 t, 24 loads | 39.17 t, 2 loads | 352.71 t |
| **Total** | **800.0 t** | **429.55 t** | **370.45 t** |

Three things follow.

**The 107 dispatch records are withdrawn.** Seventy-three of them were produced by splitting the
aggregate line into trips. That is the practice requirement 1.3 forbids, and the publisher's own
declaration answered it `Y`.

**The ledger total is round because one of its lines is a balance.** The 341.3 t aggregate is what
remained after the itemised loads, not a sum of weighings. The buyer's records account for 390.38 t
of the 408.12 t the ledger attributes to that buyer. The remaining 17.74 t is undocumented; the
located records do not cover four intervals between July and November 2021.

**`k` is reported on ledger mass and is weaker for it.** 1.155 is the ratio of what the operator
recorded to what the engineer predicted. Only 429.55 t of the numerator is supported by a record the
operator did not write. The attribution of the August 2021 – January 2022 loads to this asset rests
on the publisher's statement; the buyer's tickets do not name the source.

One check the record did pass: reading the buyer's first report load by load, the publisher found
1,698 kg entered at zero price and the buyer corrected it within three days.

## Cut plan

The cut plan's binding constraint was **transport**, not cutting capacity, at an acceptance of
192.04 t and 88.7 % utilisation. An implementer whose binding constraint is different should
expect a different calibration factor, which is precisely why clause 8 asks for the ratio rather
than for the publisher's number.

## Evidence quality — stated plainly

| Layer | Mass | Share | What it rests on |
|-------|------|-------|------------------|
| `E1` | 86.80 t | 10.9 % | Ten retained weighbridge tickets: eight from the buyer, two from the terminal |
| `E2` | 342.75 t | 42.8 % | Fifty loads listed individually in the buyer's purchase reports; tickets not held |
| `E3` | 370.45 t | 46.3 % | Operator's ledger only: 22 loads to two buyers, and the 17.74 t balance |

Version 0.4 declared 56.8 % `E1` and 43.2 % `E2`. The itemised ledger lines were treated as `E1`
because the ledger was contemporaneous. A ledger kept by the operator is not a weighbridge ticket,
and clause 3 does not let the implementer be its own primary source.

## Carbon

Withdrawn. Version 0.4 published 1,454.4 tCO₂e at 1.80 tCO₂e/t under the label `gs_vm0041`. VM0041
is a methodology for enteric methane in ruminants and has no bearing on steel recycling. Until a
factor with a valid basis is established for this campaign, no avoided-emissions figure is claimed.
Clause 9.1 still uses the 1.80 figure to illustrate what happens when a denominator is swapped; the
arithmetic of that illustration is unaffected.

## Economics

| Quantity | Value |
|----------|-------|
| Revenue | R$ 1,755,331 |
| Cost | R$ 1,056,000 |
| Result | R$ 699,331 (39.8 % of revenue) |
| Period | First load 21 June 2021; last documented weighing 5 January 2022 |

Figures are the control ledger's. The ledger prices the aggregate line at R$ 1.70/kg; eight of the
twenty later loads in the buyer's records were paid at R$ 1.50/kg, so the revenue line is an upper
bound. Version 0.4 reported R$ 1,768,931, R$ 956,000 and a 46 % margin.

Note for readers of the associated papers: the SBPO 2026 paper reports a **segregation premium**
of R$ 556,931 (+46.0 %) measured against a counterfactual of undifferentiated scrap pricing. That
is a different computation from the operating margin above, which happens to land at a similar
percentage. The two SHALL NOT be conflated.
