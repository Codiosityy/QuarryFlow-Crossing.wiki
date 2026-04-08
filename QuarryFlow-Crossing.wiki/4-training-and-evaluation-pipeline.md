# Training and Evaluation Pipeline

Loading...


# Training and Evaluation Pipeline

Relevant source files

  * (scripts/evaluate_hybrid_controller.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/evaluate_hybrid_controller.py)
  * (scripts/generate_training_data.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/generate_training_data.py)
  * (scripts/train_hybrid_controller.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py)
  * (scripts/train_surrogate.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_surrogate.py)
  * (src/quarryflow/evaluation.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py)



The **Training and Evaluation Pipeline** is the end-to-end workflow responsible for generating synthetic traffic data, fitting surrogate models to predict traffic outcomes, and optimizing a contextual bandit to select the best control actions. This pipeline ensures that the `HybridAdaptivePolicy` is grounded in physical simulation data while remaining adaptable to novel traffic patterns.

### Pipeline Overview

The pipeline follows a sequential dependency:

  1. **Data Generation** : Running simulations with a fixed baseline to collect state-action-outcome pairs.
  2. **Surrogate Fitting** : Training an ensemble of regressors to map snapshots to predicted metrics (e.g., waiting time, risk).
  3. **Curriculum Bandit Training** : Optimizing the `LinUCBResidual` model through a multi-stage curriculum of increasing scenario difficulty.
  4. **Holdout Evaluation** : Benchmarking the resulting controller against baselines using unseen seeds and scenarios.



### High-Level Workflow Diagram

This diagram maps the logical flow of the pipeline to the primary scripts and data artifacts in the codebase.

**System Workflow and Code Entity Map**

```mermaid
graph TD
    subgraph "Data Generation Phase"
        A["generate_training_data.py"] -- "calls" --> B["collect_counterfactual_rows()"]
B -- "uses" --> C["RailwayCrossingSimulator"]
B -- "outputs" --> D["training_data.csv"]
end

    subgraph "Model Training Phase"
 
       D --> E["train_surrogate.py"]
E -- "fits" --> F["SurrogateModel"]
F -- "saves" --> G["surrogate_ensemble.pkl"]
G --> H["train_hybrid_controller.py"]
H -- "calls" --> I["train_bandit()"]
I -- "updates" --> J["LinUCBResidual"]
J -- "saves" --> K["hybrid_controller.json"]
end

    subgraph "Evaluation Phase"
 
       K --> L["evaluate_hybrid_controller.py"]
L -- "runs" --> M["evaluate_policy_suite()"]
M -- "compares" --> N["FreeFlow vs Hybrid"]
N -- "reports" --> O["validation_episode_rows.csv"]
end
```



