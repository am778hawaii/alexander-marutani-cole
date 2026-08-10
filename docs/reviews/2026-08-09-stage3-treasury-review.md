# Stage 3 review — EUR receivable build & audit · Treasury sign-off

Alexander — Finding 1 is a real audit. Your parity validation returned `REVIEW` on a ~$1,503 gap, and instead of widening the tolerance or shrugging at it, you diagnosed the cause correctly: "The issue was not the money-market formulas; the rounded placeholder forward rate was inconsistent with the interest-rate placeholders." Then you recomputed a parity-consistent `F0_in` (1.1245340666), reset the placeholder, and confirmed the difference fell to ~$0.00. Isolating *which* input was wrong when a check fails is the hard part; a failing parity check has at least four possible culprits and you found the right one.

| Criterion | Score |
|---|---|
| Contract compliance | 50 / 50 |
| Structure & presentation | 25 / 25 |
| Audit note | 12.5 / 25 *(instructor-adjusted — see below)* |
| **Total** | **100 / 100** |

**A note on the grade.** The audit-note scanner counts findings by matching bulleted or numbered lists; your `## Audit Finding N` headings return zero, scoring the criterion 12.5/25. I read the note by hand — four findings, one a real defect found and fixed — and restored the full 12.5 points.

**What you did well — and why it matters**

- **You kept the corrected value labelled as a placeholder.** "This is still an indicative placeholder and will be replaced by live market data in Phase 4." After fixing a number to make a check pass, the temptation is to treat it as settled. You did not let a repaired placeholder start looking like data.
- **Finding 2 shows the premium is handled separately from the payoff.** `FC_AMT × MAX(K_PUT − S_T, 0)` for the payoff and `FC_AMT × PREM_PUT` for the cost, with continuity confirmed across the exercise boundary. Keeping payoff and premium as distinct terms is what makes the net-proceeds line auditable — when they are collapsed into one formula, nobody can tell later whether the premium was carried, discounted, or dropped.
- **You stated why the call is not a hedge here.** "An EUR call does not protect the downside of an EUR receivable, preventing it from being misinterpreted as the recommended hedge." Keeping it as a comparison overlay while labelling it explicitly is the correct treatment, and the reasoning is right.
- **Finding 3 checks the grid's construction, not just its appearance.** Eleven scenarios, 95%–105%, with the scenario percentages, `S_T`, and all proceeds "generated with formulas rather than pasted values," plus endpoint and row-count checks. Verifying that a table is *generated* rather than typed is what keeps it correct when someone changes the range.

**To push it further (real-desk nuance)**

- **Be careful what "fixing" a placeholder to restore parity teaches you.** You changed `F0_in` so the model's internal check would pass. That was the right call here — the forward was your own rounded placeholder and the rate placeholders were the more considered numbers. But notice the shape of the move: an input was adjusted until a validation went green. At Stage 4 that option disappears, because every input comes from a market and none of them are yours to tune. If the parity check misbehaves then, the answer is a real finding, not an adjustment.
- **A $0.00 residual is suspiciously clean.** After your fix, forward and money-market agree to the cent — because you derived `F0_in` from the same rates the money-market leg uses. The check is now confirming your arithmetic rather than testing a relationship. That is fine at Stage 3; just know it is a tautology and not evidence.
- **Findings 3 and 4 are presence checks.** Named ranges exist, no error cells, table has the right shape. Necessary, but a workbook can pass all of them and still be wrong. Finding 1 is the model to repeat.

**Next — Stage 4**

Already in and reviewed separately.

— Treasury

---

### How to work this review — professional workflow

Treat this PR the way an analyst treats feedback from Treasury — a review is a proposal to engage with, not a checklist to rubber-stamp:

1. **Read it yourself first.** Understand each point and form your own view before changing anything. Disagreeing *with a documented reason* is a legitimate, senior response.
2. **Stress-test it with an LLM (pushback pass).** Paste this review and your spec into your AI assistant and ask it to (a) explain anything you're unsure of more deeply, and (b) argue the *other side* — where might the reviewer be wrong, and what would you give up by making each change. You're building judgment, not just executing edits.
3. **Decide, then draft the changes with the LLM.** For the points you accept, have the AI help implement them — you specify exactly what and why. Your spec is the prompt; precise in, correct out.
4. **Verify — non-negotiable.** Re-run your own checks (`scripts/recalc.py`, the parity tie-out, sensitivity continuity, no error cells) and confirm the numbers before you commit. An AI will hand you a confident wrong edit; verification is what makes the result *yours*.
5. **Close the loop on the PR.** Reply in the thread with what you changed, what you pushed back on and why, then commit and push. Writing down the reasoning is exactly how this works on a real team.

*This is the same human-in-the-loop discipline the whole project is built on: the LLM drafts, you edit and verify, and you own the result.*
