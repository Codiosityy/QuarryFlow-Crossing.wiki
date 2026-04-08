# Data Generation: Counterfactual Rows

Loading...


# Data Generation: Counterfactual Rows

Relevant source files

  * (scripts/generate_training_data.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/generate_training_data.py)
  * (src/quarryflow/evaluation.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py)
  * (src/quarryflow/simulator.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py)



The data generation pipeline is responsible for creating the training datasets used to fit the surrogate models and train the contextual bandit controllers. Unlike standard simulation logs, this process generates **counterfactual rows** : for a single state of the world, the system evaluates what the outcome _would have been_ under every possible policy action.

## Overview and Purpose

The primary goal of the data generation stage is to map a `CrossingStateSnapshot` [src/quarryflow/domain_types.py:165-191](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L165-L191) and a specific `PolicyAction` [src/quarryflow/domain_types.py:141-147](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L141-L147) to a `HorizonOutcome` [src/quarryflow/domain_types.py:151-162](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L151-L162) This allows the machine learning models to learn the causal relationship between control decisions and traffic metrics like throughput, occupancy risk, and fairness.

### Key Components

  * **`collect_counterfactual_rows`** : The core logic that orchestrates simulation stepping and look-ahead rollouts.
  * **`generate_training_data.py`** : A CLI utility to batch process multiple scenarios and seeds into a unified CSV.
  * **`evaluate_horizon`** : A simulator method that clones the current state to project future outcomes without affecting the main timeline.



