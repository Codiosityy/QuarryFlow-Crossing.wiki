# Artifacts Directory and Persisted Outputs

Loading...


# Artifacts Directory and Persisted Outputs

Relevant source files

  * (scripts/build_judge_packet.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/build_judge_packet.py)
  * (scripts/evaluate_hybrid_controller.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/evaluate_hybrid_controller.py)
  * (scripts/generate_pitch_report.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/generate_pitch_report.py)
  * (scripts/train_hybrid_controller.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py)



The `artifacts/` directory serves as the centralized persistence layer for the QuarryFlow Crossing system. It stores generated datasets, serialized machine learning models (surrogates and bandits), evaluation results, and human-readable reports. This directory structure ensures that the simulation, training, and reporting pipelines are decoupled and reproducible.

### Directory Structure Overview

The directory is organized into four primary subdirectories:

  * `artifacts/data/`: Raw and processed simulation data used for model training.
  * `artifacts/models/`: Serialized objects for the `SurrogateModel`, `BootstrapSurrogateEnsemble`, and `HybridAdaptivePolicy` configurations.
  * `artifacts/eval/`: CSV and JSON files capturing performance metrics across validation and holdout sets.
  * `artifacts/reports/`: Markdown files generated for stakeholders, including technical assumptions and performance summaries.



* * *

## Data Artifacts (`artifacts/data/`)

The primary artifact in this directory is `training_data.csv`. It is produced by exploring counterfactual scenarios within the simulation to create a supervised learning dataset for the surrogate models.

Artifact| Produced By| Consumed By| Description  
---|---|---|---  
`training_data.csv`| `generate_training_data.py`| `train_surrogate.py`| Contains state-action pairs mapped to `HorizonOutcome` metrics.  
  
### Data Generation Flow

The script `generate_training_data.py` utilizes `collect_counterfactual_rows` to step through episodes and record the resulting metrics for different policy actions [scripts/train_hybrid_controller.py:35-40](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L35-L40)

