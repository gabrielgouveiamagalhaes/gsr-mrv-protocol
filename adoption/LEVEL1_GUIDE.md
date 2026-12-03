# Level 1 in a yard with no software

A two-page guide to conformance Level 1 (Measured) of the MRV-P Protocol. It adds nothing to the
specification: where this guide and [SPEC.md](../SPEC.md) differ, the specification prevails.

Level 1 asks for three things: weigh every load on a certified weighbridge (clause 2), record what
kind of evidence supports each weight (clause 3), and publish how far your estimate was from the
weighed result (clause 8).

## What you need

- Access to a weighbridge with valid legal-metrology certification. It does not have to be yours:
  a terminal gate, a buyer's scale or a public scale all count, as long as the certificate is valid
  on the day and you keep a copy of it.
- One row per load in [load_record_template.csv](load_record_template.csv), or the same columns
  in any spreadsheet.
- A folder, physical or digital, where every ticket is kept.

## Before the first cut

1. Give the campaign an identifier. One asset is one campaign.
2. Write down the mass you expect to recover, and where the number comes from. If an engineer
   produced a member-by-member take-off, record it as a **structural take-off**. If the number is
   a registry or manufacturer figure (lightweight displacement, a data-sheet mass), record it as a
   **declared figure**. The two are not interchangeable (clause 8.1).
3. Decide how loads will be grouped into lots. Every load belongs to exactly one lot, and every
   lot to exactly one campaign.

## At every load

1. Weigh the vehicle in and out on the certified weighbridge. One weighing per vehicle movement.
2. Fill in one row: date, lot, material, gross, tare and net mass, weighbridge, ticket number,
   consignee and destination, and the transport and tax document numbers.
3. File the ticket. A photograph taken at the gate is a reasonable backup, not a replacement.
4. Record the evidence layer of that row:
   - `E1` — you hold the original certified ticket.
   - `E2` — the original is gone and the row was rebuilt from a primary source, such as the
     buyer's own weighing report or an invoice that states the weight.
   - `E3` — the mass is an estimate with no document behind it.

**Never** fill a row by dividing a total across trips. A mass obtained that way is not a
measurement under requirement 2.1, however many rows it produces.

## When the campaign closes

1. Sum the net mass by material, and by evidence layer.
2. Compute the ratio against what you expected, and name it correctly:
   - `k = weighed mass / structural take-off`, when an engineer's take-off exists;
   - `r = recovered mass / declared figure`, when only a registry or manufacturer figure exists.
   Never report one under the other's name (requirement 8.2).
3. Compare your total with the official or buyer's weight. Write down the cause of any difference,
   or state plainly that it is unexplained (requirement 7.2 applies from Level 2, and is good
   practice at Level 1).
4. Fill in [the checklist](../conformance/CHECKLIST.md) and publish your declaration, including
   every answer that is `N`. A stream that was not weighed per load is declared as such; it does
   not disqualify the streams that were (clause 11.1).

## Check your record

Describe the campaign in the shape of [campaign_template.json](campaign_template.json) and run
the reference checker, which needs only Python 3 and no installation:

```bash
python3 tools/check.py path/to/your_campaign.json
```

## What Level 1 does not give you

Level 1 says the mass was measured and what evidence supports it. It does not score the lots,
gate any claim, or establish a carbon factor. Those are Levels 2 and 3. A yard at Level 1 should
say "measured per load, evidence layer recorded" and nothing more.

## Tell us what broke

The most useful thing a second yard can send is a report of where this guide did not survive
contact with a real job. See [CONTRIBUTING.md](../CONTRIBUTING.md).
