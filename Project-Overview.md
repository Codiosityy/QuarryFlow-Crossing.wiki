Relevant source files

  * [Planning/plan.md](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/Planning/plan.md?plain=1)
  * [README.md](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/README.md?plain=1)
  * [requirements.txt](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/requirements.txt)
  * (src/quarryflow/__init__.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/__init__.py)



QuarryFlow Crossing is a microsimulation framework designed to model and optimize vehicle traffic at railway level crossings [Planning/plan.md:1-6](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/Planning/plan.md?plain=1#L1-L6) The project focuses on the "discharge phase"—the critical window after a railway barrier reopens—where chaotic, multi-modal traffic (cars, bikes, and auto-rickshaws) must clear the crossing safely and efficiently [Planning/plan.md:21-24](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/Planning/plan.md?plain=1#L21-L24)

The system provides a complete pipeline from raw simulation and data generation to training machine learning surrogate models and deploying adaptive control policies through a Streamlit-based dashboard [README.md:7-13](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/README.md?plain=1#L7-L13)

## Core Simulation Concept

The simulation models a two-sided railway crossing where vehicles accumulate while a barrier is closed [Planning/plan.md:10-12](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/Planning/plan.md?plain=1#L10-L12) Unlike standard highway simulations, QuarryFlow accounts for the high-disorder environments typical of emerging markets, incorporating mixed vehicle types and varying driver aggressiveness [README.md:8-10](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/README.md?plain=1#L8-L10)

### High-Level System Architecture

The following diagram illustrates how the core Python package `quarryflow` interacts with external scripts and the dashboard.

**System Context Diagram**

```mermaid
graph TD
    subgraph AppLayer["Application Layer"]
        streamlit_app["streamlit_app.py"]
        compare_policies["compare_policies.py"]
    end
    subgraph ControlLayer["Control Layer (src/quarryflow/)"]
        RailwayCrossingSimulator
        HybridAdaptivePolicy
        BootstrapSurrogateEnsemble
        LinUCBResidual
    end
    subgraph DataLayer["Data & Training (scripts/)"]
        generate_training_data["generate_training_data.py"]
        train_hybrid_controller["train_hybrid_controller.py"]
        artifacts_data["artifacts/data/"]
        artifacts_models["artifacts/models/"]
    end
    streamlit_app -- "Visualizes" --> RailwayCrossingSimulator
    compare_policies -- "Benchmarks" --> RailwayCrossingSimulator
    RailwayCrossingSimulator -- "Requests Action" --> HybridAdaptivePolicy
    HybridAdaptivePolicy -- "Uses" --> BootstrapSurrogateEnsemble
    HybridAdaptivePolicy -- "Uses" --> LinUCBResidual
    generate_training_data -- "Produces CSV" --> artifacts_data
    train_hybrid_controller -- "Trains" --> BootstrapSurrogateEnsemble
    train_hybrid_controller -- "Saves" --> artifacts_models
    artifacts_models -- "Loads" --> HybridAdaptivePolicy
```



**Sources:** [src/quarryflow/__init__.py:3-30](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/__init__.py#L3-L30) [README.md:15-23](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/README.md?plain=1#L15-L23) [Planning/plan.md:42-52](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/Planning/plan.md?plain=1#L42-L52)

## Major Subsystems

### 1\. Microsimulation Engine

The `RailwayCrossingSimulator` manages the physics and state of the crossing [src/quarryflow/simulator.py:9](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L9-L9) It tracks vehicle positions, speeds, and "disorder" metrics (e.g., lateral offsets and pressure imbalances) [Planning/plan.md:30-34](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/Planning/plan.md?plain=1#L30-L34) The simulation is discrete-time, allowing policies to intervene at specific intervals after the barrier opens.

  * For details, see [Core Simulation Engine](1-core-simulation-engine.md).



### 2\. Control Policies

The project implements a hierarchy of controllers to manage the discharge of queued vehicles:

  * **Baselines:** `FreeFlowPolicy` (all go) and `StaticAlternatingPolicy` (timed phases) [src/quarryflow/policy.py:7](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L7-L7)
  * **Adaptive:** `HybridAdaptivePolicy` which uses a machine learning surrogate to predict outcomes and a contextual bandit (`LinUCBResidual`) to explore optimal release strategies [src/quarryflow/hybrid.py:5](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L5-L5)
  * For details, see [Control Policies](2-control-policies.md).



### 3\. Machine Learning Pipeline

To enable intelligent decision-making, the project uses a "Surrogate Model" approach. Instead of expensive real-time optimization, a `BootstrapSurrogateEnsemble` predicts the likely metrics (throughput, waiting time, risk) of a given action [src/quarryflow/model.py:6-7](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L6-L7) These models are trained using counterfactual data generated by the simulator [README.md:32-35](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/README.md?plain=1#L32-L35)

  * For details, see [Machine Learning: Surrogate Models and Bandit Controller](3-machine-learning-surrogate-models-and-bandit-controller.md) and [Training and Evaluation Pipeline](4-training-and-evaluation-pipeline.md).



### 4\. Interactive Dashboard

The Streamlit dashboard (`app/streamlit_app.py`) provides a visual interface to run scenarios, compare policy performance, and inspect the "Decision Rationale" of the ML controllers [README.md:37-39](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/README.md?plain=1#L37-L39)

  * For details, see [Streamlit Dashboard](5-streamlit-dashboard.md).



## Code-to-Entity Mapping

This diagram maps the conceptual simulation components to their specific implementation classes and files.

**Class and Module Map**

```mermaid
classDiagram
    class RailwayCrossingSimulator {
        +step()
        +reset()
        +get_state_snapshot()
    }
    class HybridAdaptivePolicy {
        +decide(state)
        +surrogate: BootstrapSurrogateEnsemble
        +bandit: LinUCBResidual
    }
    class ScenarioConfig {
        +flow_rate
        +vehicle_mix
        +barrier_duration
    }
    
    RailwayCrossingSimulator ..> ScenarioConfig : initialized by
    HybridAdaptivePolicy ..> RailwayCrossingSimulator : controls
    RailwayCrossingSimulator -- "src/quarryflow/simulator.py"
    HybridAdaptivePolicy -- "src/quarryflow/policy.py"
    ScenarioConfig -- "src/quarryflow/scenarios.py"
```



**Sources:** [src/quarryflow/__init__.py:3-30](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/__init__.py#L3-L30) [Planning/plan.md:44-48](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/Planning/plan.md?plain=1#L44-L48)

## Getting Started

To begin working with the project, you must install the dependencies and prepare the environment.

  1. **Installation:** Install the required packages via pip: `pip install -r requirements.txt` [README.md:26](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/README.md?plain=1#L26-L26)
  2. **Running a Simulation:** Use the CLI to compare basic policies: `python scripts/compare_policies.py --scenario peak --seed 11` [README.md:30](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/README.md?plain=1#L30-L30)
  3. **Launching the UI:** Start the dashboard to see the simulation in action: `streamlit run app/streamlit_app.py` [README.md:39](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/README.md?plain=1#L39-L39)



For a detailed step-by-step setup, see [Getting Started: Installation and Running the App](section-1/1-1-getting-started-installation-and-running-the-app.md). For an overview of where files are located, see [Repository Layout and Module Map](section-1/1-2-repository-layout-and-module-map.md).

**Sources:** [README.md:24-40](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/README.md?plain=1#L24-L40) [requirements.txt:1-6](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/requirements.txt#L1-L6)


