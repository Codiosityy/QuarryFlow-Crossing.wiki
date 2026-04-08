# Metrics Tests and Test Patterns

Loading...


# Metrics Tests and Test Patterns

Relevant source files

  * (src/quarryflow/metrics.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/metrics.py)
  * (tests/test_metrics.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_metrics.py)



This page details the testing infrastructure for evaluating simulation outcomes, specifically focusing on `test_metrics.py`. It explains the standard architectural patterns used to validate policy performance improvements and the technical setup required for test execution within the `QuarryFlow-Crossing` repository.

## Metrics Validation: test_metrics.py

The primary goal of metrics testing is to ensure that the analytical functions in `src/quarryflow/metrics.py` correctly quantify the differences between control policies. The core test case, `test_improvement_summary_marks_chaotic_adaptive_gain`, serves as an integration test that spans the simulator, policy logic, and metrics calculation [tests/test_metrics.py:17-25](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_metrics.py#L17-L25)

### Chaotic Scenario Improvement Test

The test validates that the `AdaptivePolicy` outperforms the `FreeFlowPolicy` in a "chaotic" scenario—a high-entropy environment where unmanaged flow typically leads to significant congestion and safety risks.

  1. **Scenario Initialization** : A "chaotic" scenario is generated using `build_scenario` with a fixed seed to ensure determinism [tests/test_metrics.py18](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_metrics.py#L18-L18)
  2. **Execution** : Two separate episodes are run using the same `ScenarioConfig`. One episode uses `FreeFlowPolicy` (the baseline), and the other uses `AdaptivePolicy` (the candidate) [tests/test_metrics.py:19-20](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_metrics.py#L19-L20)
  3. **Comparison** : The `improvement_summary` function is called to calculate percentage deltas between the two `EpisodeMetrics` objects [tests/test_metrics.py21](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_metrics.py#L21-L21)
  4. **Assertions** : The test asserts that the adaptive policy provides a positive improvement (greater than 0.0%) in three key areas: waiting time, throughput, and congestion length [tests/test_metrics.py:22-24](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_metrics.py#L22-L24)



**Improvement Summary Data Flow**

```mermaid
graph TD
    subgraph "Simulation Space"
        S1["RailwayCrossingSimulator (FreeFlow)"]
S2["RailwayCrossingSimulator (Adaptive)"]
end

    subgraph "Data Entity Space"
        M1["EpisodeMetrics (Baseline)"]
M2["EpisodeMetrics (Candidate)"]
RES["improvement_summary()
Result Dict"]
end

    S1 -- "run_episode()" --> M1
    S2 -- "run_episode()" --> M2

    M1 -- "baseline arg" --> FUNC["metrics.py: improvement_summary"]
M2 -- "candidate arg" --> FUNC

    FUNC -- "returns" --> RES

    RES -- "assert > 0" --> TEST["test_metrics.py: MetricTests"]
```


The following diagram illustrates how raw simulation data is transformed into the improvement metrics validated by the tests.
NODE["Metrics Calculation Data Flow"]
Sources: [src/quarryflow/metrics.py:29-64](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/metrics.py#L29-L64) [tests/test_metrics.py:17-25](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_metrics.py#L17-L25)

## Common Test Patterns

Across the `tests/` directory, a consistent pattern is used to verify system behavior. This ensures that tests are reproducible and easy to debug.

### 1\. The Build-Run-Assert Pattern

Most tests follow a three-step execution flow:

  * **Build** : Use `build_scenario(label, seed)` from `src/quarryflow/scenarios.py` to create a controlled environment [tests/test_metrics.py18](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_metrics.py#L18-L18)
  * **Run** : Initialize `RailwayCrossingSimulator` with the config and call `run_episode(policy)` to generate a `SimulationResult` [tests/test_metrics.py:19-20](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_metrics.py#L19-L20)
  * **Assert** : Perform assertions on fields within the `EpisodeMetrics` object (e.g., `average_waiting_time`, `throughput`, `max_congestion_length`) [tests/test_metrics.py:22-24](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_metrics.py#L22-L24)



### 2\. Sys.Path Injection Pattern

Because the tests reside in a top-level `tests/` directory while the source code is in `src/quarryflow/`, every test file implements a manual `sys.path` injection. This allows the test runner to locate the `quarryflow` package without requiring a complex `PYTHONPATH` configuration or an editable install.


Sources: [tests/test_metrics.py:7-8](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/tests/test_metrics.py#L7-L8)

### 3\. Safe Improvement Calculation

The `improvement_summary` function uses a `safe_improvement` helper to prevent `ZeroDivisionError` when a baseline metric (like `total_idling_fuel_liters`) is zero. This is critical for robustness in edge-case scenarios where no vehicles might spawn or move [src/quarryflow/metrics.py:33-36](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/metrics.py#L33-L36)

## Metrics Comparison Implementation

The `metrics.py` module provides two primary functions for post-simulation analysis:

Function| Input| Output| Purpose  
---|---|---|---  
`compare_results`| `dict[str, SimulationResult]`| `list[dict]`| Flattens multiple results into a list of dictionaries suitable for tabular display (e.g., in a DataFrame) [src/quarryflow/metrics.py:6-26](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/metrics.py#L6-L26)  
`improvement_summary`| `(baseline, candidate)`| `dict[str, float]`| Calculates percentage improvements for waiting time, throughput, congestion, wrong-side queuing, fuel, and clearance [src/quarryflow/metrics.py:29-64](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/metrics.py#L29-L64)  
  
### Improvement Calculation Logic

The improvements are calculated such that a positive value always indicates a "better" outcome for the candidate policy (e.g., lower waiting time or higher throughput).

  * **Reduction Metrics** (Waiting time, congestion, fuel): `(old - new) / old * 100.0` [src/quarryflow/metrics.py36](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/metrics.py#L36-L36)
  * **Increase Metrics** (Throughput): `(candidate - baseline) / baseline * 100.0` [src/quarryflow/metrics.py46](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/metrics.py#L46-L46)
NODE["Metric Transformation Logic"]
Sources: [src/quarryflow/metrics.py:29-64](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/metrics.py#L29-L64)
