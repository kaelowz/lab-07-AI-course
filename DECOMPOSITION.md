# DECOMPOSITION: the task in named parts, before any code

**The task.** Given the shop, obtain an ordering policy by each of three routes (order-up-to sweep, value iteration, Q-learning), score all three by one rule, see what changes when one condition of the shop changes (a delivery fee), and recommend one route in writing.

I split it into eight subproblems. P1 and P2 are shared infrastructure. P3, P4, P5 are the three routes. P6 and P7 are the experiments. P8 is the written decision.

## 1. The subproblems

| # | Name | What it does |
|---|------|--------------|
| P1 | **Shop specification** | Fixes the shop: capacity, price, unit cost, holding and shortage costs, demand distribution, start stock, horizon, delivery fee `K` (`order_fixed_cost`). Provides two views of the same shop: a simulator (draw one day) and a model (tables `p_next`, `reward`, `mask`). |
| P2 | **Scoring rule** | Turns any policy into one number: its exact expected discounted return from start stock 5 in an endless shop with γ = 0.95 (`score_policy`). Regret = optimum − score, in tenge. |
| P3 | **Route A: order-up-to sweep** | Uses only the simulator. For each level S in 0..10, simulates episodes of 100 days, keeps the S with the best average return, and returns the rule "top up to S". |
| P4 | **Route B: value iteration** | Uses only the model. Repeats the Bellman backup `Q = R + γ·P·V`, sets `V(s) = max_a Q(s, a)` over legal orders, until `V` stops moving; returns the greedy policy. This is the optimum under P2. |
| P5 | **Route C: Q-learning** | Uses only days of experience. Chooses an order (ε-greedy among legal orders), observes `(r, s')` from the simulator, and updates one entry of `Q`; returns the greedy policy of the learned table. |
| P6 | **Comparison on the lecture shop** | Runs P3, P4, P5 on the same shop, same γ, same scoring rule (P2), same ten seeds (0..9); reports regret, env steps, backups, sec/run and the spread (sd, min, max) across seeds. |
| P7 | **Change one condition** | Repeats P6 with a delivery fee `K > 0`: (a) regret of the best order-up-to rule against the optimum for a range of fees, (b) the choice of `K`, (c) Q-learning and the sweep given the same number of days (1,000 to 100,000). |
| P8 | **Justification** | Turns the measured tables and the principles behind each route into a recommendation for a specific shop manager, the conditions that would reverse it, and what the comparison cannot settle. |

**Boundaries and checking completeness.** Each requirement of the task is covered by exactly one subproblem: "obtain a policy by each route" = P3, P4, P5; "score by one rule" = P2; "compare" = P6; "change one condition" = P7; "recommend in writing" = P8; P1 is the object everything works on. The routes do not overlap: each uses a different kind of input (simulator only / model only / experienced days only). The only code that touches all three routes is P2 (scoring) and P6 (comparison), and neither contains route logic. A reader can check completeness by following one policy from its route through P2 into the P6/P7 tables: nothing else is needed to produce a table row.

**Could the set be smaller?** P6 and P7 could be merged, because P7 is P6 on a different shop. I keep them apart because P7 has its own inputs (the fee `K`, the budgets) and its own questions (how far is the sweep from the optimum, what does a day budget buy), while P6 is the baseline against which the change is read. P3 could be folded into P2 (both "evaluate order-up-to rules"), but P3 evaluates rules by *simulation* and is a route that spends days, whereas P2 is exact and spends none, so they must stay separate.

## 2. Inputs, outputs and data flow

| # | Input (names, types, shapes) | Output |
|---|------------------------------|--------|
| P1 | `ShopParams` (frozen dataclass: ints, a tuple of demand probabilities) | simulator `InventoryEnv` (`reset`, `step`); model `p_next` `(A, S, S)` float, `reward` `(S, A)` float, `mask` `(S, A)` bool, with S = A = capacity + 1 = 11 |
| P2 | `ShopParams`, a `TablePolicy` (`probs` `(S, A)`), `gamma` float | `score` float (tenge) |
| P3 | `ShopParams`, `gamma`, `n_episodes` int, `seed` int | best level (int), `TablePolicy`, its score, env steps used |
| P4 | `p_next`, `reward`, `mask`, `gamma`, and a function `bellman_backup(p_next, reward, mask, v, gamma)` returning `q` of shape `(S, A)` | value vector `V` `(S,)`, greedy `TablePolicy`, number of sweeps, number of backups; env steps = 0 |
| P5 | `ShopParams`, `gamma`, `n_steps` int, `seed` int, `epsilon_greedy(q, state, epsilon, mask, rng)` returning an int, `q_update(q, state, action, reward, next_state, alpha, gamma, mask)` (in place), step-size schedule `alpha / (1 + n / half_life)` (alpha = 0.5, half_life = 50), ε = 0.2 | table `Q` `(S, A)` with `-inf` on illegal orders, greedy `TablePolicy`, env steps = backups = `n_steps` |
| P6 | the three routes, `ShopParams`, `gamma`, seeds `0..9` | table: score mean / sd / min / max, regret mean, env steps, backups, sec/run per route |
| P7 | fee `K` (int > 0), list of budgets `(1000, 3000, 10000, 30000, 100000)`, same seeds | (a) fee table: optimum, best order-up-to score and level, regret; (b) P6 table at `K`; (c) per budget: Q-learning regret (mean, sd, max) and sweep regret (mean, max) with the days the sweep actually used |
| P8 | all tables from P6 and P7, `results.json` | `JUSTIFICATION.md` |

