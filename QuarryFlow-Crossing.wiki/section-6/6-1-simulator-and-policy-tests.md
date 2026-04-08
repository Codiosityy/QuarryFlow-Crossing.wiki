# Simulator and Policy Tests

Loading...


# Simulator and Policy Tests

Relevant source files

  * (tests/test_policy.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_policy.py)
  * (tests/test_simulator.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_simulator.py)



This section details the automated test suite for the `quarryflow` engine, focusing on the verification of microsimulation mechanics and control policy decision logic. The tests are implemented using the `unittest` framework and ensure that scenario configurations, vehicle dynamics, and heuristic decisions align with expected traffic engineering outcomes.

## Simulator Verification (`test_simulator.py`)

The simulator tests validate the physical and behavioral consistency of the `RailwayCrossingSimulator`. These tests ensure that different scenarios (e.g., "light" vs "chaotic") produce statistically distinct traffic patterns and that the simulation lifecycle (spawning, movement, and clearing) functions correctly.

### Core Validation Logic

The tests leverage `run_episode` and `run_for` to execute simulation runs and inspect the resulting `EpisodeMetrics` and `CrossingStateSnapshot` objects.

Test Case| Objective| Key Assertions  
---|---|---  
`test_peak_scenario_spawns_and_clears_vehicles`| Verify basic vehicle lifecycle.| `vehicles_spawned > 0`, `vehicles_cleared > 0`  
`test_chaotic_has_more_congestion_than_light`| Validate scenario intensity ordering.| `chaotic.max_congestion_length > light.max_congestion_length`  
`test_adaptive_outperforms_free_on_peak`| Baseline comparison of control policies.| `adaptive.avg_waiting_time < free.avg_waiting_time`  
`test_snapshot_exposes_behavioral_features`| Ensure complex metrics are calculated.| `wrong_side_queue_share`, `closure_frustration_index` >= 0  
`test_chaotic_generates_more_wrong_side_pressure`| Validate environmental/behavioral impact.| `chaotic.total_idling_fuel_liters > light.total_idling_fuel_liters`  
  
### Simulation Test Flow

The following diagram illustrates the data flow from scenario configuration to metric validation within the test suite.

**Simulator Test Data Flow**

```mermaid
graph TD
    subgraph "Setup Phase"
 
       A["build_scenario()"] --> B["ScenarioConfig"]
B --> C["RailwayCrossingSimulator"]
end

    subgraph "Execution Phase"
 
       C --> D["run_episode(Policy)"]
D --> E["SimulationResult"]
end

    subgraph "Validation Phase"
 
       E --> F["EpisodeMetrics"]
F --> G{"Assert Greater/Less"}
H["simulator.build_snapshot()"] --> I["CrossingStateSnapshot"]
I --> J{"Assert Behavioral Features"}
end
```



Sources: [tests/test_simulator.py:16-65](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_simulator.py#L16-L65) [src/quarryflow/simulator.py:1-12](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L1-L12)

## Policy Decision Testing (`test_policy.py`)

Policy tests focus on the decision-making logic of the `AdaptivePolicy` without requiring a full heavy-weight simulation. This is achieved through the use of a `FakeSimulator` which provides deterministic state snapshots.

### The FakeSimulator Pattern

To test the `AdaptivePolicy.decide()` method, the test suite implements a `FakeSimulator` [tests/test_policy.py:15-46](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_policy.py#L15-L46) This class mimics the interface of the real `RailwayCrossingSimulator` by providing a `build_snapshot()` method that returns a pre-configured `CrossingStateSnapshot`.

Key attributes injected into the `FakeSimulator` for testing:

  * **Queue Imbalance** : `queue_counts` set to 8 (Left) vs 22 (Right) [tests/test_policy.py27](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_policy.py#L27-L27)
  * **Pressure Imbalance** : Set to -0.45 to simulate heavy right-side demand [tests/test_policy.py40](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_policy.py#L40-L40)
  * **Environmental Factors** : Includes `disorder_index`, `bike_infiltration`, and `wrong_side_queue_share` to simulate a complex "chaotic" state [tests/test_policy.py:29-31](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_policy.py#L29-L31)



### Heuristic Priority Selection

The primary test case `test_adaptive_prefers_priority_for_heavy_right_queue` [tests/test_policy.py:50-52](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_policy.py#L50-L52) validates that the `AdaptivePolicy` correctly identifies a queue bottleneck. When the right-side queue is significantly larger than the left, the policy must return a `PolicyAction` with the name `"priority_right"`.

**Policy Decision Test Structure**

```mermaid
graph LR
    subgraph "Test Components"
        PS["PolicyTests"]
AP["AdaptivePolicy"]
FS["FakeSimulator"]
end

    subgraph "Domain Entities"
        CSS["CrossingStateSnapshot"]
PA["PolicyAction"]
end

    PS -- "instantiates" --> AP
    PS -- "instantiates" --> FS
    FS -- "returns mock" --> CSS
    AP -- "calls decide(FS)" --> CSS
    CSS -- "triggers heuristic" --> PA
    PA -- "assert name == 'priority_right'" --> PS
```



Sources: [tests/test_policy.py:15-52](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_policy.py#L15-L52) [src/quarryflow/policy.py10](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L10-L10)

## Infrastructure and Execution

All test files utilize a common `sys.path` injection pattern to ensure the `src` directory is discoverable regardless of the execution context [tests/test_simulator.py:7-8](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_simulator.py#L7-L8)

### Running the Tests

Tests can be executed via the standard Python unittest runner:


### Summary of Test Coverage

Feature| File| Verification Method  
---|---|---  
**Vehicle Spawning**| `test_simulator.py`| Count `vehicles_spawned` in "peak" scenario.  
**Congestion Scaling**| `test_simulator.py`| Compare `max_congestion_length` across scenarios.  
**Policy Efficiency**| `test_simulator.py`| Compare `average_waiting_time` between `FreeFlow` and `Adaptive`.  
**State Extraction**| `test_simulator.py`| Validate `CrossingStateSnapshot` fields after `run_for()`.  
**Heuristic Logic**| `test_policy.py`| Check `AdaptivePolicy` action selection against `FakeSimulator` state.  
  
Sources: [tests/test_simulator.py:1-70](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_simulator.py#L1-L70) [tests/test_policy.py:1-56](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_policy.py#L1-L56)
