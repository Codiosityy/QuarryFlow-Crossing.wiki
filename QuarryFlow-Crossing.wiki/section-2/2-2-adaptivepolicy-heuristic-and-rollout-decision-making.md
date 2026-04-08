# AdaptivePolicy: Heuristic and Rollout Decision-Making

Loading...


# AdaptivePolicy: Heuristic and Rollout Decision-Making

Relevant source files

  * (src/quarryflow/domain_types.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py)
  * (src/quarryflow/hybrid.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py)
  * (src/quarryflow/policy.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py)



The `AdaptivePolicy` class is the primary intelligent controller within the QuarryFlow Crossing system. Unlike baseline policies that follow static rules, `AdaptivePolicy` dynamically selects the optimal `PolicyAction` by evaluating current traffic conditions against a weighted reward function. It supports three distinct decision paths of increasing complexity: heuristic-based scoring, simulation-based rollouts, and model-based inference.

### Decision Path Selection

The `decide` method in `AdaptivePolicy` acts as a dispatcher, selecting the most sophisticated available evaluation method based on the current state of the policy and the simulator [src/quarryflow/policy.py:130-136](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L130-L136)

Path| Condition| Description  
---|---|---  
**Model-Based**| `self.model.is_fitted` is True| Uses a trained surrogate model to predict `HorizonOutcome` and selects the action with the highest rewarded utility.  
**Rollout-Based**|  Simulator has `evaluate_horizon`| Runs short-term parallel simulations for candidate actions to measure actual projected outcomes.  
**Heuristic-Based**|  Default Fallback| Uses the `_priority_adjustment` function to score actions based on immediate snapshot metrics.  
  
Sources: [src/quarryflow/policy.py:126-137](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L126-L137)

### Heuristic Logic and Priority Adjustment

The `_priority_adjustment` function serves as a safety and common-sense layer. It modifies the score of an action based on domain-specific rules that penalize dangerous or inefficient behaviors regardless of the predicted outcome [src/quarryflow/policy.py:63-98](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L63-L98)

#### Key Heuristic Rules:

  * **Disorder Penalty** : Penalizes `free` release modes if the `disorder_index` exceeds `free_mode_disorder_threshold` [src/quarryflow/policy.py:70-71](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L70-L71)
  * **Wrong-Side Penalty** : Penalizes `free` release if `wrong_side_queue_share` is high [src/quarryflow/policy.py:72-73](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L72-L73)
  * **Pressure Imbalance** : Penalizes `priority` actions that favor the side with less traffic pressure [src/quarryflow/policy.py:74-78](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L74-L78)
  * **Congestion Bonus** : Adds a bonus to `alternating` modes when total queue counts exceed the `alternating_high_queue_threshold` to prevent gridlock [src/quarryflow/policy.py:79-80](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L79-L80)
  * **Settling Delay** : Encourages actions with `settling_delay > 0` if reaction times are sluggish or wrong-side encroachment is high [src/quarryflow/policy.py:81-90](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L81-L90)



Sources: [src/quarryflow/policy.py:63-98](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L63-L98) [src/quarryflow/domain_types.py:180-203](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L180-L203)

### Rollout Decision-Making

When performing rollouts, the policy does not evaluate every possible action in the `ScenarioConfig`. Instead, it filters for `_rollout_candidates` to save computational resources [src/quarryflow/policy.py:155-165](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L155-L165)

#### Candidate Selection Logic (`_rollout_candidates`):

  1. **Always Include** : `free_release` and `alternating_4s` (the primary baselines) [src/quarryflow/policy.py:186-187](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L186-L187)
  2. **Conditional Priority** : If `pressure_imbalance` is significant, it adds the corresponding `priority_left` or `priority_right` action [src/quarryflow/policy.py:189-192](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L189-L192)
  3. **Settling Actions** : If the `disorder_index` is high, it adds `settle_free` or `settle_alternating` to the candidate list [src/quarryflow/policy.py:193-195](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L193-L195)



The simulator then executes `evaluate_horizon` for each candidate, returning a `HorizonOutcome` which is converted into a scalar score using `AdaptivePolicyConfig.reward()` [src/quarryflow/policy.py:162-167](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L162-L167)

