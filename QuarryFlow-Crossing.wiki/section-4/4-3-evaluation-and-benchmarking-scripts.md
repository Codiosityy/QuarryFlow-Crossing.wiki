# Evaluation and Benchmarking Scripts

Loading...


# Evaluation and Benchmarking Scripts

Relevant source files

  * (scripts/compare_policies.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/compare_policies.py)
  * (scripts/evaluate_hybrid_controller.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/evaluate_hybrid_controller.py)
  * (scripts/run_baseline.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/run_baseline.py)
  * (src/quarryflow/evaluation.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py)



This page documents the scripts and utilities used to validate the performance of traffic control policies. The evaluation suite ranges from quick single-policy runs to comprehensive multi-scenario benchmarking across validation and holdout seed sets. These scripts leverage the `quarryflow.evaluation` module to compute aggregate rewards and the `quarryflow.dashboard_data` module to generate comparative dataframes.

## Evaluation Infrastructure

The evaluation logic is centralized in `src/quarryflow/evaluation.py`. This module defines the standard seed sets used to ensure reproducibility across training, validation, and final holdout testing.

### Seed Definitions and Reward Calculation

The system uses fixed seed lists to prevent data leakage between the training of surrogate models/bandits and their evaluation:

  * **`TRAIN_SEEDS`** : Used during data generation and curriculum training [src/quarryflow/evaluation.py15](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L15-L15)
  * **`VALIDATION_SEEDS`** : Used for hyperparameter tuning and model selection [src/quarryflow/evaluation.py16](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L16-L16)
  * **`HOLDOUT_SEEDS`** : Reserved for final performance reporting [src/quarryflow/evaluation.py17](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L17-L17)



The primary metric for comparison is the **Episode Reward** , calculated by `aggregate_episode_reward`. This function applies weights from `AdaptivePolicyConfig` to various simulation metrics including throughput, waiting time, congestion, occupancy risk, and fairness gaps [src/quarryflow/evaluation.py:67-77](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L67-L77)

### Policy Suite Orchestration

The function `evaluate_policy_suite` serves as the core engine for benchmarking. It iterates through a provided list of scenarios and seeds, running every provided policy against each combination [src/quarryflow/evaluation.py:98-121](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L98-L121)

**Sources:**

  * [src/quarryflow/evaluation.py:15-121](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L15-L121)



* * *

## Hybrid Controller Evaluation (`evaluate_hybrid_controller.py`)

The `evaluate_hybrid_controller.py` script is the primary tool for assessing the performance of the trained `HybridAdaptivePolicy` against baselines.

