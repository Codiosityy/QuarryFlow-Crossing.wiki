# Control Policies

Relevant source files

  * (src/quarryflow/config.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/config.py)
  * (src/quarryflow/domain_types.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py)
  * (src/quarryflow/policy.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py)



Control Policies define the decision-making logic used by the `RailwayCrossingSimulator` to manage vehicle flow once the physical barrier opens. While the simulator handles the physics and micro-behaviors of vehicles, the policy layer determines which directions are prioritized and whether flow should be free, alternating, or delayed to ensure safety and efficiency.

### Policy Hierarchy and Infrastructure

The system employs a hierarchical approach to control, ranging from simple static rules to complex hybrid models that combine machine learning with safety heuristics. All policies interact with the simulator via a `decide` method, which receives the current simulator state and returns a `PolicyAction`.

#### The PolicyAction Dataclass

The `PolicyAction` [src/quarryflow/domain_types.py:40-48](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L40-L48) is the primary instruction set sent to the simulator. It contains several tuning parameters that influence driver behavior:

  * **`mode`** : Can be `free`, `alternating`, or `priority` [src/quarryflow/config.py:123-158](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/config.py#L123-L158)
  * **`burst_seconds`** : The duration a specific side is allowed to flow before a switch [src/quarryflow/domain_types.py:43](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L43-L43)
  * **`settling_delay`** : A mandatory pause before releasing vehicles to allow the "disorder zone" to clear [src/quarryflow/domain_types.py:44](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L44-L44)
  * **`discipline_bonus`** : A multiplier that reduces aggressive behaviors (like wrong-side queuing) when a structured policy is active [src/quarryflow/domain_types.py:47](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L47-L47)



#### Decision Logic Flow

The following diagram illustrates how the `RailwayCrossingSimulator` requests a decision and how different policy types fulfill it.

**Policy Decision Flow**

```mermaid
graph TD
    subgraph "Simulation Loop"
        SIM["RailwayCrossingSimulator"] -- "decide(simulator)" --> BASE_P["Policy Interface"]
end

    subgraph "Policy Implementations"
 
       BASE_P --> FREE["FreeFlowPolicy"]
BASE_P --> ALT["StaticAlternatingPolicy"]
BASE_P --> ADAPT["AdaptivePolicy"]
BASE_P --> HYBRID["HybridAdaptivePolicy"]
end

    subgraph "Code Entities"
        FREE --- FFP_CLASS["FreeFlowPolicy Class"]
ALT --- SAP_CLASS["StaticAlternatingPolicy Class"]
ADAPT --- AP_CLASS["AdaptivePolicy Class"]
HYBRID --- HAP_CLASS["HybridAdaptivePolicy Class"]
end

 
   FFP_CLASS --> ACT_F["PolicyAction(mode='free')"]
SAP_CLASS --> ACT_A["PolicyAction(mode='alternating')"]
AP_CLASS --> HEUR["_decide_heuristically"]
AP_CLASS --> ROLL["_decide_with_rollout"]
HAP_CLASS --> SHIELD["Safety Shield Veto"]
```



Sources: [src/quarryflow/policy.py:102-136](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L102-L136) [src/quarryflow/domain_types.py:40-48](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L40-L48)

* * *

### [Baseline Policies: FreeFlow, StaticAlternating, and PolicyAction](section-2/2-1-baseline-policies-freeflow-staticalternating-and-policyaction.md)

Baseline policies represent "dumb" controllers that do not react to real-time traffic conditions. They are used as benchmarks to measure the improvement provided by adaptive systems.

  * **`FreeFlowPolicy`** : Always returns the `free_release` action, allowing all vehicles to move simultaneously, often leading to high disorder [src/quarryflow/policy.py:110-114](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L110-L114)
  * **`StaticAlternatingPolicy`** : Implements a fixed-time "traffic light" behavior, alternating flow between sides regardless of queue length [src/quarryflow/policy.py:118-122](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L118-L122)
  * **`FixedActionPolicy`** : A wrapper used to force the simulator into a specific `PolicyAction` from the `DEFAULT_ACTIONS` list [src/quarryflow/policy.py:102-106](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L102-L106)



For details, see [Baseline Policies: FreeFlow, StaticAlternating, and PolicyAction](section-2/2-1-baseline-policies-freeflow-staticalternating-and-policyaction.md).

* * *

### [AdaptivePolicy: Heuristic and Rollout Decision-Making](section-2/2-2-adaptivepolicy-heuristic-and-rollout-decision-making.md)

The `AdaptivePolicy` class introduces reactive intelligence. It evaluates the current `CrossingStateSnapshot` and chooses an action based on three possible paths:

  1. **Heuristic** : Uses hardcoded rules in `_decide_heuristically` to pick actions based on queue thresholds [src/quarryflow/policy.py:186-200](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L186-L200)
  2. **Rollout** : Uses the simulator's `evaluate_horizon` method to "look ahead" and pick the action that yields the best projected reward [src/quarryflow/policy.py:154-184](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L154-L184)
  3. **Model-Based** : Uses a trained `SurrogateModel` to predict outcomes without running a full simulation [src/quarryflow/policy.py:138-152](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L138-L152)



For details, see [AdaptivePolicy: Heuristic and Rollout Decision-Making](section-2/2-2-adaptivepolicy-heuristic-and-rollout-decision-making.md).

* * *

### [HybridAdaptivePolicy: Surrogate + LinUCB + Safety Shield](section-2/2-3-hybridadaptivepolicy-surrogate-linucb-safety-shield.md)

The `HybridAdaptivePolicy` is the most advanced controller. It combines machine learning predictions with a "Safety Shield" to prevent catastrophic decisions.

**Hybrid Decision Components**

Component| Code Entity| Role  
---|---|---  
**Prediction**| `BootstrapSurrogateEnsemble`| Predicts `HorizonOutcome` (throughput, risk, etc.)  
**Exploration**| `LinUCBResidual`| Adds a contextual bandit bonus to explore uncertain actions  
**Safety**| `Safety Shield`| Vetoes actions that exceed `occupancy_risk` or `fairness_gap` thresholds  
**Features**| `StateVectorBuilder`| Converts snapshots into ML-ready vectors  
  
This policy uses an `uncertainty_penalty_weight` [src/quarryflow/domain_types.py:189](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L189-L189) to discount actions where the ensemble models disagree, ensuring robust performance in chaotic scenarios.

For details, see [HybridAdaptivePolicy: Surrogate + LinUCB + Safety Shield](section-2/2-3-hybridadaptivepolicy-surrogate-linucb-safety-shield.md).

* * *

### Policy Configuration and Rewards

All adaptive decisions are governed by the `AdaptivePolicyConfig`. This class defines the NODE["reward function (src/quarryflow/domain_types.py:212-228)"](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L212-L228) used to score actions.

**Reward Scoring Weights**

Metric| Weight Attribute| Purpose  
---|---|---  
**Throughput**| `throughput_weight` (3.0)| Maximize vehicles cleared [src/quarryflow/domain_types.py:181](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L181-L181)  
**Risk**| `occupancy_risk_weight` (15.0)| Minimize collision probability [src/quarryflow/domain_types.py:184](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L184-L184)  
**Fairness**| `fairness_gap_weight` (8.0)| Prevent one side from being starved [src/quarryflow/domain_types.py:185](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L185-L185)  
**Wrong Side**| `wrong_side_weight` (6.0)| Penalize lane-splitting and counter-flow [src/quarryflow/domain_types.py:186](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L186-L186)  
  
Sources: [src/quarryflow/domain_types.py:180-203](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L180-L203) [src/quarryflow/policy.py:63-98](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L63-L98)

