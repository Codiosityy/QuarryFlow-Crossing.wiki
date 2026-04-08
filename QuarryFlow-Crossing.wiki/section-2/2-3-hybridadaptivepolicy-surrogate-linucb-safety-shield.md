# HybridAdaptivePolicy: Surrogate + LinUCB + Safety Shield

Loading...


# HybridAdaptivePolicy: Surrogate + LinUCB + Safety Shield

Relevant source files

  * (src/quarryflow/domain_types.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py)
  * (src/quarryflow/hybrid.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py)
  * (src/quarryflow/model.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py)
  * (src/quarryflow/policy.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py)



The `HybridAdaptivePolicy` is the most advanced control layer in the QuarryFlow Crossing system. it integrates three distinct decision-making components: a **BootstrapSurrogateEnsemble** for outcome prediction with uncertainty estimation, a **LinUCBResidual** contextual bandit for online exploration and residual learning, and a **Safety Shield** for rule-based vetoing of high-risk actions.

### Architecture Overview

The policy operates by scoring every available `PolicyAction` defined in the `ScenarioConfig`. It combines supervised learning (surrogate) with reinforcement learning (bandit) to handle both known traffic patterns and novel scenarios encountered during online simulation.

#### Decision Flow Diagram

The following diagram illustrates how a single decision is reached when `decide()` is called.

```mermaid
graph TD
 
   A["Simulator.step()"] --> B["HybridAdaptivePolicy.decide()"]
B --> C["build_snapshot()"]
C --> D["Iterate DEFAULT_ACTIONS"]
subgraph "Scoring Engine"
 
       D --> E["BootstrapSurrogateEnsemble.predict_row_with_uncertainty()"]
E --> F["LinUCBResidual.score()"]
F --> G["_priority_adjustment()"]
end
    
 
   G --> H["Combined Score Calculation"]
H --> I["Safety Shield (Veto Mechanism)"]
I -- "Vetoed" --> J["Fallback Action (StaticAlternating)"]
I -- "Passed" --> K["Select Max Score Action"]
K --> L["Record DecisionTrace"]
L --> M["Return PolicyAction"]
```



Sources: [src/quarryflow/policy.py:270-320](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L270-L320) [src/quarryflow/policy.py:348-385](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L348-L385)

* * *

### Core Components

#### 1\. BootstrapSurrogateEnsemble

The surrogate ensemble provides a "mean" prediction of the `HorizonOutcome` (e.g., expected throughput, waiting time) and an uncertainty measure (standard deviation) across multiple models.

  * **Uncertainty Penalty** : The policy subtracts a weighted standard deviation from the reward to discourage actions where the model has low confidence [src/quarryflow/policy.py:355-360](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L355-L360)
  * **Utility Calculation** : Predictions are converted to a scalar reward using weights defined in `AdaptivePolicyConfig` [src/quarryflow/domain_types.py:212-225](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L212-L225)



#### 2\. LinUCBResidual Bandit

The `LinUCBResidual` class implements a contextual multi-armed bandit logic that learns the "residual" reward—the difference between the surrogate's prediction and the actual simulated outcome.

  * **Feature Vector** : Uses `StateVectorBuilder` to construct a 1D array of traffic features and one-hot encoded actions [src/quarryflow/hybrid.py:58-104](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L58-L104)
  * **Exploration** : Uses the Upper Confidence Bound (UCB) formula: `score = mean + alpha * bonus`, where the bonus is derived from the covariance matrix `A` [src/quarryflow/hybrid.py:141-154](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L141-L154)



#### 3\. Safety Shield (Veto Mechanism)

Before an action is finalized, it must pass the `_apply_safety_shield` logic. This ensures that ML-driven optimization does not override critical safety or fairness constraints.

Veto Type| Condition| Logic  
---|---|---  
**Occupancy Risk**| `occupancy_risk > threshold`| Vetoes `free_release` if the crossing box is dangerously crowded [src/quarryflow/policy.py:421-424](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L421-L424)  
**Fairness Gap**| `fairness_gap > threshold`| Vetoes `priority` or `free` if one side has been waiting significantly longer than the other [src/quarryflow/policy.py:426-431](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L426-L431)  
**Wrong-Side Risk**| `wrong_side_share > threshold`| Vetoes `free_release` if vehicles are increasingly using the opposite lane to bypass queues [src/quarryflow/policy.py:433-437](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L433-L437)  
  
Sources: [src/quarryflow/policy.py:413-442](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L413-L442) [src/quarryflow/domain_types.py:191-193](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L191-L193)

* * *

### Data Flow: From Snapshot to Action

The transformation of raw simulation state into a policy decision involves mapping domain entities to numerical feature vectors.

```mermaid
classDiagram
    class CrossingStateSnapshot {+float queue_left\n+float disorder_index\n+float occupancy_risk\n+to_feature_row()}
    class StateVectorBuilder {+build(snapshot, action_name, config)\n+as_array()}
    class LinUCBResidual {+np.ndarray A\n+np.ndarray b\n+score(row)\n+update(row, residual)}
    class HybridAdaptivePolicy {+BootstrapSurrogateEnsemble ensemble\n+LinUCBResidual bandit\n+decide(simulator)}

    CrossingStateSnapshot --> StateVectorBuilder : Input
    StateVectorBuilder --> HybridAdaptivePolicy : Feature Dict
    HybridAdaptivePolicy --> LinUCBResidual : score(row)
```



Sources: [src/quarryflow/hybrid.py:58-128](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L58-L128) [src/quarryflow/hybrid.py:129-174](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L129-L174)

* * *

### Online Learning and Decision Tracing

#### Training Mode

If `training_mode` is enabled, the policy records the state and chosen action. When the simulation provides the actual `HorizonOutcome`, the policy calculates the residual and updates the bandit's internal weights (`theta`) via `bandit.update()` [src/quarryflow/policy.py:403-411](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L403-L411)

#### DecisionTrace

For every decision, a `DecisionTrace` is generated and stored in `simulator.decision_history`. This is used by the Streamlit dashboard to visualize the "reasoning" behind an action.

**Trace Attributes:**

  * **Base Utility** : The reward calculated from surrogate predictions [src/quarryflow/policy.py365](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L365-L365)
  * **LinUCB Mean/Bonus** : The exploration and exploitation components of the bandit score [src/quarryflow/policy.py:367-368](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L367-L368)
  * **Priority Adjustment** : Heuristic bonuses/penalties (e.g., penalty for "free" mode during high disorder) [src/quarryflow/policy.py:63-98](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L63-L98)
  * **Veto Status** : Boolean flag indicating if the Safety Shield triggered [src/quarryflow/policy.py382](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L382-L382)



Sources: [src/quarryflow/domain_types.py:229-246](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L229-L246) [src/quarryflow/policy.py:361-385](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L361-L385)

### Key Functions Reference

Function| Location| Description  
---|---|---  
`decide()`| `policy.py:270`| Entry point for the simulator. Orchestrates scoring and vetoing.  
`_decide_with_hybrid()`| `policy.py:348`| Core logic for combining surrogate uncertainty and bandit scores.  
`_apply_safety_shield()`| `policy.py:413`| Implementation of the three-tier veto system.  
`update_bandit()`| `policy.py:403`| Performs the online update of the LinUCB `A` and `b` matrices.  
`StateVectorBuilder.build()`| `hybrid.py:64`| Maps a snapshot and action to the `FEATURE_COLUMNS` schema.  
  
Sources: (src/quarryflow/policy.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py) (src/quarryflow/hybrid.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py)