### Execution Flow

  1. **Artifact Loading** : Loads the `BootstrapSurrogateEnsemble` and the `HybridAdaptivePolicy` (including its LinUCB bandit) from the `artifacts/models/` directory [scripts/evaluate_hybrid_controller.py:19-23](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/evaluate_hybrid_controller.py#L19-L23)
  2. **Policy Assembly** : Initializes a dictionary containing `FreeFlowPolicy`, `StaticAlternatingPolicy`, `AdaptivePolicy` (Legacy), and the `HybridAdaptivePolicy` [scripts/evaluate_hybrid_controller.py:26-31](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/evaluate_hybrid_controller.py#L26-L31)
  3. **Benchmarking** : Executes `evaluate_policy_suite` twice: once for `VALIDATION_SEEDS` and once for `HOLDOUT_SEEDS` across all available scenarios [scripts/evaluate_hybrid_controller.py:33-44](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/evaluate_hybrid_controller.py#L33-L44)
  4. **Reporting** : Saves raw results to CSVs in `artifacts/eval/` and prints a JSON summary containing the mean rewards for the Hybrid policy [scripts/evaluate_hybrid_controller.py:45-56](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/evaluate_hybrid_controller.py#L45-L56)



### Data Flow Diagram: Evaluation Pipeline

The following diagram illustrates how evaluation scripts bridge the gap between persisted model artifacts and performance metrics.

Entity| Code Symbol  
---|---  
**Model Ensemble**| `BootstrapSurrogateEnsemble`  
**Bandit Controller**| `LinUCBResidual`  
**Evaluation Engine**| `evaluate_policy_suite`  
**Result Storage**| `validation_episode_rows.csv`  
NODE["Evaluation Data Flow"]
**Sources:**

  * [scripts/evaluate_hybrid_controller.py:18-56](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/evaluate_hybrid_controller.py#L18-L56)
  * [src/quarryflow/evaluation.py:98-121](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L98-L121)



* * *

## Policy Comparison and Improvement (`compare_policies.py`)

The `compare_policies.py` script provides a detailed look at how different policies perform on a specific scenario/seed combination. It is often used to generate the data backing the "Judge Snapshot" and "Decision Rationale" tabs in the dashboard.

### Key Functions

  * **`run_policy_suite`** : A wrapper that executes all policies on a single scenario and returns a dictionary of `SimulationResult` objects [scripts/compare_policies.py:26-33](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/compare_policies.py#L26-L33)
  * **`comparison_frame`** : Transforms the results into a wide-format DataFrame where each row is a policy and columns are metrics [scripts/compare_policies.py37](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/compare_policies.py#L37-L37)
  * **`improvement_frame`** : Calculates the percentage improvement of the Hybrid/Adaptive policies relative to the `Free Flow` baseline [scripts/compare_policies.py38](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/compare_policies.py#L38-L38)



### Outputs

The script saves both a CSV and a JSON representation of the comparison to `artifacts/reports/`, allowing for easy integration with external reporting tools or the Streamlit dashboard [scripts/compare_policies.py:39-43](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/compare_policies.py#L39-L43)

**Sources:**

  * [scripts/compare_policies.py:13-48](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/compare_policies.py#L13-L48)
  * [src/quarryflow/dashboard_data.py:1-100](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py#L1-L100) (referenced via import)



* * *

## Baseline Quick Run (`run_baseline.py`)

For rapid debugging or single-scenario inspection, `run_baseline.py` allows running a single policy from the command line.

### Implementation Detail

The script maps string arguments (`free`, `alternating`, `adaptive`) to their respective class definitions in `quarryflow.policy` [scripts/run_baseline.py:16-20](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/run_baseline.py#L16-L20) It initializes the `RailwayCrossingSimulator` with a specific scenario and seed, executes a single episode, and prints the resulting `EpisodeMetrics` as a JSON object [scripts/run_baseline.py:30-33](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/run_baseline.py#L30-L33)

### Code Entity Association

System Concept| Code Implementation  
---|---  
**Simulator Instance**| `RailwayCrossingSimulator` (src/quarryflow/simulator.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py)  
**Policy Selection**| `POLICIES` map [scripts/run_baseline.py:16-20](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/run_baseline.py#L16-L20)  
**Scenario Factory**| `build_scenario` (src/quarryflow/scenarios.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/scenarios.py)  
**Output Metrics**| `EpisodeMetrics.to_dict()` (src/quarryflow/domain_types.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py)  
NODE["Baseline Execution Logic"]
**Sources:**

  * [scripts/run_baseline.py:1-37](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/run_baseline.py#L1-L37)
  * [src/quarryflow/simulator.py:1-50](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L1-L50) (referenced)



* * *

## Summary of CLI Arguments

Script| Key Arguments| Primary Output  
---|---|---  
`evaluate_hybrid_controller.py`| (None)| `validation_episode_rows.csv`, `holdout_episode_rows.csv`  
`compare_policies.py`| `--scenario`, `--seed`, `--outdir`| `{scenario}_comparison.csv`, `{scenario}_improvement.csv`  
`run_baseline.py`| `--scenario`, `--policy`, `--seed`| JSON Metrics to Stdout  
  
**Sources:**

  * [scripts/evaluate_hybrid_controller.py:18-25](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/evaluate_hybrid_controller.py#L18-L25)
  * [scripts/compare_policies.py:17-24](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/compare_policies.py#L17-L24)
  * [scripts/run_baseline.py:24-28](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/run_baseline.py#L24-L28)