**Sources:** [scripts/generate_training_data.py:15-31](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/generate_training_data.py#L15-L31) [scripts/train_surrogate.py:15-28](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_surrogate.py#L15-L28) [scripts/train_hybrid_controller.py:77-144](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L77-L144) [scripts/evaluate_hybrid_controller.py:18-56](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/evaluate_hybrid_controller.py#L18-L56)

* * *

### 5.1 Data Generation: Counterfactual Rows

The foundation of the ML pipeline is the collection of counterfactual outcomes. Instead of just recording what happened, the system uses `evaluate_horizon` to simulate "what would have happened" for every possible `PolicyAction` at specific sampling marks.

  * **Mechanism** : The `collect_counterfactual_rows` function steps a simulator using a `FixedActionPolicy`. At intervals (5s, 15s, 30s after barrier opening), it snapshots the state and performs parallel rollouts for all available actions.
  * **CLI** : `generate_training_data.py` allows configuring `--seeds` and `--scenarios` to build a diverse dataset.
  * **Output** : A CSV where each row contains the `CrossingStateSnapshot` features, the action name, and the resulting `HorizonOutcome` (e.g., `waiting_time_delta`).



For details, see [Data Generation: Counterfactual Rows](section-4/4-1-data-generation-counterfactual-rows.md).

**Sources:** [src/quarryflow/evaluation.py:30-55](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L30-L55) [scripts/generate_training_data.py:16-20](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/generate_training_data.py#L16-L20)

* * *

### 5.2 Surrogate and Bandit Training

The training process involves two distinct learning tasks: supervised learning for the surrogate and reinforcement learning (via contextual bandits) for the policy.

  * **Surrogate Training** : `train_surrogate.py` fits a `SurrogateModel` to the generated CSV. In the full pipeline, `train_hybrid_controller.py` creates a `BootstrapSurrogateEnsemble` to provide both predictions and uncertainty estimates.
  * **Bandit Curriculum** : `train_bandit` uses `CURRICULUM_STAGES` to move from `light` to `chaotic` and `stress` scenarios. This ensures the `LinUCBResidual` bandit learns basic flow before attempting to optimize complex clearance in aggressive scenarios.
  * **The Hybrid Gate** : Before saving, the script runs a `hybrid_gate` check. This validates that the new controller actually outperforms the `FreeFlow` baseline on peak/chaotic scenarios.



For details, see (Surrogate Training: train_surrogate.py and train_hybrid_controller.py)(section-4/4-2-surrogate-training-train_surrogatepy-and-train_hybrid_controllerpy.md).

**Sources:** [scripts/train_hybrid_controller.py:77-144](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L77-L144) [src/quarryflow/evaluation.py:19-27](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L19-L27) [scripts/train_hybrid_controller.py:165-195](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L165-L195)

* * *

### 5.3 Evaluation and Benchmarking

The final stage of the pipeline assesses the performance of the trained artifacts on data the models never saw during training.

  * **Seed Separation** : The pipeline strictly enforces seed separation: `TRAIN_SEEDS`, `VALIDATION_SEEDS`, and `HOLDOUT_SEEDS` are defined globally to prevent data leakage.
  * **Policy Suite** : `evaluate_policy_suite` runs a head-to-head comparison between `FreeFlowPolicy`, `StaticAlternatingPolicy`, `AdaptivePolicy` (Surrogate only), and `HybridAdaptivePolicy` (Surrogate + Bandit).
  * **Metrics** : Evaluation focuses on the `episode_reward`, which is an aggregate of throughput, waiting time, and safety risks (occupancy/wrong-side queuing).



For details, see [Evaluation and Benchmarking Scripts](section-4/4-3-evaluation-and-benchmarking-scripts.md).

**Sources:** [src/quarryflow/evaluation.py:15-17](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L15-L17) [scripts/evaluate_hybrid_controller.py:26-46](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/evaluate_hybrid_controller.py#L26-L46) [src/quarryflow/evaluation.py:67-77](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L67-L77)

* * *

### Data Flow and Code Entity Association

The following diagram bridges the "Natural Language" pipeline stages with the specific "Code Entities" that handle the data transformations.

**Data Transformation Logic**

```mermaid
graph LR
    subgraph "Feature Engineering"
        SN["CrossingStateSnapshot"] -- "StateVectorBuilder.build()" --> FV["Feature Vector"]
end

    subgraph "Prediction & Action"
        FV -- "BootstrapSurrogateEnsemble" --> SP["Surrogate Predictions"]
FV -- "LinUCBResidual" --> EB["Exploration Bonus"]
SP & EB -- "HybridAdaptivePolicy" --> PA["PolicyAction"]
end

    subgraph "Feedback Loop"
        PA -- "RailwayCrossingSimulator.step()" --> NM["EpisodeMetrics"]
NM -- "aggregate_episode_reward()" --> R["Reward Signal"]
R -- "bandit.update()" --> LinUCB["LinUCB Weights"]
end
```



**Sources:** [src/quarryflow/evaluation.py:49-54](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L49-L54) [src/quarryflow/evaluation.py:67-77](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L67-L77) [src/quarryflow/hybrid.py:8-12](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L8-L12)