Sources: [src/quarryflow/policy.py:154-197](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L154-L197) [src/quarryflow/domain_types.py:212-225](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L212-L225)

### Reward Weights and Scoring

The `AdaptivePolicyConfig` defines the "values" of the controller. The `reward` function transforms a `HorizonOutcome` (containing throughput, wait times, etc.) into a single float [src/quarryflow/domain_types.py:179-225](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L179-L225)

#### AdaptivePolicy Reward Components

Metric| Weight Parameter| Impact  
---|---|---  
Throughput| `throughput_weight` (3.0)| Positive  
Waiting Time| `waiting_time_weight` (0.7)| Negative  
Max Congestion| `congestion_weight` (0.08)| Negative  
Occupancy Risk| `occupancy_risk_weight` (15.0)| Negative  
Fairness Gap| `fairness_gap_weight` (8.0)| Negative  
Wrong Side Share| `wrong_side_weight` (6.0)| Negative  
  
Sources: [src/quarryflow/domain_types.py:180-190](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L180-L190) [src/quarryflow/domain_types.py:212-225](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L212-L225)

### Implementation Diagrams

#### AdaptivePolicy Decision Flow

This diagram illustrates how `AdaptivePolicy.decide` navigates between the three implementation paths.

```mermaid
graph TD
    subgraph "AdaptivePolicy::decide"
 
   START["decide(simulator)"] --> SNAP["simulator.build_snapshot()"]
SNAP --> IS_FITTED{"self.model.is_fitted?"}
IS_FITTED -- "Yes" --> MODEL_PATH["_decide_with_model()"]
IS_FITTED -- "No" --> HAS_ROLLOUT{"Simulator has evaluate_horizon?"}
HAS_ROLLOUT -- "Yes" --> ROLLOUT_PATH["_decide_with_rollout()"]
HAS_ROLLOUT -- "No" --> HEURISTIC_PATH["_decide_heuristically()"]
MODEL_PATH --> BEST_ACTION["Return PolicyAction"]
ROLLOUT_PATH --> BEST_ACTION
 
   HEURISTIC_PATH --> BEST_ACTION
    end

    subgraph "Scoring Logic"
 
   MODEL_PATH --> PREDICT["model.predict_row()"]
PREDICT --> REWARD["AdaptivePolicyConfig.reward(outcome)"]
REWARD --> ADJ["_priority_adjustment(action, snapshot)"]
ROLLOUT_PATH --> EVAL["simulator.evaluate_horizon()"]
EVAL --> REWARD
    end
```



Sources: [src/quarryflow/policy.py:126-175](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L126-L175) [src/quarryflow/domain_types.py:212-225](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L212-L225)

#### Data Structure Mapping: Snapshot to Reward

This diagram bridges the `CrossingStateSnapshot` data produced by the simulation engine to the scoring mechanisms used by the `AdaptivePolicy`.

```mermaid
classDiagram
    class CrossingStateSnapshot {+float disorder_index\n+float occupancy_risk\n+float pressure_imbalance\n+float wrong_side_queue_share\n+to_feature_row()}

    class HorizonOutcome {+float throughput\n+float average_waiting_time\n+float occupancy_risk_horizon}

    class AdaptivePolicyConfig {+float throughput_weight\n+float occupancy_risk_weight\n+reward(HorizonOutcome) float}

    class PolicyAction {+str mode\n+str priority_side\n+float settling_delay}

    CrossingStateSnapshot --> HorizonOutcome : Simulated via evaluate_horizon()
    CrossingStateSnapshot --> PolicyAction : Validated via _priority_adjustment()
    HorizonOutcome --> AdaptivePolicyConfig : Scored via reward()
    AdaptivePolicyConfig ..> PolicyAction : Selects best
```



Sources: [src/quarryflow/domain_types.py:105-131](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L105-L131) [src/quarryflow/domain_types.py:164-174](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L164-L174) [src/quarryflow/domain_types.py:179-206](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L179-L206) [src/quarryflow/policy.py:63-98](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L63-L98)
