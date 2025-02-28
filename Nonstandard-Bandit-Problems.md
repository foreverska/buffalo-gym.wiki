# Nonstandard Bandits

Nonstandard bandits refer to environments without well-documented history and details in existing literature pre-dating their inclusion in Buffalo-gym.  For an overview of how Buffalo-gym classifies environemnts, see [Guiding Principles](https://github.com/foreverska/buffalo-gym/wiki#guiding-principles).  Suppose there is an environment in the non-standard list that has published literature about it before its introduction in this library. In that case, we welcome contributions to improve attribution accuracy.  "Bandit Name" is the environment name that fits the theme of typical bandit naming.   "Buffalo Name" is the colloquial name for the environment in the library.  Short Description and Unique usefulness build an "elevator pitch" for the bandit problem.  Short description gives a summary of mechanics while unique usefulness gives a hint as to why it is interesting.

| Bandit Name | Buffalo Name | Short Description | Unique usefulness |
|-----------------|--------------|-------------------|-------------------|
| ContextualBandit | BuffaloTrail | StatefulBandit with hidden historical dependency | Measures ability to recognize historical dependency | 
| SymbolicStateBandit |  | Bandits have states which do not correlate with arm rewards | Measures worst case performance of a stateful algorithm | 

# Usage

Use either the Literature or the Buffalo name and a version suffix in gym.  Optionally set one or more parameter to a non-default value.

```
import gymnasium  
import buffalo_gym

env = gym.make("BuffaloTrail-v0", arms=5, optimal=2, seed=42)

observation, reward, done, info = env.step(action=0)
```
The following sections will give a description of each environment along with their parameters and version suffixes.

# StatefulBandit

In a stateful bandit, there is an assumption that the present state is all that is needed to make a complete decision.  In contrast, a contextual bandit has a hidden dependence on state history.  When the bandit traverses a specific sequence of states, if the agent chooses the correct action in the final state, one of the actions gives a "jackpot" reward.  This formulation isolates an algorithm's ability to recognize historical dependence free of the exploration of sequences of states.

To illustrate, consider the following scenarios:
In contextual bandits, under state 1 and state 2, the rewards for all actions remain static.  Under stateful, the secret sequence may be 1->2, and if arm 3 is pulled in state 2 of this sequence, a jackpot reward is given.  If the agent pulls arm 3 in the second state 2 of sequence 2 -> 2, the reward is just the reward specified by the underlying arm distribution.

In this environment, the agent faces two challenges: 1) identifying the reward structure of individual arms across states and 2) discerning historical dependencies that lead to jackpot rewards.

The difficulty of the environment can be increased by increasing the length of the sequence necessary to trigger the jackpot state.  Further, the difficulty can be dramatically increased by forcing aliasing.  Under aliasing, two states or subsequences of states look the same but require different actions to achieve optimality (e.g. 1 -> 2 -> 1 -> 2).  An arm may be suboptimal in all but the final state.  An agent with only two states of history might struggle to differentiate between two similar-looking sequences, leading to confusion about why a jackpot gets awarded.  In the case of the Buffalo environment, a rudimentary algorithm forces the sequence to contain the same state multiple times before reaching the jackpot state.

| Parameter | Default | Description|
|------------|---------|------------|
| arms | 10 | Number of available actions (arms) the agent can choose from. |
| states | 2 | Number of states; each state has distinct reward distributions for the arms. |
| optimal_arms | 1 | Number of arms with the highest expected reward. |
| sequence_length |  5 | The length of the secret sequence in states |
| force_aliasing | False | Setting to force aliasing of secret sequence(s) |
| goal_reward | 100.0 | Reward for choosing the right action in the jackpot state|
| dynamic_rate | None | Frequency (in pulls) at which arm means are redrawn.  Set to None to keep means static.  This does not affect goal sequences or their rewards. |
   goal_rate | None | number of steps between drawing new secret sequence.  Set to None to keep the goal static. |
| pace | 5 |  Number of pulls between state transitions  
| seed | None | The randomness seed, none indicates not to seed. |
| optimal_mean | 10 | Expected reward for optimal arms. |
| optimal_std | 1 | Reward variability for optimal arms. |
| min_suboptimal_mean | 0 | Minimum value of suboptimal arm mean when drawn |
| max_suboptimal_mean | 5 | Maximum value of suboptimal arm mean when drawn |
| suboptimal_std | 1 | Reward variability for suboptimal arms. | 