**Sources:** [scripts/train_hybrid_controller.py:35-40](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L35-L40) [scripts/train_surrogate.py:1-50](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_surrogate.py#L1-L50) (implied by context).

* * *

## Model Artifacts (`artifacts/models/`)

This directory contains the "brains" of the adaptive control system. The models are stored in both `.pkl` (Python pickle) and `.json` formats.

File| Class / Entity| Format| Purpose  
---|---|---|---  
`surrogate.pkl`| `SurrogateModel`| Pickle| A single GBT or Ridge regressor predicting traffic outcomes.  
`surrogate_ensemble.pkl`| `BootstrapSurrogateEnsemble`| Pickle| An ensemble of models providing mean predictions and uncertainty (std).  
`hybrid_controller.json`| `LinUCBResidual`| JSON| Contextual bandit weights and `AdaptivePolicyConfig` parameters.  
  
### Model Persistence Implementation

The `BootstrapSurrogateEnsemble` is loaded during evaluation to provide predictions for the `AdaptivePolicy` and `HybridAdaptivePolicy` [scripts/evaluate_hybrid_controller.py:19-22](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/evaluate_hybrid_controller.py#L19-L22) The hybrid controller is managed via `save_hybrid_controller` and `load_hybrid_controller`, which bundle the `LinUCBResidual` weights with the policy configuration [scripts/evaluate_hybrid_controller.py:23-24](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/evaluate_hybrid_controller.py#L23-L24)

**Sources:** [scripts/evaluate_hybrid_controller.py:19-24](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/evaluate_hybrid_controller.py#L19-L24) [scripts/train_hybrid_controller.py144](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L144-L144)

* * *

## Evaluation Artifacts (`artifacts/eval/`)

Evaluation artifacts track the progression of model training and the final performance against unseen data.

### Key Files

  * `learning_curve.csv`: Produced during the curriculum training of the bandit. It records the `validation_hybrid_reward` and `validation_legacy_reward` at each iteration [scripts/train_hybrid_controller.py:133-142](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L133-L142)
  * `validation_episode_rows.csv`: Detailed per-episode metrics for the validation seed set [scripts/evaluate_hybrid_controller.py45](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/evaluate_hybrid_controller.py#L45-L45)
  * `holdout_episode_rows.csv`: Final benchmarking results using the `HOLDOUT_SEEDS` [scripts/evaluate_hybrid_controller.py46](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/evaluate_hybrid_controller.py#L46-L46)
  * `surrogate_eval.json`: Summary of Mean Absolute Error (MAE) for the surrogate ensemble across `TARGET_COLUMNS` [scripts/train_hybrid_controller.py:43-52](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L43-L52)



### Artifact Generation Logic

The `evaluate_policy_suite` function is the primary engine for generating these artifacts, running multiple policies across a standardized set of scenarios and seeds [scripts/evaluate_hybrid_controller.py:33-44](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/evaluate_hybrid_controller.py#L33-L44)

**Sources:** [scripts/evaluate_hybrid_controller.py:33-46](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/evaluate_hybrid_controller.py#L33-L46) [scripts/train_hybrid_controller.py:43-52](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L43-L52) [scripts/train_hybrid_controller.py:133-142](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L133-L142)

* * *

## Reports Artifacts (`artifacts/reports/`)

Reports are the final output of the pipeline, designed for human review. They aggregate data from the `eval/` and `models/` directories.

### Generated Reports

  1. **Judge Packet (`judge_packet.md`)**: A comprehensive document including the `learning_curve.csv`, `holdout_summary.csv`, and a comparison of policy results for a "peak" scenario [scripts/build_judge_packet.py:43-51](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/build_judge_packet.py#L43-L51)
  2. **Pitch Brief (`<scenario>_pitch_brief.md`)**: A targeted report generated by `generate_pitch_report.py` that highlights the improvement of the Hybrid Adaptive policy over baseline [scripts/generate_pitch_report.py:55-65](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/generate_pitch_report.py#L55-L65)
  3. **Assumptions (`assumptions.md`)**: A static or semi-static document detailing the simulation parameters and constraints [scripts/build_judge_packet.py:25-26](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/build_judge_packet.py#L25-L26)



**Sources:** [scripts/build_judge_packet.py:21-52](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/build_judge_packet.py#L21-L52) [scripts/generate_pitch_report.py:55-66](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/generate_pitch_report.py#L55-L66)

* * *

```mermaid
graph TD
    subgraph "Simulation & Data Collection"
        A["RailwayCrossingSimulator"] -- "collect_counterfactual_rows" --> B["training_data.csv"]
end

    subgraph "Training Pipeline"
        B -- "fit()" --> C["surrogate_ensemble.pkl"]
C -- "train_bandit()" --> D["hybrid_controller.json"]
D -- "evaluate_policy_suite" --> E["learning_curve.csv"]
end

    subgraph "Reporting & Export"
 
       E --> F["judge_packet.md"]
C --> G["pitch_brief.md"]
D --> G
    end

    style B fill:none,stroke-dasharray: 5 5
    style C fill:none,stroke-dasharray: 5 5
    style D fill:none,stroke-dasharray: 5 5
```


## System Data Flow and Persistence

The following diagram illustrates how simulation data transitions from raw state snapshots into persisted artifacts and finally into stakeholder reports.

### Data to Artifact Transition


**Sources:** [scripts/train_hybrid_controller.py:35-144](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L35-L144) [scripts/build_judge_packet.py:28-51](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/build_judge_packet.py#L28-L51) [scripts/generate_pitch_report.py:41-65](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/generate_pitch_report.py#L41-L65)

### Code Entity to Artifact Mapping

This diagram maps specific Python classes and functions to the files they produce or consume in the `artifacts/` directory.


**Sources:** [scripts/evaluate_hybrid_controller.py:19-46](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/evaluate_hybrid_controller.py#L19-L46) [scripts/train_hybrid_controller.py144](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/train_hybrid_controller.py#L144-L144) [scripts/build_judge_packet.py:43-51](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/build_judge_packet.py#L43-L51)

```mermaid
graph LR
    subgraph "Code Entities"
        Ensemble["BootstrapSurrogateEnsemble"]
Bandit["LinUCBResidual"]
Reporter["build_judge_packet_markdown"]
Evaluator["evaluate_policy_suite"]
end

    subgraph "artifacts/"
        M1["models/surrogate_ensemble.pkl"]
M2["models/hybrid_controller.json"]
E1["eval/holdout_episode_rows.csv"]
R1["reports/judge_packet.md"]
end

    Ensemble -- "save()" --> M1
    Bandit -- "save_hybrid_controller()" --> M2
    Evaluator -- "to_csv()" --> E1
    Reporter -- "write_text_report()" --> R1

 
   M1 -.-> Ensemble
 
   M2 -.-> Bandit
 
   E1 -.-> Reporter
```

