# Label-Efficient Alternating Regret

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/label-efficient-alternating-regret.html) | [DOI](https://doi.org/10.5281/zenodo.25713200)

How often must an online learner observe reward vectors to keep alternating regret bounded?

Each reward counts for two consecutive decisions, but the learner can inspect only B of the T reward vectors. For K experts, the optimal expected regret scales as the minimum of T, T√(log K/B) and (T/B)² log K. A constant observation fraction therefore suffices for bounded regret at fixed K. The same expected rate holds under independent observation with probability B/T, although high-probability guarantees distinguish random erasures from a hard budget near complete feedback. The paper also determines the rates for a related oracle that reveals a best action before play, including the vanishing cost near full query budgets.

Keywords: online learning, alternating regret, label efficient prediction, limited feedback, best-action queries, minimax regret