Sources: [src/quarryflow/evaluation.py:30-55](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L30-L55) [scripts/generate_training_data.py:15-31](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/generate_training_data.py#L15-L31) [src/quarryflow/simulator.py:102-159](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L102-L159)

* * *

## The Collection Process

The collection logic operates by running a "base" simulation and periodically pausing to perform "what-if" projections.

### Simulation Stepping and Sampling

The simulator is driven by a `FixedActionPolicy("alternating_4s")` [src/quarryflow/evaluation.py38](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L38-L38) to ensure a variety of queue states are encountered. Data is sampled at specific temporal marks after the barrier opens (5s, 15s, and 30s) [src/quarryflow/evaluation.py34](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L34-L34) This ensures the training data captures the "initial burst," "settled flow," and "clearing tail" phases of a crossing event.

### Look-ahead Rollouts

For every sample mark, the system iterates through all available actions defined in the `ScenarioConfig` [src/quarryflow/evaluation.py48](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L48-L48) For each action:

  1. A **State Vector** is built using `StateVectorBuilder.build` [src/quarryflow/evaluation.py49](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L49-L49)
  2. The simulator is **cloned** using `self.clone()` (a deep copy) [src/quarryflow/simulator.py103](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L103-L103)
  3. The clone is advanced for a `prediction_horizon` (typically 60-120s) using the candidate action [src/quarryflow/simulator.py:119-120](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L119-L120)
  4. The resulting `HorizonOutcome` is recorded [src/quarryflow/evaluation.py54](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L54-L54)



### Data Flow: Natural Language to Code Entities

The following diagram illustrates how abstract simulation concepts map to specific code implementations during the counterfactual generation process.

**Counterfactual Data Flow Map**

```mermaid
graph TD
    subgraph "Simulation Environment"
 
       A["Traffic Scenario"] --> B["RailwayCrossingSimulator"]
B --> C["CrossingStateSnapshot"]
end

    subgraph "Counterfactual Logic (evaluation.py)"
        D["collect_counterfactual_rows"] -- "orchestrates" --> B
        D -- "samples at marks" --> C
    end

    subgraph "Look-ahead Projection (simulator.py)"
        E["evaluate_horizon"] -- "clones" --> B
        E -- "applies" --> F["FixedActionPolicy"]
F -- "yields" --> G["HorizonOutcome"]
end

    subgraph "Feature Engineering (hybrid.py)"
        H["StateVectorBuilder"] -- "transforms" --> C
        H -- "encodes" --> I["Feature Row (dict)"]
end

    I &
 G --> J["training_data.csv"]
```



Sources: [src/quarryflow/evaluation.py:30-55](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L30-L55) [src/quarryflow/simulator.py:102-159](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L102-L159) [src/quarryflow/hybrid.py22](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L22-L22)

* * *

## CLI Usage: generate_training_data.py

The `generate_training_data.py` script [scripts/generate_training_data.py:1-35](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/generate_training_data.py#L1-L35) provides the entry point for creating datasets.

### Command Line Arguments

Flag| Type| Default| Description  
---|---|---|---  
`--out`| string| `artifacts/data/training_data.csv`| Path to save the resulting CSV.  
`--seeds`| int list| `[7, 11, 13, 17]`| Random seeds to ensure stochastic variety.  
`--scenarios`| string list| `["light", "peak", "chaotic"]`| Scenario presets to run.  
  
### Execution Logic

The script iterates through the product of scenarios and seeds, calling `collect_counterfactual_rows` for each pair [scripts/generate_training_data.py:23-25](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/generate_training_data.py#L23-L25) It then aggregates the resulting list of dictionaries into a single `pandas.DataFrame` and flattens it to a CSV [scripts/generate_training_data.py:27-30](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/generate_training_data.py#L27-L30)

Sources: [scripts/generate_training_data.py:16-31](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/generate_training_data.py#L16-L31)

* * *

## Data Schema: training_data.csv

The resulting CSV contains a mixture of state features, the action taken, and the resulting metrics.

### Feature Columns

These are generated by `StateVectorBuilder` and describe the state at the moment of decision:

  * **Contextual** : `time_of_day`, `barrier_duration`, `is_peak_hour`.
  * **Queue State** : `left_queue_count`, `right_queue_count`, `left_congestion_meter`, `right_congestion_meter`.
  * **Behavioral** : `disorder_index`, `occupancy_risk`, `wrong_side_share`.
  * **Action** : `action_name` (the categorical variable being evaluated).



### Target Columns (HorizonOutcome)

These represent the "ground truth" labels that the surrogate model attempts to predict:

Column| Description  
---|---  
`throughput`| Vehicles cleared per hour during the horizon.  
`average_waiting_time`| Proxy for delay based on queue integral.  
`max_congestion_length`| Maximum queue length reached in meters.  
`occupancy_risk_horizon`| Peak risk of vehicles trapped in the box.  
`fairness_gap_horizon`| Disparity between left and right clearance counts.  
  
**Code Entity Association: Data Schema**


Sources: [src/quarryflow/domain_types.py:151-162](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L151-L162) [src/quarryflow/model.py:9-16](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L9-L16) [src/quarryflow/hybrid.py:22-45](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L22-L45)

* * *

## Implementation Details

### Snapshot Capture Timing

To avoid redundant data, `collect_counterfactual_rows` uses a `captured_marks` set [src/quarryflow/evaluation.py35](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L35-L35) It tracks a `capture_key` consisting of the simulation 2-minute window and the sample index [src/quarryflow/evaluation.py44](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L44-L44) This ensures that even if the simulation steps are small, only one set of counterfactuals is recorded per sampling mark.

### Horizon Evaluation Logic

The `evaluate_horizon` method [src/quarryflow/simulator.py:102-159](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L102-L159) is a critical "pure" function of the simulator. It:

  1. Records initial counts (cleared vehicles, fuel used) [src/quarryflow/simulator.py:108-117](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L108-L117)
  2. Runs a tight loop using `clone.step(policy)` [src/quarryflow/simulator.py120](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L120-L120)
  3. Calculates the `queue_integral` to provide a continuous proxy for waiting time [src/quarryflow/simulator.py:122-125](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L122-L125)
  4. Returns a `HorizonOutcome` object containing normalized deltas [src/quarryflow/simulator.py:149-159](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L149-L159)



Sources: [src/quarryflow/evaluation.py:43-47](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L43-L47) [src/quarryflow/simulator.py:102-159](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L102-L159)
