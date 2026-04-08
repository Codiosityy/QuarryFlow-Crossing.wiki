# Repository Layout and Module Map

Loading...


# Repository Layout and Module Map

Relevant source files

  * [Planning/plan.md](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/Planning/plan.md?plain=1)
  * [README.md](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/README.md?plain=1)
  * (src/quarryflow/__init__.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/__init__.py)



The QuarryFlow Crossing repository is organized to separate the core simulation physics from the machine learning control policies, the training infrastructure, and the visualization layer. This modular design allows contributors to modify traffic behaviors in the simulator without impacting the reinforcement learning logic, or to swap out surrogate models without changing the dashboard implementation.

## Directory Structure Overview

The project follows a standard Python package structure with specialized directories for data artifacts, execution scripts, and planning documentation.

Directory| Purpose| Key Contents  
---|---|---  
`src/quarryflow/`| **Core Package** : Contains the simulation engine, policy logic, and ML models.| `simulator.py`, `policy.py`, `hybrid.py`, `model.py`  
`app/`| **Visualization** : Streamlit-based dashboard and UI assets.| `streamlit_app.py`, `style.css`, `dashboard_data.py`  
`scripts/`| **CLI Tools** : Entry points for training, data generation, and evaluation.| `train_hybrid_controller.py`, `generate_training_data.py`  
`tests/`| **Quality Assurance** : Unit and integration tests for all modules.| `test_simulator.py`, `test_policy.py`  
`artifacts/`| **Persistence** : Storage for trained models, CSV datasets, and reports.| `models/`, `data/`, `eval/`, `reports/`  
`Planning/`| **Design** : High-level project specifications and roadmap.| `plan.md`  
  
