# Review: the two rate-cut reforecast workbooks

Files reviewed:
- **A**: `Lakeview_RateCut_Reforecast_2026.xlsx` (Assumptions / Combined Scorecard / MLVH / MLVR)
- **B**: `Lakeview_Rate_Drop_Reforecast_Sep-Dec_2026.xlsx` (Summary / Assumptions / 3 scenarios × Hotel and Residence)

Both files are live formulas with no formula errors. The problems are in the logic and the inputs.

## Issues in both files

1. **September is over-forecast.** Both files apply the rate cut and the volume lift to all of September, but 22 of 30 nights had already passed on 22 Sep.
   - Hotel September reforecast: A = 4,018 RN, B (Base) = 3,984 RN.
   - Assume the first 22 nights ran at the Updated Forecast pace (22/30 × 3,208 ≈ 2,353 RN). The last 8 nights would then need about 204–208 rooms a night. The hotel has 165 keys, so this is impossible.
   - A also shows September revenue *beating* Last Submitted (+AED 38.7k), which isn't real. B marks the Hotel's September as "Possible" for the same reason.
   - **Fix:** apply the cut and the lift only to the 8 remaining nights (8/30 of the month's pickup), and hold the first 22 nights at actuals.
2. **The files use different baselines.**
   - A compares to **Last Submitted**: Hotel Sep–Dec AED 5.72M.
   - B compares to **Updated Forecast**: Hotel Sep–Dec AED 5.12M.
   - So the "gap" headlines can't be compared: A reports −25.6% for the Hotel against its baseline, B reports −14.1% against its own. Choose one baseline for the corporate submission.
3. **The two files use different assumptions for the same question.**

   | Assumption | A | B (Base) |
   |---|---|---|
   | Residence occupancy ceiling | 93% | 97% |
   | Corporate / negotiated rate change | −18% | −15% |
   | Group rate change | −15% | −20% |
   | Elasticity form | linear | constant-elasticity |

4. **The retail cut loses revenue even before the hotel fills up, on the files' own elasticities:**
   - A: 0.60 price × 1.48 volume = 0.89, so retail revenue is about −11%.
   - B (Base): 0.60 × 1.50 = 0.90, so about −10%.
5. **Check what's actually loaded (from the comp set rate shop, 23 Sep).** MLVH's live Booking.com rate (with breakfast) ranks #1 or #2 in the comp set from November to March. It's 41% above the comp average in November and 25% above in December (see `Rate_Re-Structure_Q4_CompSet.xlsx`). That doesn't look like a public rate that was just cut 40%. Only October (AED 420, level with the comp average) looks cut. Confirm in the CRS whether the −40% runs past October. If it doesn't, both models overstate the ADR loss for November and December.
   - Booking.com shows the gross rate with breakfast and taxes, while the forecast ADR is net room revenue. So compare the *position* against the comp set, not the AED figures.
6. **Both files use stale BOB (14 Aug).** Refresh from the latest DPR before locking either file.

## File A only

- **Two inputs on the Assumptions tab aren't connected to anything:** `SEP_LEFT` (D26) and `PROTECT_REV` (D27). No formula references them, so changing them does nothing.
- **The model contradicts its own action plan.**
  - Action plan #2 says "do not re-rate contracts" and #4 says "do not reopen group rates".
  - But the model cuts the rate on *all* Contract room nights by 10% and on *all* Group room nights by 15%, including business already on the books.
  - So the "numbers to enter" in section I include cuts that the plan says not to make.
  - B handles this correctly: it re-prices only the pickup and keeps the on-books rate.
- **A row label is wrong.** "Contract RN (unchanged)" is misleading: the formula applies contract elasticity, so the RN do change (687 → 697, 918 → 932).

## File B only

- **Room nights are fractional** (for example 4,859.25 and 1,251.3). Round them before typing into the Segment tab.
- **The Residence ceiling of 97% looks aggressive** for 43 keys that are mostly long-stay. A's 93% is more defensible.

## Recommendation

Use **B** as the working model. It's structurally better: it re-prices pickup only, keeps on-books rates and has scenarios. Before using it:
1. Pro-rate September to the 8 remaining nights.
2. Set the Residence ceiling to 93%.
3. Round the room nights.
4. Refresh BOB.
5. Confirm in the CRS whether the −40% really applies to November and December.

Retire A, or at least don't take its section I numbers into the forecast worksheet.
