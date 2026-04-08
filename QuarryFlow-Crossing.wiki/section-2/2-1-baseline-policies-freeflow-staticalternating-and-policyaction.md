# Baseline Policies: FreeFlow, StaticAlternating, and PolicyAction

Loading...


# Baseline Policies: FreeFlow, StaticAlternating, and PolicyAction

Relevant source files

  * (src/quarryflow/config.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/config.py)
  * (src/quarryflow/domain_types.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py)
  * (src/quarryflow/policy.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py)



This page documents the foundational control mechanisms of the QuarryFlow Crossing simulation. It covers the `PolicyAction` data structure, which defines the physical constraints of vehicle release, and the baseline policies used as benchmarks against more advanced adaptive controllers.

## PolicyAction Dataclass

The `PolicyAction` class is the primary interface between a control policy and the `RailwayCrossingSimulator`. It encapsulates the parameters that dictate how traffic is metered once the crossing barrier opens.

Parameter| Type| Description  
---|---|---  
`name`| `str`| Unique identifier for the action (e.g., "alternating_4s").  
`mode`| `str`| The operational logic: `free`, `alternating`, or `priority`.  
`burst_seconds`| `float`| Duration (seconds) a side is allowed to flow before switching (in `alternating` mode).  
`settling_delay`| `float`| Initial pause after the barrier opens to allow "disorder" to settle before releasing flow.  
`priority_side`| `str | None`| Specifies `left` or `right` for the `priority` mode.  
`priority_window`| `float`| The initial duration the `priority_side` is given exclusive access.  
`discipline_bonus`| `float`| A multiplier/scalar used by the simulator to model improved driver compliance under structured control.  
  
### Default Action Library

The system defines a standard set of actions in `DEFAULT_ACTIONS` to ensure consistent benchmarking across different scenarios.

  * **`free_release`** : No restrictions; vehicles from both sides attempt to cross simultaneously as soon as the barrier opens.
  * **`alternating_4s` / `6s`**: Switches flow between left and right sides every 4 or 6 seconds.
  * **`settle_then_alt`** : Introduces a 2-second `settling_delay` followed by 4-second alternating bursts.
  * **`priority_left` / `right`**: Grants one side an 8-second `priority_window` before reverting to standard alternating flow.



**Sources:**

  * [src/quarryflow/domain_types.py:39-48](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L39-L48) (Class definition)
  * [src/quarryflow/config.py:122-159](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/config.py#L122-L159) (`DEFAULT_ACTIONS` definition)



* * *

## Baseline Policy Implementations

Baseline policies are "dumb" controllers that do not react to real-time traffic conditions. They return a pre-configured `PolicyAction` regardless of the `CrossingStateSnapshot`.

### FreeFlowPolicy

Implements a "laissez-faire" approach. It always returns the `free_release` action. While this maximizes theoretical throughput in low-density scenarios, it often leads to high `disorder_index` and `occupancy_risk` in congested scenarios due to head-on conflicts in the crossing box.

### StaticAlternatingPolicy

Always returns a fixed alternating action (defaulting to `alternating_4s`). This enforces discipline and reduces conflicts but may lead to "fairness gaps" if one side has a significantly larger queue than the other.

### FixedActionPolicy

A generic wrapper used to force the simulator to use a specific action by name. This is extensively used during **Rollout Decision-Making** where the simulator evaluates a horizon by simulating a "fixed" future.

**Sources:**

  * [src/quarryflow/policy.py:102-123](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L102-L123) (Policy class definitions)
  * [src/quarryflow/policy.py:23-27](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L23-L27) (`find_action` utility)



* * *

## Policy Logic and Data Flow

The following diagram illustrates how the `PolicyAction` parameters are consumed by the simulation logic to influence vehicle behavior.

### Diagram: From Policy Definition to Simulation Impact
NODE["This diagram maps the PolicyAction attributes to the physical constraints enforced in the RailwayCrossingSimulator."]
**Sources:**

```mermaid
graph TD
    subgraph "Natural Language Space"
 
       A["Control Strategy"] --> B["Discipline & Timing"]
A --> C["Directional Flow"]
end

    subgraph "Code Entity Space: PolicyAction"
        D["PolicyAction (domain_types.py)"]
D -->|settling_delay| E["Initial Wait"]
D -->|burst_seconds| F["Switch Interval"]
D -->|discipline_bonus| G["Behavior Modifier"]
D -->|priority_side| H["Side Selection"]
end

    subgraph "Code Entity Space: Simulator Logic"
        I["RailwayCrossingSimulator (simulator.py)"]
E --> I
 
       F --> I
 
       G --> J["VehicleAgent (domain_types.py)"]
H --> I
        
 
       I -->|step| K["CrossingStateSnapshot"]
end

 
   K -->|feedback| L["Policy.decide()"]
L --> D
```


  * [src/quarryflow/domain_types.py:39-48](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L39-L48)
  * [src/quarryflow/domain_types.py:71-101](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L71-L101)
  * [src/quarryflow/policy.py:130-136](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L130-L136)



* * *

## Technical Parameters Deep Dive

### Burst and Settling Logic

The `burst_seconds` parameter controls the oscillation frequency of the gate. Shorter bursts (e.g., 4s) reduce the maximum wait time for any single vehicle but increase the "startup lost time" as flow switches directions. The `settling_delay` is designed to mitigate the "rush" behavior seen immediately after a long barrier closure, where drivers often encroach on the wrong side of the road.

### Discipline Bonus

The `discipline_bonus` [src/quarryflow/domain_types.py47](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L47-L47) is a heuristic used by the simulator to adjust driver aggression. When a structured policy (like `alternating`) is active, the simulator applies this bonus to reduce the probability of `wrong_side_queue_share` and `disorder_index`.

### Priority and Imbalance

The `priority_side` and `priority_window` are used to address `pressure_imbalance`.

Parameter| Implementation Detail  
---|---  
`priority_window`| The duration for which `simulator.time_since_open` allows only `priority_side` to have a green light.  
`pressure_imbalance`| Calculated in `CrossingStateSnapshot` as the normalized difference between left and right queue lengths.  
  

**Sources:**

  * [src/quarryflow/domain_types.py:105-130](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L105-L130) (Snapshot fields)
  * [src/quarryflow/policy.py:63-98](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L63-L98) (`_priority_adjustment` logic)
  * [src/quarryflow/config.py:122-159](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/config.py#L122-L159) (Action parameter values)