**Data flow.**

1. P1 builds the shop (with `K = 0`, later with `K > 0`) and hands the simulator to P3 and P5, and the model to P4. No route receives the other routes' input.
2. P3, P4, P5 each return a `TablePolicy` (plus their cost counters).
3. P2 scores each policy against the same shop. P4's score is the optimum, which is the reference for regret.
4. P6 collects scores and cost counters over the ten seeds and prints one table.
5. P7 runs steps 1 to 4 again with `K > 0` and with equal day budgets.
6. P8 reads the tables (`results.json` holds the numbers) and writes the recommendation.

**Could one part be implemented from this description alone?** Yes, because each part's interface is fixed by shapes and types above. For example, P4 needs only `p_next`, `reward`, `mask` and a backup function with the stated shapes.

**Wrong or unusable input and results.**

- *Backup or Q-learning functions that are wrong:* `check_bellman_backup` and `check_q_learning` test them on small cases before they are used. The notebook's last cell re-runs both checks and reports a failure.
- *Illegal orders:* P5 keeps `-inf` in `Q` for orders that do not fit and chooses only among `mask[s]`, so a policy that orders more than the shelf allows cannot be returned. Values of `Q` on illegal orders are ignored by P4's driver.
- *Value iteration does not converge:* P4 stops when `V` stops moving; if it did not, the reported number of sweeps would show it, and I would not use its score as "the optimum" in the regret tables.
- *Fee `K` not above 0:* P7 refuses it (the last cell lists `FIXED_COST <= 0` as missing).
- *Budget smaller than the sweep needs:* the sweep needs at least 2 episodes per level (2,200 days); P7(c) reports the days actually used, so the comparison is not silently unfair.

## 3. Constraints, assumptions and the reason for the split

**Constraints.**

- *Same scoring for everyone (P2):* every policy, from every route, is scored by the same exact endless-shop return with the same γ = 0.95 and start stock 5. No route may be scored by its own training signal.
- *Information a route may use:* P3 may only simulate; P4 may only read the model and uses no days; P5 may only learn from experienced days and may not read `p_next` or `reward`.
- *Same conditions for the comparison (P6, P7):* same shop, same γ, same ten seeds for the routes that use randomness. In P7(c) the two day-spending routes get the same number of days.
- *Truncation, not termination (P5):* the calendar cuts a 100-day episode, but the shop has no end state, so the last day's update still looks ahead.
- *Practical:* numpy only, no GPU and no cost; the reference run takes about half a minute.
- *Reading the results:* a difference between two routes smaller than the spread across seeds is not a finding.

**Assumptions** (and where each matters).

1. The demand distribution is stationary and known to P4 exactly (P4, P2): value iteration's "optimum" is optimal for that model of the shop.
2. The simulator and the model describe the same shop (P3, P4, P5, P2): otherwise the routes would not be compared on one problem.
3. The state is the stock alone (lead time is zero; unmet demand is lost, not backlogged) (P1, all routes): this is what makes the problem a Markov decision process with 11 states.
4. γ = 0.95 and start stock 5 represent the manager's horizon (P2, P6, P7): a shop that cares only about the next days would score the routes differently.
5. Ten seeds are enough to see the typical spread of the two randomised routes (P6, P7): they are not enough to estimate rare bad runs well.
6. The synthetic prices are only illustrative (P1, P7): conclusions about the *ranking* of routes may transfer to a real shop, numbers in tenge do not.
7. A simulator day is as cheap as I need it to be (P3, P5): in a real shop a day is a day, which is the central reason P8 cannot just pick the route with the lowest regret.

**Why this split.** I split by *what a part needs and gives* rather than by notebook section. The three routes are separated because they differ in exactly the thing the task is about (simulator, model, or experience only), so each one can be judged against what it is allowed to use. Scoring (P2) is kept outside the routes and shared, so that "one scoring rule for all routes" is true by construction and can be checked in one place. The experiments (P6, P7) contain no route logic, only repetition and reporting, so a change of the shop or the budget does not touch the routes.

**Alternative split considered and rejected.** Splitting by *model-based vs. model-free*, with each of the two groups doing its own scoring and reporting: (i) model-based (sweep + value iteration), (ii) model-free (Q-learning). I rejected it because the sweep does not use the model but is not a learner either, so it fits neither group cleanly, and because it puts the scoring inside each group, so "all routes scored by the same rule" could no longer be checked in one place. A second rejected option was one monolithic "find the best policy" step with the comparison at the end: it would hide which route used which information and make the day-budget comparison (P7c) impossible to state.

**The single assumption that would hurt most if wrong.** Assumptions 1 and 2 together: that the demand model used by value iteration and by the exact scoring is the real shop's demand. If real demand differed or drifted, value iteration's policy would still be "exactly optimal" for the wrong shop, the regret of every route would be measured against the wrong optimum, and the one route that does not rely on the table (Q-learning, which keeps adapting) would be the one whose ranking I should trust least from this comparison. The whole comparison rests on the shop being a fixed, correctly specified, Markov problem.
