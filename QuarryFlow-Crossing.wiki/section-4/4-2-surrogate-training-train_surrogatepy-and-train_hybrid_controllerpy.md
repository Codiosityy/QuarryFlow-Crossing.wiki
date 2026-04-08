# Surrogate Training: train_surrogate.py and train_hybrid_controller.py

Loading...


# Surrogate Training: train_surrogate.py and train_hybrid_controller.py

Relevant source files

  * (scripts/train_hybrid_controller.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py)
  * (scripts/train_surrogate.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_surrogate.py)
  * (src/quarryflow/evaluation.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py)
  * (src/quarryflow/model.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py)



This page documents the training pipeline for the QuarryFlow Crossing machine learning components. The pipeline consists of two primary scripts: `train_surrogate.py`, which performs a simple single-model fit from static CSV data, and `train_hybrid_controller.py`, which orchestrates a comprehensive workflow including ensemble fitting, curriculum-based bandit training, and quality-gate validation.

## Training Pipeline Overview

The training process transitions from raw simulation data to a functional `HybridAdaptivePolicy`. It involves fitting a `BootstrapSurrogateEnsemble` to predict traffic outcomes and training a `LinUCBResidual` bandit to learn optimal action selection across diverse scenarios.

### Data Flow and Code Entity Map

The following diagram illustrates how the training scripts interact with core classes and filesystem artifacts.

**Training System Architecture**

```mermaid
graph TD
    subgraph "Data Sources"
        CSV["training_data.csv"]
SIM["RailwayCrossingSimulator"]
end

    subgraph "Training Scripts"
        TS["train_surrogate.py"]
THC["train_hybrid_controller.py"]
end

    subgraph "Core ML Entities"
        SM["SurrogateModel"]
BSE["BootstrapSurrogateEnsemble"]
LUCB["LinUCBResidual"]
HAP["HybridAdaptivePolicy"]
end

 
   CSV --> TS
    TS -- "fits" --> SM
    SM -- "saves to" --> PKL["surrogate.pkl"]
CSV --> THC
    THC -- "fits ensemble" --> BSE
    BSE -- "predicts for" --> LUCB
    SIM -- "provides rewards to" --> LUCB
    LUCB -- "updates" --> HAP
    
    THC -- "saves" --> EPKL["surrogate_ensemble.pkl"]
THC -- "saves" --> HJSON["hybrid_controller.json"]
```



