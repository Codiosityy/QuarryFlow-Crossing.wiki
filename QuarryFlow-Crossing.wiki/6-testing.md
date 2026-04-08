# Testing

Loading...


# Testing

Relevant source files

  * (tests/test_metrics.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_metrics.py)
  * (tests/test_policy.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_policy.py)
  * (tests/test_simulator.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_simulator.py)



The QuarryFlow Crossing test suite is designed to ensure the reliability of the microsimulation engine, the correctness of policy decision-making, and the accuracy of the metrics reporting system. The tests are located in the `tests/` directory and utilize the standard `unittest` framework.

The suite focuses on "episode smoke tests," which validate that scenarios run to completion without errors, and "behavioral assertions," which verify that the simulator's physical and social logic (e.g., congestion, wrong-side driving) aligns with expected outcomes.

### Test Architecture Overview

The testing environment employs a common pattern for path management and execution. Each test file performs a `sys.path` injection to ensure the `quarryflow` package in `src/` is discoverable [tests/test_metrics.py:7-8](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_metrics.py#L7-L8) [tests/test_policy.py:7-8](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_policy.py#L7-L8) [tests/test_simulator.py:7-8](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_simulator.py#L7-L8)

#### Testing Workflow Diagram

The following diagram illustrates how the test suite interacts with the core engine components to validate system behavior.

```mermaid
graph TD
    subgraph "Test Suite (tests/)"
        TS["test_simulator.py"]
TP["test_policy.py"]
TM["test_metrics.py"]
end

    subgraph "Code Entity Space (src/quarryflow/)"
        RCS["RailwayCrossingSimulator"]
BS["build_scenario"]
AP["AdaptivePolicy"]
IS["improvement_summary"]
CSS["CrossingStateSnapshot"]
end

    TS -- "validates" --> RCS
    TS -- "uses" --> BS
    TP -- "mocks with FakeSimulator" --> CSS
    TP -- "evaluates" --> AP
    TM -- "integrates" --> IS
    TM -- "compares" --> RCS
```
NODE["Testing Interaction Flow"]
Sources: [tests/test_simulator.py:10-13](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_simulator.py#L10-L13) [tests/test_policy.py:10-15](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_policy.py#L10-L15) [tests/test_metrics.py:10-13](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_metrics.py#L10-L13)

* * *

### Simulator and Policy Validation

The simulator tests verify that the `RailwayCrossingSimulator` correctly handles vehicle spawning, movement, and scenario-specific physics. Key validations include checking that "peak" scenarios result in higher congestion than "light" scenarios and that the simulator accurately exposes behavioral features like `wrong_side_queue_share` and `closure_frustration_index` through its state snapshots [tests/test_simulator.py:42-50](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_simulator.py#L42-L50)

Policy testing focuses on the decision logic of the `AdaptivePolicy`. To isolate policy logic from the full simulation overhead, tests often use a `FakeSimulator` that provides a static `CrossingStateSnapshot` [tests/test_policy.py:15-19](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_policy.py#L15-L19) This allows for deterministic verification of heuristic selections, such as ensuring the policy prioritizes the right-side queue when it is significantly larger than the left [tests/test_policy.py:50-52](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_policy.py#L50-L52)

For details, see [Simulator and Policy Tests](section-6/6-1-simulator-and-policy-tests.md).

### Metrics and Integration Patterns

The metrics tests validate the analytical functions used to compare simulation runs. A primary focus is the `improvement_summary` function, which calculates percentage gains between a baseline (e.g., `FreeFlowPolicy`) and an optimized policy (e.g., `AdaptivePolicy`) [tests/test_metrics.py:17-21](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_metrics.py#L17-L21)

Tests typically follow a standardized pattern:

  1. **Setup** : Use `build_scenario` to generate a `ScenarioConfig` [tests/test_metrics.py18](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_metrics.py#L18-L18)
  2. **Execution** : Initialize a `RailwayCrossingSimulator` and call `run_episode` with a specific policy [tests/test_simulator.py18](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_simulator.py#L18-L18)
  3. **Assertion** : Compare fields within the resulting `EpisodeMetrics` or `SimulationResult` objects, such as `average_waiting_time` or `throughput` [tests/test_simulator.py:39-40](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_simulator.py#L39-L40)



For details, see [Metrics Tests and Test Patterns](section-6/6-2-metrics-tests-and-test-patterns.md).

* * *

### Test Suite Summary

Test File| Primary Component| Key Validations  
---|---|---  
`test_simulator.py`| `RailwayCrossingSimulator`| Smoke tests, scenario congestion ordering, snapshot feature integrity.  
`test_policy.py`| `AdaptivePolicy`| Heuristic priority selection, decision logic via `FakeSimulator`.  
`test_metrics.py`| `metrics.py`| `improvement_summary` accuracy, cross-policy performance gains.  
  
#### Component Association Diagram

This diagram maps the natural language testing concepts to the specific classes and functions in the codebase.

```mermaid
graph LR
    subgraph "Natural Language Space"
        ST["Smoke Testing"]
HP["Heuristic Priority"]
MA["Metrics Analysis"]
BSB["Behavioral Snapshots"]
end

    subgraph "Code Entity Space"
        ST_C["RailwayCrossingSimulator.run_episode()"]
HP_C["AdaptivePolicy.decide()"]
MA_C["improvement_summary()"]
BSB_C["CrossingStateSnapshot"]
end

 
   ST -.-> ST_C
 
   HP -.-> HP_C
 
   MA -.-> MA_C
 
   BSB -.-> BSB_C
```
NODE["Natural Language to Code Entity Mapping"]
Sources: [tests/test_simulator.py18](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_simulator.py#L18-L18) [tests/test_policy.py51](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_policy.py#L51-L51) [tests/test_metrics.py21](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_metrics.py#L21-L21) [tests/test_policy.py20](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_policy.py#L20-L20)

### Running Tests

To execute the full test suite, run the following command from the project root:


Individual test files can be run directly as scripts, as they include `unittest.main()` entry points [tests/test_simulator.py:68-69](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_simulator.py#L68-L69)

Sources: [tests/test_simulator.py:1-69](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_simulator.py#L1-L69) [tests/test_policy.py:1-56](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_policy.py#L1-L56) [tests/test_metrics.py:1-28](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_metrics.py#L1-L28)
