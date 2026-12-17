# Adapting the Scorer to a Team's Data

Status: draft, set aside. Review and update it after the core in `SPEC.md` is done. This document gives the steps to try the scorer on a real support team's past tickets. It starts after the core in `SPEC.md` is done. It stops before connections to live helpdesks.

Only the configuration and the data change (`SPEC.md` section 8). The scorer changes only if a signal is missing (step 4).

## 1. Agree on the bar

Do this step before anybody sees results. If the rule changes after the results, it is too easy to move it to fit them.

1. Get the team's effort scale. Write down which end means high effort. Survey CES often uses a high score for "easy".
2. Agree on the tolerance for score agreement.
3. Ask which mistake costs more: a missed high-effort ticket, or a false alarm on an easy ticket. Add a metric for the costly mistake.
4. Write the pass rule. Example: "score agreement of 80% or more, and clearly higher than the count-only baseline".

## 2. Prepare the tickets

1. Get an export of 150 to 200 past tickets.
2. Agree with the team where the data is processed and when you delete it.
3. Mask personal data before any text goes to the LLM. Example: card numbers and phone numbers.
4. Convert the tickets to the ticket format (`SPEC.md` section 6.1). Check the signal counts by hand on a few tickets.
5. Set the recent-contacts period to fit the business. Example: 14 days for a shop with daily orders.
6. Cut each ticket before the reply that has the final fix. Remove anything that shows the ending, such as a "solved" status or a "refund issued" tag.

If the scorer sees the ending, the results are too good (`SPEC.md` section 7.3).

## 3. Write the rubric and get labels

1. Write the rubric with the team, in the team's scale and words.
2. Choose one anchored example for each score level. Keep these tickets out of the labeled set.
3. Ask team members to label the cut tickets. Do not show them the scorer's results.
4. Ask two people to label the same 30 tickets. Their agreement is the highest result to expect from the scorer.

Example: the two people agree on 75% of the tickets. A scorer at 72% is then close to the human level, not weak.

## 4. Tune, then test

1. Divide the labeled tickets into a tuning set and a test set.
2. Run the evaluation on the tuning set (`SPEC.md` section 7).
3. If survey CES results exist, compare the scores with them.
4. Give each large disagreement one cause from the table below. Make the fix.
5. Run the tuning set again until the results are stable.
6. Run the test set one time only.

| Cause | Fix |
|---|---|
| The gold label is wrong | Correct the label |
| The rubric is not clear | Change the rubric or an anchored example |
| A signal is missing | Add the signal to the scorer |
| The LLM made a mistake | Record it. If it repeats, change the prompt |

If you change anything after you see the test set, the result looks better than it is.

## 5. Decide

Write a short go or no-go report. The report shows:

- The test set results against the pass rule from step 1.
- The comparison with the count-only baseline.
- The agreement between the two people from step 3.
- The cost each month at the team's ticket volume.
- What the scorer cannot do.

If the result is no-go, the report names the cause from step 4 that blocks the result.
