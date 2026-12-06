# JUSTIFICATION: which route, and why

All numbers below were printed by my own notebook (`lab07_three_routes.ipynb`) and are also in `results.json`. "Lecture shop" means `ShopParams()` with no delivery fee. "Fee shop" means `ShopParams(order_fixed_cost=200)`. Every table uses γ = 0.95, start stock 5, and the same ten seeds (0 to 9).

## 1. What was held identical

**What I wrote and what was supplied.** I wrote three small functions: `bellman_backup` (value iteration), `epsilon_greedy` and `q_update` (Q-learning). Everything else was supplied: the shop, the three drivers (`run_order_up_to_sweep`, `run_value_iteration`, `run_q_learning`), the scoring (`score_policy`) and the comparison (`compare_strategies`).

**Checks.** Both checks passed: `check_bellman_backup: all three tests passed` and `check_q_learning: all tests passed`. They test my functions on small cases (one of them computed from the shop's own day-by-day rules). They do not show that Q-learning is good after 100,000 days, or that it works on another shop. That is what Parts 3 and 4 measure.

**What was the same for all three routes.**

- *The shop and γ:* set once in Part 1 (`GAMMA = 0.95`, `SHOP = ShopParams()`), and in Part 4 (`SHOP_K`).
- *The scoring rule:* every policy is scored by `score_policy`, the exact expected discounted return in an endless shop from stock 5. There is no simulation noise in the score.
- *The seeds:* `SEEDS = tuple(range(10))`, the same ten for the sweep and for Q-learning.
- *Where to see it:* the tables from `compare_strategies` (Part 3 and Part 4b) and the loop in Part 4c all use these same objects.

**What was not the same.** The number of days each route used. In Part 3 and 4b the sweep used 33,000 days, value iteration used 0 days, and Q-learning used 100,000 days. In Part 4c both the sweep and Q-learning got the same budget, but the sweep cannot use fewer than 2 episodes (2,200 days), so for the budgets 1,000 and 3,000 it used 2,200 days, and for 10,000, 30,000 and 100,000 it used 9,900, 29,700 and 99,000 days.

## 2. Why each route behaves as it does

**Order-up-to sweep. Principle: search inside a small family, judged by simulation.** The sweep tries each rule "top up to S" (S = 0 to 10), simulates days, and keeps the best one. It can never do better than the best rule in its family.
- *What I expected and saw:* on the lecture shop the best rule in the family is also the optimum, so the sweep should be perfect. It was: regret 0.0 on all ten seeds, always picking level 4. With a delivery fee the optimum is no longer an "order-up-to" rule (value iteration orders only when stock is low, then orders a lot: "order up to 6 when stock <= 2"). The family cannot say "wait, then order big". So I expected a gap that more days cannot close. In the fee shop the sweep's regret was 983.3 tenge, and it stayed 983.3 at 30,000 and at 100,000 days (Part 4c).
- *Where it stops applying:* when the best policy is not of the form "top up to S". The fee makes this worse: in Part 4a the sweep's regret grows from 54.3 (fee 50) to 2,864.5 (fee 400).

**Value iteration. Principle: the Bellman optimality equation, solved by repeating the backup.** Each backup sets Q(s,a) = R(s,a) + γ·Σ P(s'|s,a)·V(s'), and V(s) to the best Q(s,a). Each repeat shrinks the largest error by about a factor γ, so V settles on one answer, the optimal values of the *given model*.
- *What I expected and saw:* an exact optimum with no days used. On the lecture shop it needed 386 sweeps and 25,476 backups, 0 days of experience, and took 0.01 seconds per run; it scored 8,460.2. On the fee shop it used 24,882 backups and scored 6,065.5.
- *Where it stops applying:* when there is no table P and R (the manager only has the days that have passed), or when the table is wrong (the result is exactly optimal for the wrong shop), or when the table is too big to write down.

**Q-learning. Principle: the same Bellman equation, but learned from sampled days.** One day gives one sample (s, a, r, s'), and the update moves Q(s,a) a little toward r + γ·max Q(s', ·). If every order is tried often enough and the step size shrinks, the table should get close to the optimal one.
- *What I expected and saw:* a policy close to the optimum, with some spread from seed to seed, because every run sees different days. On the lecture shop the mean regret was 39.2 (score sd 41.5, worst score 8,341.5, best 8,460.2). On the fee shop it was 86.2 (score sd 108.2).
- *Where it stops applying:* when days are expensive (it needs thousands of them), or when there are too many states for a table. Also, my step size shrinks as a pair is updated more, so it is not built to follow a shop whose demand keeps changing.

## 3. What was measured

**Conditions.** Scoring: exact, endless shop, γ = 0.95, start stock 5. Seeds: ten (0 to 9). Q-learning: step size 0.5 / (1 + n / 50) and ε = 0.2, the notebook's defaults, which I did not change. Budget: 100,000 days for Q-learning in Parts 3 and 4b; 1,000 to 100,000 days in Part 4c. Anyone can reproduce this by running the notebook from top to bottom.

**Lecture shop (no fee), Part 3.**

| route | score mean | sd | min | max | regret mean | days | backups | sec/run |
|---|---|---|---|---|---|---|---|---|
| order-up-to sweep | 8,460.2 | 0.0 | 8,460.2 | 8,460.2 | 0.0 | 33,000 | 0 | 0.59 |
| value iteration | 8,460.2 | 0.0 | 8,460.2 | 8,460.2 | 0.0 | 0 | 25,476 | 0.01 |
| Q-learning | 8,421.0 | 41.5 | 8,341.5 | 8,460.2 | 39.2 | 100,000 | 100,000 | 4.92 |

**Fee shop, fee K = 200, Part 4b.**

| route | score mean | sd | min | max | regret mean | days | backups | sec/run |
|---|---|---|---|---|---|---|---|---|
| order-up-to sweep | 5,082.2 | 0.0 | 5,082.2 | 5,082.2 | 983.3 | 33,000 | 0 | 0.57 |
| value iteration | 6,065.5 | 0.0 | 6,065.5 | 6,065.5 | 0.0 | 0 | 24,882 | 0.02 |
| Q-learning | 5,979.3 | 108.2 | 5,691.6 | 6,044.3 | 86.2 | 100,000 | 100,000 | 4.59 |

**Same number of days, fee shop, Part 4c (regret in tenge, ten seeds).**

| days | Q-learning mean | Q-learning sd | Q-learning max | sweep days used | sweep mean | sweep max |
|---|---|---|---|---|---|---|
| 1,000 | 641.8 | 355.3 | 1,424.8 | 2,200 | 1,004.2 | 1,192.5 |
| 3,000 | 351.4 | 221.3 | 747.6 | 2,200 | 1,004.2 | 1,192.5 |
| 10,000 | 204.6 | 203.2 | 687.3 | 9,900 | 1,004.2 | 1,192.5 |
| 30,000 | 46.2 | 40.5 | 135.5 | 29,700 | 983.3 | 983.3 |
| 100,000 | 86.2 | 108.2 | 373.9 | 99,000 | 983.3 | 983.3 |

**Why I chose K = 200.** In Part 4a the best order-up-to rule loses 54.3 tenge at fee 50 and 352.1 at fee 100, which is small. At fee 200 it loses 983.3, a clear loss. A fee of 200 also equals the margin of one unit (200 tenge), so it is easy to read as "one delivery costs the profit of one unit". Higher fees (300, 400) lose even more, but they are less like a normal shop.

**Why regret, not score.** With a fee the scores are smaller and could even go negative, and a percentage of a negative number means nothing. Regret (optimum minus score, in tenge) is in the same units for every row and is zero for the best possible policy.

**Why the same seeds.** So that no route gets luckier days than another by accident. Then a difference between two rows comes from the route and not from the seed.

## 4. The choice, and what would reverse it

**Recommendation.** It depends on what the shop manager knows.

- **If the manager knows the demand and the prices (so the table P and R can be built): use value iteration.** On the fee shop it reached the optimum (6,065.5) with 0 days of experience and about 0.02 seconds per run. The sweep lost 983.3 tenge, and Q-learning lost 86.2 on average (and up to 373.9 in the worst of ten runs) even after 100,000 days. No other route is both exact and free of days.
- **If the manager does not know the demand and only has the days that have passed: use Q-learning**, not the sweep. With the fee, the sweep's regret was stuck at about 1,000 tenge at every budget (1,004.2 or 983.3), because the best order-up-to rule is the wrong kind of rule. Q-learning's mean regret was lower than the sweep's at every budget I tried, from 641.8 at 1,000 days down to 46.2 at 30,000 days.

**Accuracy against cost.** Value iteration costs nothing in days, but needs a model. Q-learning costs days: even 1,000 days is more than two years of a real shop (1,000 / 365), and 100,000 is far beyond any real shop. The simulator hides this cost. In a real shop the 1,000-day row (mean regret 641.8, worst run 1,424.8) is the more honest one. That is worse than the sweep's worst run (1,192.5) at that budget.

**What would change my recommendation.**
- *No delivery fee (or a very small one):* the sweep is then enough. At fee 0 its regret is 0.0, and at fee 50 it is 54.3. It is the simplest route, it needs only a simulator, and the lecture shop's best rule is already optimal.
- *Demand not known, or it keeps changing:* value iteration would be exactly optimal for the wrong shop, so I would move to Q-learning, or rebuild the table often.
- *Days very expensive, no model:* then none of the routes is cheap; I would collect more information about demand first and build a model.
- *A much bigger shop (many more states):* the full table for value iteration may become too big, and Q-learning with a smarter representation would be the next step. I did not test this.

## 5. What this comparison cannot settle

- **Only ten seeds.** Ten runs give a rough picture of the spread, but not of rare very bad runs. For example Q-learning's worst run on the fee shop at 100,000 days had regret 373.9, and I cannot say how often that happens.
- **One shop, one fee for the budget study.** Part 4a compares only the sweep and value iteration across fees. Part 4b and 4c use only K = 200, so I do not know how Q-learning behaves at other fees.
- **Learner settings were not varied.** I used 0.5, 50 and 0.2 for the step size and ε only. A different setting could change Q-learning's results a lot.
- **Differences smaller than the spread.** At the fee shop, Q-learning's mean regret was 46.2 at 30,000 days and 86.2 at 100,000 days. The sd across seeds was 40.5 and 108.2, so this difference is smaller than the spread and I do not claim that more days made it worse. What I can say is that more days did not clearly help here. In the same way, at 1,000 days Q-learning's mean regret (641.8) is lower than the sweep's (1,004.2), but its sd (355.3) is big and its worst run (1,424.8) is worse than the sweep's worst (1,192.5), so at that budget the ranking is not clear.
- **Simulator, not a real shop.** The prices and the demand are invented, and the shop never changes. The ranking might carry over to a real shop; the numbers in tenge will not.

All of this makes my recommendation weaker in two places: the claim "Q-learning beats the sweep" is strong only for budgets of 30,000 days and more (which no real shop has), and the claim about the exact size of Q-learning's regret is only as good as ten seeds. The claim that value iteration is best when a model is known does not depend on seeds, because it is exact.

To make the ranking more reliable I would next run more seeds (for example 100), try a few step sizes and ε values, and repeat the budget study at two or three other fees.

## 6. AI-use declaration

I used Claude (Anthropic's AI assistant) in this assignment. It helped me with:
- a first draft of `DECOMPOSITION.md` (which I read, edited and committed before opening the notebook);
- the code for `bellman_backup`, `epsilon_greedy` and `q_update`, with an explanation of how each works, which I then ran and checked with `check_bellman_backup` and `check_q_learning`;
- step-by-step instructions for using GitHub and Colab;
- a first draft of this file, written from the tables my notebook printed.

I ran the notebook myself, and every number in this document was printed by my own notebook and is in `results.json`. Claude did not produce any of the measurements. I read the explanations of the three principles (search in a family, the Bellman backup, and sampled Q-learning) and I can explain them in my own words.
