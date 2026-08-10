# Stage 4 review — EUR receivable market data & population · Treasury sign-off

Alexander — the best sentence in this memo is about a rate you *did not* have: "This is not a one-year market yield, so the limitation is explicit. It is preferable to inventing or silently using a stale 1-year quote and can be replaced if a reliable same-day 1-year euro rate is available."

You named the weakness, justified the trade-off, and told the reader exactly what would replace it. That is how a professional documents a proxy. The alternative — writing "ECB rate, 2.25%" and moving on — is what most people do, and it is how tenor mismatches survive into production models.

| Criterion | Score |
|---|---|
| Data quality & provenance | 50 / 50 |
| Model resolves cleanly | 33 / 33 |
| Lab cross-check | 17 / 17 |
| **Total** | **100 / 100** |

**What you did well — and why it matters**

- **You documented a one-day publication lag rather than papering over it.** "At the time of retrieval on August 7, the latest published observation was 4.06% for August 6, 2026; I documented that one-day publication lag rather than substituting a different maturity." That is the right priority — a one-day-old rate at the *correct* tenor beats a same-day rate at the wrong one. (Which is precisely the reasoning that should send you back to the euro leg; see below.)
- **You measured your forward against two different baselines.** 0.064196 (5.8%) above the Phase 2 indicative placeholder of 1.1100, *and* 0.049662 (4.4%) above the parity-consistent Phase 3 placeholder of 1.124534. Tracking the drift against both your original guess and your corrected guess shows how much of the change was market and how much was your own earlier error.
- **Your strikes are deliberately spaced, not lazily at-the-money.** `K_PUT` = 1.1500 just below spot, `K_CALL` = 1.1600 just above. Much of the cohort set both equal to spot, which makes the put and call two overlapping at-the-money positions rather than a structure. Yours actually brackets the spot, which is what a collar looks like.
- **Only named-range cells were touched, and the model absorbed live data with no repair.** That is the payoff from the Stage 3 build discipline, and it is worth noting that it was earned rather than lucky.

**The two things to push on**

**1. Your euro leg is still overnight.** `R_FC = 2.25%` is the ECB deposit facility rate, effective 2026-06-17 — an overnight policy rate, roughly seven weeks stale, against a 365-day horizon. You disclosed all of this, which is why it cost you nothing. But your disclosure says it "can be replaced if a reliable same-day 1-year euro rate is available," and one is: the ECB Data Portal publishes a free euro-area one-year spot yield-curve series (`YC/B.U2.EUR.4F.G_N_C.SV_C_YM.SR_1Y`). At this tenor a 25bp error in `R_FC` moves the CIP forward about 0.0028 — roughly **$12,600 on EUR 4.5M**. The limitation you flagged has a price tag, and it is worth putting a number on it.

**2. Your lab cross-check cannot fail.** All four rows read $0.00 / 0.000000, because — as you say yourself — you "cross-checked the workbook using the *equations published in the course FX Hedging Lab*." Two correct implementations of the same equations, fed the same ten inputs, will always agree exactly. The table demonstrates that your arithmetic is right; it cannot detect a wrong input, a wrong convention, or a wrong source.

Compare it with the shape that has teeth: one of your classmates ran the lab's interface, found the put column off by $8,682.69, and traced it exactly to a premium-carry convention difference — the lab subtracts the undiscounted premium while the workbook carries it forward at `R_USD`. That reconciliation produced knowledge. Yours produced confirmation.

Since your workbook also carries the premium (Finding 2 of your Stage 3 audit keeps it as a separate term), you would likely find the same discrepancy if you ran the lab tool itself. Worth doing — the gap *is* the convention difference, and explaining it is more valuable than four rows of zeros.

**Next — Stage 5**

Hand the workbook and your Phase 2 spec to an LLM, get its analysis, then break it. Recompute at least three outputs by hand with explicit arithmetic — forward proceeds, the put floor, and the crossover spot where the put overtakes the forward (it will be `F0_in` plus your carried premium, so check whether your model carries it). Write the recommendation in a CFO's voice, framed on risk tolerance rather than on which strategy tops the grid. Your spec retrospective already has two honest entries: the 1.1100 indicative forward and the `R_FC` proxy.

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