**Sources:** [scripts/train_surrogate.py:15-28](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_surrogate.py#L15-L28) [scripts/train_hybrid_controller.py:77-144](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L77-L144) [src/quarryflow/model.py:155-180](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L155-L180)

* * *

## 1\. Simple Surrogate Training: train_surrogate.py

`train_surrogate.py` is a utility script designed for rapid fitting of a single `SurrogateModel` from a pre-generated CSV file [scripts/train_surrogate.py:1-12](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_surrogate.py#L1-L12)

### Implementation Details

  * **Data Loading:** It reads the CSV specified by `--data`, separating features from the `TARGET_COLUMNS` [scripts/train_surrogate.py:21-23](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_surrogate.py#L21-L23)
  * **Model Fitting:** It initializes a `SurrogateModel` and calls `.fit(rows, targets)` [scripts/train_surrogate.py25](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_surrogate.py#L25-L25)
  * **Backend Selection:** If `scikit-learn` is available, it uses `GradientBoostingRegressor`; otherwise, it falls back to a `numpy-ridge` implementation [src/quarryflow/model.py:47-59](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L47-L59)
  * **Persistence:** The resulting model is serialized to a `.pkl` file [scripts/train_surrogate.py27](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_surrogate.py#L27-L27)



**Sources:** [scripts/train_surrogate.py:15-32](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_surrogate.py#L15-L32) [src/quarryflow/model.py:33-62](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L33-L62)

* * *

## 2\. Comprehensive Hybrid Training: train_hybrid_controller.py

`train_hybrid_controller.py` is the primary entry point for building the full production-ready control suite. It handles ensemble training, bandit curriculum learning, and rigorous validation [scripts/train_hybrid_controller.py:1-29](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L1-L29)

### Execution Profiles

The script supports two main execution modes via the `--profile` flag:

  * **`fast`** : Uses a reduced set of seeds (`[7, 11, 13]`) and limited scenarios to quickly verify the pipeline [scripts/train_hybrid_controller.py:30-32](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L30-L32)
  * **`full`** : Uses the standard `TRAIN_SEEDS`, `VALIDATION_SEEDS`, and `HOLDOUT_SEEDS` defined in `evaluation.py` for maximum performance [src/quarryflow/evaluation.py:15-17](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L15-L17)



### Stage 1: Ensemble Fitting

The script first loads data and fits a `BootstrapSurrogateEnsemble`.

  * **Ensemble Logic:** It creates `n` (default 3) models, each trained on a bootstrap sample of the training data [src/quarryflow/model.py:170-175](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L170-L175)
  * **Uncertainty Estimation:** This ensemble allows the `HybridAdaptivePolicy` to calculate prediction variance (uncertainty) during inference [src/quarryflow/model.py:189-205](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L189-L205)



### Stage 2: Curriculum Bandit Training (`train_bandit`)

The `LinUCBResidual` bandit is trained using a curriculum approach to ensure stable convergence across increasing traffic complexity [scripts/train_hybrid_controller.py:77-144](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L77-L144)

**Curriculum Stages** [src/quarryflow/evaluation.py:19-27](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L19-L27):

  1. **`stage_1_light`** : Basic scenarios with low vehicle volume.
  2. **`stage_2_peak`** : Standard high-volume scenarios.
  3. **`stage_3_chaotic`** : High volume with high driver aggression/disorder.
  4. **`stage_4_stress`** : Skewed arrivals and extreme gate closure durations.



**Training Loop Logic:**

  * For each stage and each pass (`--stage-passes`), the script runs full episodes in the simulator [scripts/train_hybrid_controller.py:93-116](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L93-L116)
  * The `HybridAdaptivePolicy` is set to `training_mode=True`, allowing the bandit to update its `theta` parameters based on observed rewards [scripts/train_hybrid_controller.py:110-116](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L110-L116)
  * After each pass, the script evaluates the model on `VALIDATION_SEEDS` and tracks the `best_bandit_payload` [scripts/train_hybrid_controller.py:118-132](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L118-L132)



### Stage 3: The Hybrid Gate (Quality Check)

Before saving, the script executes `hybrid_gate()`, a hard validation check [scripts/train_hybrid_controller.py:165-200](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L165-L200)

  * **Criteria:** The "Hybrid Adaptive" policy must achieve an `episode_reward` higher than a threshold (0.0) and outperform the "Legacy Adaptive" policy [scripts/train_hybrid_controller.py:184-192](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L184-L192)
  * **Performance Grains:** It specifically checks waiting time improvements in `peak` and `chaotic` scenarios against the `Free Flow` baseline [scripts/train_hybrid_controller.py:172-182](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L172-L182)



**Sources:** [scripts/train_hybrid_controller.py:77-200](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L77-L200) [src/quarryflow/evaluation.py:19-27](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L19-L27) [src/quarryflow/model.py:155-180](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L155-L180)

* * *

```mermaid
graph LR
    subgraph "src/quarryflow/evaluation.py"
        CCF["collect_counterfactual_rows"]
SFT["split_feature_targets"]
EPS["evaluate_policy_suite"]
end

    subgraph "src/quarryflow/hybrid.py"
        SVB["StateVectorBuilder.build"]
end

    subgraph "src/quarryflow/simulator.py"
        SIM["RailwayCrossingSimulator"]
EH["evaluate_horizon"]
end

    SIM -- "snapshot" --> SVB
    SVB -- "features" --> CCF
    EH -- "HorizonOutcome" --> CCF
    CCF -- "dict" --> SFT
```


## 3\. Training Logic and Evaluation Flow

The training scripts rely on `evaluation.py` to bridge the gap between simulation and feature vectors.

**Feature Construction and Outcome Evaluation**


**Sources:** [src/quarryflow/evaluation.py:30-55](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L30-L55) [src/quarryflow/hybrid.py:8-9](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L8-L9) [src/quarryflow/simulator.py:106-116](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L106-L116)

### Key Functions

Function| File| Description  
---|---|---  
`collect_counterfactual_rows`| `evaluation.py`| Runs a simulator and captures state-action-outcome pairs for training [src/quarryflow/evaluation.py:30-55](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L30-L55)  
`evaluate_policy_suite`| `evaluation.py`| Benchmarks multiple policies across scenarios and seeds, returning a DataFrame [src/quarryflow/evaluation.py:98-121](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L98-L121)  
`build_policy_bundle`| `train_hybrid_controller.py`| Instantiates FreeFlow, Static, Adaptive, and Hybrid policies for comparison [scripts/train_hybrid_controller.py:55-74](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L55-L74)  
`aggregate_episode_reward`| `evaluation.py`| Computes a single scalar reward from `EpisodeMetrics` using weights from `AdaptivePolicyConfig` [src/quarryflow/evaluation.py:67-77](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L67-L77)  
  
**Sources:** [src/quarryflow/evaluation.py:30-121](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L30-L121) [scripts/train_hybrid_controller.py:55-74](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L55-L74)

* * *

## 4\. Artifact Generation and Flags

### CLI Arguments

  * `--profile`: `fast` or `full` (sets seeds and scenarios) [scripts/train_hybrid_controller.py215](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L215-L215)
  * `--stage-passes`: Number of times to iterate through each curriculum stage [scripts/train_hybrid_controller.py217](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L217-L217)
  * `--n-models`: Number of models in the bootstrap ensemble [scripts/train_hybrid_controller.py219](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L219-L219)
  * `--force-surrogate`: Re-runs surrogate training even if a `.csv` exists [scripts/train_hybrid_controller.py223](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L223-L223)



### Saved Artifacts

  1. **`surrogate_ensemble.pkl`** : The serialized `BootstrapSurrogateEnsemble` [scripts/train_hybrid_controller.py265](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L265-L265)
  2. **`hybrid_controller.json`** : The trained `LinUCBResidual` weights and `AdaptivePolicyConfig` [scripts/train_hybrid_controller.py270](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L270-L270)
  3. **`learning_curve.csv`** : A log of validation rewards across curriculum iterations [scripts/train_hybrid_controller.py275](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L275-L275)
  4. **`surrogate_eval.json`** : Mean Absolute Error (MAE) metrics for the surrogate model [scripts/train_hybrid_controller.py279](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L279-L279)



**Sources:** [scripts/train_hybrid_controller.py:210-285](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L210-L285) [src/quarryflow/hybrid.py24](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L24-L24)
