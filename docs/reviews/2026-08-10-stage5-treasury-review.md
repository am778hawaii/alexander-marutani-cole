# Stage 5 review — EUR receivable LLM analysis & validation · Treasury sign-off

Alexander — your memo passes the test that matters at this stage: every number in it reconciles. I recomputed four independently against your stated inputs.

- Put floor: `4.5M × (1.1500 − 0.0200)` = **$5,085,000** ✓
- Forward: `4.5M × 1.174196` = **$5,283,882** ✓
- Gap between them: 5,283,882 − 5,085,000 = **$198,882** — you wrote $198,883 ✓
- Put at +5%: `4.5M × (1.211175 − 0.0200)` = **$5,360,287**, and 5,360,287 − 5,283,882 = **$76,405** ✓
- Forward vs unhedged at −5%: 5,283,882 − (4.5M × 1.095825) = **$352,670** ✓

Five figures, five exact matches. That is what a CFO is actually relying on when they read a recommendation, and it is the part nobody sees when it is right.

| Criterion | Score |
|---|---|
| LLM execution & comparison | 25 / 25 |
| Hand verification | 25 / 25 |
| Recommendation & executive voice | 0 / 25 *(instructor-adjusted — see below)* |
| Spec retrospective | 17 / 17 |
| Repo polish | 6.4 / 8 |
| **Total** | **99 / 100** |

**A note on the grade.** The recommendation detector scored 0/25 as "missing." It is not missing — your memo is committed as `analysis/2026-08-07-Marutani-Cole-eur-receivable-one-year-hedge-recommendation.md` rather than under `docs/decisions/`, so the path regex does not match. I read it by hand — a complete 760-word CFO memo with all five A–E sections — and scored full credit. Worth moving anyway: `git mv` it into `docs/decisions/`, which is where a reader looks for a decision record.

**What you did well — and why it matters**

- **You made the recommendation conditional on something you had not yet done.** "Subject to confirming an executable dealer quote before transacting," and later: "If the executable quote is materially different from the modeled forward, the forward-versus-put comparison should be refreshed before approval." Your 1.174196 is CIP-implied, not a price anyone offered you. Stating that the recommendation is contingent on a real quote — and naming the condition that would reopen the analysis — is precisely right, and almost nobody did it.
- **You gave the CFO an execution checklist.** Obtain a live dealer quote, compare against the CIP benchmark, verify counterparty and credit terms, document the transaction. A recommendation that stops at "do the forward" leaves the reader to invent the next step.
- **You disposed of the call correctly and explained why.** "A long call benefits from further EUR appreciation but leaves depreciation exposure in place, so it is not an appropriate standalone hedge for this receivable." That is the single most common confusion in this project and you closed it in one sentence.
- **You framed the final choice as a preference question, not a forecast.** "Choosing between the forward and put is primarily a decision about whether upside participation is worth paying a known premium and accepting a lower guaranteed floor." That is the correct frame — the model cannot tell you the answer, only its price.
- **You priced the money-market alternative honestly.** Same modelled result, but "additional operational and liquidity steps without improving the modeled settlement value." Choosing the simpler instrument when two price identically is the right tiebreak.

**To push it further (real-desk nuance)**

- **Name the crossover rate explicitly.** You report the put beating the forward by $76,405 at +5%, which implies a break-even, but never state it. It is `F0_in` + `PREM_PUT` = 1.174196 + 0.0200 = **1.194196**, about 3.5% above today's spot. That single number converts "the put has upside" into "the euro must rise 3.5% before the upside pays for itself" — the most decision-useful figure in the whole memo.
- **Your $5.284M forward and $5.284M money-market agreeing is a tautology, not a validation.** You say it yourself — "because the forward was derived from covered interest parity" — which is exactly right. Push one step further and say what that costs you: no quoted market forward ever enters the model, so cross-currency basis and dealer spread are invisible by construction. That is the same gap your "executable dealer quote" caveat is protecting against; connect the two.
- **The premium's timing deserves a line.** The $90,000 is paid at inception and the proceeds arrive in a year. If your workbook carries it forward at `R_USD`, the effective cost is nearer $93,600, and your floor and crossover both shift slightly. Either treatment is defensible; state which you used.

**Repo polish — 1.6 points**

Missing a `LICENSE` file (MIT is fine for coursework). Also worth cleaning: `docs/decisions/docs/decisions/...` and `docs/specs/docs/specs/...` — the folder path was typed into the filename on both, so each is nested one level deeper than it should be, and you have a duplicate workbook `...-model (1).xlsx`.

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
