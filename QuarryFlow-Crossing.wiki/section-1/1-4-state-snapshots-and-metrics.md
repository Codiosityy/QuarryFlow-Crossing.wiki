# State Snapshots and Metrics

Loading...


# State Snapshots and Metrics

Relevant source files

  * (src/quarryflow/domain_types.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py)
  * (src/quarryflow/metrics.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/metrics.py)
  * (src/quarryflow/simulator.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py)



This page documents the data structures and logic used to quantify the state of the railway crossing and evaluate the performance of different control policies. The system uses a high-dimensional state representation to capture complex traffic behaviors like bike infiltration and "wrong-side" queuing.

## CrossingStateSnapshot

The `CrossingStateSnapshot` dataclass is the primary mechanism for capturing the instantaneous state of the simulation. It is produced by the `RailwayCrossingSimulator.build_snapshot()` method [src/quarryflow/simulator.py:167-171](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L167-L171) and serves as the input for policy decisions and surrogate model feature vectors.

### Computed Fields and Behavioral Metrics

The snapshot includes several advanced metrics calculated through helper functions in `behaviors.py`:

Field| Description| Source  
---|---|---  
`disorder_index`| Quantifies lateral dispersion and non-lane-based behavior.| [src/quarryflow/domain_types.py114](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L114-L114)  
`bike_infiltration`| Score representing how smaller vehicles filter to the front of the queue.| [src/quarryflow/domain_types.py115](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L115-L115)  
`wrong_side_queue_share`| Ratio of vehicles queued in the opposing traffic lane.| [src/quarryflow/domain_types.py116](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L116-L116)  
`dilemma_zone_pressure`| Measurement of aggressive approach behavior near the gate.| [src/quarryflow/domain_types.py117](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L117-L117)  
`occupancy_risk`| Probability-based metric of vehicle density within the crossing box.| [src/quarryflow/domain_types.py124](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L124-L124)  
`pressure_imbalance`| Normalized difference between LEFT and RIGHT queue lengths.| [src/quarryflow/domain_types.py125](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L125-L125)  
  
### Feature Engineering

The `to_feature_row` method [src/quarryflow/domain_types.py:132-160](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L132-L160) flattens the snapshot into a dictionary format suitable for machine learning models. It maps boolean states like `barrier_closed` to integers and expands dictionary-based queue counts into individual keys (`queue_left`, `queue_right`).

## Performance Evaluation Structures

The simulation tracks performance at two levels: short-term rollouts (`HorizonOutcome`) and full episode results (`SimulationResult`).

### HorizonOutcome

Used during policy rollouts (specifically in `AdaptivePolicy` and `HybridAdaptivePolicy`), this class captures the predicted result of an action over a `prediction_horizon` [src/quarryflow/domain_types.py60](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L60-L60)

  * **Fairness Gap** : Calculated as the absolute difference in cleared vehicles between sides, normalized by total throughput [src/quarryflow/simulator.py:138-141](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L138-L141)
  * **Clearance Time** : Tracks how long it takes to exhaust the initial queue after a barrier opens [src/quarryflow/simulator.py:142-148](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L142-L148)



### EpisodeMetrics and SimulationResult

At the end of an episode, `_build_result()` [src/quarryflow/simulator.py:220-252](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L220-L252) aggregates all historical snapshots and vehicle data into a `SimulationResult`.

  * **EpisodeMetrics** : Contains final tallies for fuel consumption (`total_idling_fuel_liters`), safety (`conflict_count`), and efficiency (`average_waiting_time`) [src/quarryflow/domain_types.py:226-240](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L226-L240)
  * **SimulationResult** : Wraps the metrics with the full `history` (for replay), `snapshots` (for analysis), and `decision_traces` (for ML debugging) [src/quarryflow/domain_types.py:243-251](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L243-L251)



## Metrics Processing Logic

The `metrics.py` module provides utilities for comparing different simulation runs.

### Result Comparison

The `compare_results` function [src/quarryflow/metrics.py:6-26](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/metrics.py#L6-L26) takes a dictionary of `SimulationResult` objects and produces a tabular list of metrics. This is primarily used by the Streamlit dashboard to generate the "Policy Comparison" table.

### Improvement Summary

The `improvement_summary` function [src/quarryflow/metrics.py:29-64](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/metrics.py#L29-L64) calculates the percentage change between a baseline (usually `FreeFlowPolicy`) and a candidate policy.


[src/quarryflow/metrics.py:33-36](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/metrics.py#L33-L36)

## Data Flow Diagrams

### State Capture and Transformation

This diagram shows how raw simulator variables are transformed into snapshots and then into features for ML models.


**Sources:** [src/quarryflow/simulator.py:167-171](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L167-L171) [src/quarryflow/behaviors.py:6-14](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/behaviors.py#L6-L14) [src/quarryflow/domain_types.py:105-160](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L105-L160)

```mermaid
graph TD
    subgraph "Simulator State"
 
       A["RailwayCrossingSimulator"] -->|vehicles dict| B["build_snapshot()"]
A -->|barrier_closed| B
 
       A -->|time| B
    end

    subgraph "Snapshot Logic (behaviors.py)"
 
       B --> C["wrong_side_queue_share()"]
B --> D["bike_infiltration_score()"]
B --> E["dilemma_zone_pressure()"]
end

    subgraph "Data Entities (domain_types.py)"
        C & D &
 E --> F["CrossingStateSnapshot"]
F --> G["to_feature_row()"]
end

 
   G --> H["SurrogateModel Input"]
```


### Metric Aggregation Lifecycle

This diagram illustrates how metrics flow from individual steps to final comparison reports.


**Sources:** [src/quarryflow/simulator.py:84-92](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L84-L92) [src/quarryflow/simulator.py:220-252](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L220-L252) [src/quarryflow/metrics.py:6-64](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/metrics.py#L6-L64)

```mermaid
graph LR
    subgraph "Step Execution"
 
       S["step()"] -->|Update| V["VehicleAgent.waiting_time"]
S -->|Record| IDL["total_idling_fuel_liters"]
end

    subgraph "Episode Completion"
        V &
 IDL --> BR["_build_result()"]
BR --> EM["EpisodeMetrics"]
BR --> SR["SimulationResult"]
end

    subgraph "Reporting (metrics.py)"
 
       SR --> CR["compare_results()"]
EM --> IS["improvement_summary()"]
end

 
   CR --> OUT["Dashboard Table"]
IS --> SUM["Improvement %"]
```


## Summary of Key Classes

Class| Role| Location  
---|---|---  
`CrossingStateSnapshot`| Instantaneous vector of 20+ traffic features.| [src/quarryflow/domain_types.py105](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L105-L105)  
`HorizonOutcome`| Outcome of a `evaluate_horizon` rollout.| [src/quarryflow/domain_types.py164](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L164-L164)  
`EpisodeMetrics`| Final statistical summary of a simulation run.| [src/quarryflow/domain_types.py226](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L226-L226)  
`SimulationResult`| Container for metrics, history, and decision traces.| [src/quarryflow/domain_types.py243](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L243-L243)  
  
**Sources:** [src/quarryflow/domain_types.py:1-251](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L1-L251) [src/quarryflow/metrics.py:1-65](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/metrics.py#L1-L65) [src/quarryflow/simulator.py:1-252](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L1-L252)