v0: Initial version of the environment

# SymbolicStateBandit

The Contextual Bandit problem assumes that the states provide meaningful information about the arm rewards.  On the other hand, the Symbolic State Bandit assumes that states are only symbolic and have no inherent correlation to arm rewards.  This problem has two forms:  1) the state changes, but the underlying rewards do not, and 2) the reward distributions change every time the state changes.  For example, in the first form, all states might represent the same reward distribution regardless of the state label.  Each state might generate a new reward distribution in the second form, making state information unreliable.  In practical settings, the first form may correspond to extraneous state information. In contrast, the second form reflects state information unrelated to underlying problem dynamics.

For the first form, set the dynamic rate to a value other than pace (or None).  For the second form, set a dynamic rate equal to the pace.

Both of these cases test an algorithm's worst-case performance when an environment violates the contextual assumption.  Algorithms relying heavily on contextual assumptions may overfit to misleading state labels, leading to systematic errors in decision-making.  This worst-case scenario can be important to test as practitioners may deploy the algorithm to environments where this is true or where the agent does not have enough information for informative states.  If the algorithm holds the classic assumption of informative states too staunchly, it will have trouble learning in this environment.  It can also measure an algorithm's ability to generalize effectively.  Generalization in this environment may involve recognizing when all states share identical reward distributions or disregarding state information entirely.

| Parameter | Default | Description|
|------------|---------|------------|
| arms | 10 | Number of available actions (arms) the agent can choose from. |
| states | 2 | Number of states; each state has distinct reward distributions for the arms. |
| optimal_arms | 1 | Number of arms with the highest expected reward. |
| dynamic_rate | None | Frequency (in pulls) at which arm means are redrawn.  Set to None to keep means static. |
| pace | 5 |  Number of pulls between state transitions |
| seed | None | The randomness seed, none indicates not to seed. |
| optimal_mean | 10 | Expected reward for optimal arms. |
| optimal_std | 1 | Reward variability for optimal arms. |
| min_suboptimal_mean | 0 | Minimum value of suboptimal arm mean when drawn |
| max_suboptimal_mean | 5 | Maximum value of suboptimal arm mean when drawn |
| suboptimal_std | 1 | Reward variability for suboptimal arms. | 

v0: Initial version of the environment

# Fatigue Bandit

## Overview
The **Fatigue Bandit** is a nonstandard bandit problem where arms experience diminishing returns when pulled too frequently. This introduces a *restless* element to the problem, where optimal strategies must balance immediate reward with long-term sustainability.  Each arm in the Fatigue Bandit has a *base mean* reward that degrades with consecutive selections. However, when an arm is not chosen, it gradually recovers towards its original mean. This dynamic creates an exploration-exploitation dilemma with an additional temporal component.

- **Fatigue Effect**: Selecting an arm reduces its effective mean reward based on a *fatigue rate*.
- **Recovery Effect**: Unselected arms recover towards their base means at a *recovery rate*.
- **Stochastic Rewards**: The observed reward from each arm follows a Gaussian distribution with a tunable standard deviation.
- **Minimum Reward Constraint**: Arms cannot fall below a specified minimum reward threshold.

| Parameter       | Default Value | Description |
|---------------|-------------|---------------|
| `arms`         | 5 | Number of arms in the bandit. |
| `base_mean`    | 10.0 | Mean reward value of each arm before fatigue effects. |
| `mean_variability` | 2.0 | Range of variation in the base mean rewards across arms. |
| `fatigue_rate` | 1.0 | The rate at which an arm's reward decreases when pulled. |
| `recovery_rate` | 0.5 | The rate at which an arm's reward recovers when not selected. |
| `min_reward`   | 0.0 | The minimum possible mean reward for an arm. |
| `reward_std`   | 1.0 | Standard deviation of the reward distribution. |
| `seed`         | None | Random seed for reproducibility. |

## Relation to Literature
The Fatigue Bandit shares similarities with **Restless Bandits with Controlled Restarts** ([Ortner & Aalto, 2019](https://arxiv.org/pdf/1910.14354)). However, our formulation simplifies the problem by focusing on *passive recovery* rather than explicit restart mechanisms.