Sources: [README.md:15-23](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/README.md?plain=1#L15-L23) [Planning/plan.md:44-52](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/Planning/plan.md?plain=1#L44-L52)

* * *

## Core Module Map (`src/quarryflow/`)

The `src/quarryflow/` directory contains the business logic of the simulation. It is structured as a cohesive package where components interact through well-defined data classes.

### Simulation and Domain Layer

  * **`simulator.py`** : Defines the `RailwayCrossingSimulator` class, which manages the lifecycle of a traffic episode, including barrier state transitions and vehicle movement [src/quarryflow/__init__.py9](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/__init__.py#L9-L9)
  * **`behaviors.py`** : Implements the physics of vehicle movement, including lateral offsets and driver-specific behaviors (e.g., aggressive overtaking or cautious braking).
  * **`scenarios.py`** : Provides the `build_scenario` factory and `list_scenarios` utility to initialize the simulator with specific traffic distributions (e.g., "peak", "chaotic") [src/quarryflow/__init__.py8](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/__init__.py#L8-L8)
  * **`config.py`** : Centralizes constants like `VEHICLE_LIBRARY` and `DRIVER_PROFILES` [src/quarryflow/__init__.py3](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/__init__.py#L3-L3)



### Control and Policy Layer

  * **`policy.py`** : Contains the base policy classes including `FreeFlowPolicy`, `StaticAlternatingPolicy`, and the model-driven `AdaptivePolicy` [src/quarryflow/__init__.py7](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/__init__.py#L7-L7)
  * **`hybrid.py`** : Implements advanced control logic, specifically the `LinUCBResidual` bandit and the `StateVectorBuilder` used to featurize the simulation state for the hybrid controller [src/quarryflow/__init__.py5](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/__init__.py#L5-L5)



### Machine Learning Layer

  * **`model.py`** : Defines the `SurrogateModel` (wrappers for regression models) and the `BootstrapSurrogateEnsemble` used for uncertainty-aware outcome prediction [src/quarryflow/__init__.py6](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/__init__.py#L6-L6)
  * **`metrics.py`** : Functions for calculating throughput, waiting times, and performance comparisons between different runs [Planning/plan.md47](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/Planning/plan.md?plain=1#L47-L47)



### Module Interaction Diagram

This diagram shows how the core classes interact to progress a simulation episode.

**Simulation Lifecycle and Data Flow**

```mermaid
graph TD
    subgraph "Simulation Core"
        S["RailwayCrossingSimulator"]
B["behaviors.py"]
SC["scenarios.py"]
end

    subgraph "Policy Engine"
        P["AdaptivePolicy / HybridAdaptivePolicy"]
H["LinUCBResidual"]
SV["StateVectorBuilder"]
end

    subgraph "ML Surrogate"
        M["BootstrapSurrogateEnsemble"]
SM["SurrogateModel"]
end

    SC -- "build_scenario()" --> S
    S -- "CrossingStateSnapshot" --> P
    P -- "build()" --> SV
    SV -- "Feature Vector" --> M
    M -- "predict_row_with_uncertainty()" --> SM
    P -- "PolicyAction" --> S
    S -- "update_lateral_offset()" --> B
```



Sources: [src/quarryflow/__init__.py:3-9](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/__init__.py#L3-L9) [Planning/plan.md:10-24](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/Planning/plan.md?plain=1#L10-L24)

* * *

## Application and Scripts Layer

The outer layers of the repository handle the interaction between the user and the core package.

### `app/` (Streamlit Dashboard)

The dashboard provides a visual interface to the simulator.

  * **`streamlit_app.py`** : The main entry point for the web UI [README.md39](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/README.md?plain=1#L39-L39)
  * **`dashboard_data.py`** : A bridge that executes simulations and formats the results (e.g., `comparison_frame`) for Streamlit components.
  * **`reporting.py`** : Generates Markdown-based reports (e.g., "Judge Packets") based on simulation outcomes.



### `scripts/` (Execution Pipeline)

These scripts are used for offline tasks and pipeline automation.

  * **`generate_training_data.py`** : Runs the simulator across thousands of seeds to collect `HorizonOutcome` data [README.md34](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/README.md?plain=1#L34-L34)
  * **`train_surrogate.py`** : Trains the `SurrogateModel` on the collected CSV data [README.md35](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/README.md?plain=1#L35-L35)
  * **`compare_policies.py`** : A CLI utility to benchmark different release strategies against a specific scenario [README.md30](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/README.md?plain=1#L30-L30)

```mermaid
graph LR
    subgraph "User Interface"
        ST["streamlit run app/streamlit_app.py"]
CP["python scripts/compare_policies.py"]
GTD["python scripts/generate_training_data.py"]
end

    subgraph "Logic Modules"
        DD["app/dashboard_data.py"]
SIM["src/quarryflow/simulator.py"]
POL["src/quarryflow/policy.py"]
EVAL["src/quarryflow/evaluation.py"]
end

 
   ST --> DD
 
   DD --> SIM
 
   CP --> EVAL
 
   EVAL --> POL
 
   GTD --> SIM
    GTD -- "Saves to" --> ART["artifacts/data/training_data.csv"]
```




### System Component Mapping

This diagram bridges the CLI/App entities to the underlying code modules.

**CLI to Module Mapping**


Sources: [README.md:30-39](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/README.md?plain=1#L30-L39) [Planning/plan.md:50-52](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/Planning/plan.md?plain=1#L50-L52)

* * *

## Artifacts and Data Persistence

The `artifacts/` directory is the standard location for all generated files. This ensures that the `src/` directory remains stateless.

  * **`artifacts/data/`** : Stores `training_data.csv`, the primary input for ML training.
  * **`artifacts/models/`** : Stores serialized Python objects (`.pkl` or `.json`), including the `surrogate_ensemble.pkl` and the `hybrid_controller.json`.
  * **`artifacts/eval/`** : Contains performance logs, learning curves, and validation metrics produced during training.
  * **`artifacts/reports/`** : Holds generated PDF/Markdown reports summarizing policy performance for non-technical stakeholders.



Sources: [README.md22](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/README.md?plain=1#L22-L22) [Planning/plan.md:42-52](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/Planning/plan.md?plain=1#L42-L52)
