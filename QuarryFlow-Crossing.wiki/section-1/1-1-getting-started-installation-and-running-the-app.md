# Getting Started: Installation and Running the App

Loading...


# Getting Started: Installation and Running the App

Relevant source files

  * [README.md](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/README.md?plain=1)
  * (app/streamlit_app.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py)
  * [requirements.txt](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/requirements.txt)
  * (scripts/run_baseline.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/run_baseline.py)



This guide provides a step-by-step walkthrough for setting up the **QuarryFlow Crossing** environment, installing necessary dependencies, and executing the simulation via the Streamlit dashboard or command-line interface (CLI).

## Environment Setup and Installation

QuarryFlow Crossing is built using Python and relies on standard data science libraries for simulation, machine learning, and visualization.

### 1\. Prerequisites

Ensure you have Python 3.9+ installed on your system. It is recommended to use a virtual environment to manage dependencies.

### 2\. Clone and Install

The project dependencies are managed via `requirements.txt` [requirements.txt:1-6](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/requirements.txt#L1-L6)


### 3\. Dependency Overview

The system utilizes the following core libraries:

Package| Version| Purpose  
---|---|---  
`numpy`| >=2.0| Numerical computations and vector operations.  
`pandas`| >=2.0| Data manipulation and metrics storage.  
`scikit-learn`| >=1.5| Surrogate model training (RandomForest/GradientBoosting).  
`streamlit`| >=1.44| Interactive dashboard and UI.  
`plotly`| >=6.0| Visualization of traffic flow and decision traces.  
  
**Sources:** [requirements.txt:1-6](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/requirements.txt#L1-L6) [README.md:24-26](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/README.md?plain=1#L24-L26)

* * *

## Launching the Streamlit Dashboard

The primary way to interact with the simulation is through the Streamlit web application. This interface allows users to select scenarios, adjust random seeds, and compare different release policies (Free Flow vs. Adaptive).

### Running the App

Execute the following command from the project root:


**Sources:** [README.md:37-39](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/README.md?plain=1#L37-L39) [app/streamlit_app.py:1-9](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L1-L9)

### Dashboard Data Flow

The dashboard acts as an orchestration layer, calling `run_policy_suite` to execute simulations across multiple policies and then processing the results for visualization.

**Dashboard Logic to Code Entity Mapping**

```mermaid
graph TD
    subgraph "User Interface (app/streamlit_app.py)"
        UI["Streamlit Frontend"]
SB["Sidebar (Scenario/Seed Selection)"]
end

    subgraph "Data Processing (src/quarryflow/dashboard_data.py)"
        RPS["run_policy_suite()"]
JS["judge_summary()"]
CF["comparison_frame()"]
end

    subgraph "Simulation Engine (src/quarryflow/)"
        RCS["RailwayCrossingSimulator"]
BS["build_scenario()"]
end

 
   UI --> SB
    SB -- "scenario_name, seed" --> RPS
    RPS -- "Configures" --> BS
    RPS -- "Executes" --> RCS
    RCS -- "SimulationResult" --> CF
 
   CF --> JS
    JS -- "Formatted Metrics" --> UI
```



**Sources:** [app/streamlit_app.py:150-163](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L150-L163) [app/streamlit_app.py:104-105](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L104-L105)

* * *

## Running Baseline CLI Scripts

For headless execution or quick testing, the repository provides CLI scripts to run individual simulations and output metrics in JSON format.

### Running a Single Policy

The `scripts/run_baseline.py` script allows you to test a specific policy against a scenario.


### CLI Execution Flow

The `main()` function in `run_baseline.py` handles the lifecycle of a single episode:

  1. **Scenario Construction** : Calls `build_scenario(args.scenario, seed=args.seed)` [scripts/run_baseline.py30](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/run_baseline.py#L30-L30)
  2. **Simulator Initialization** : Instantiates `RailwayCrossingSimulator` [scripts/run_baseline.py31](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/run_baseline.py#L31-L31)
  3. **Episode Execution** : Calls `simulator.run_episode()` with the selected policy [scripts/run_baseline.py32](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/run_baseline.py#L32-L32)
  4. **Metric Output** : Prints the resulting `EpisodeMetrics` as a JSON object [scripts/run_baseline.py33](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/run_baseline.py#L33-L33)



**CLI Component Mapping**


**Sources:** [scripts/run_baseline.py:16-33](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/run_baseline.py#L16-L33)

* * *

## Training the Machine Learning Models

Before the `AdaptivePolicy` can use its model-based decision path, you must generate data and train the surrogate models.

### 1\. Generate Training Data

This script runs thousands of randomized simulations to collect state-action-outcome pairs.


### 2\. Train the Surrogate

This fits a regression model (e.g., `RandomForestRegressor`) to predict traffic metrics based on the current crossing state.


**Sources:** [README.md:32-35](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/README.md?plain=1#L32-L35)

* * *

## Project Structure Overview

Directory| Description  
---|---  
`src/quarryflow/`| Core logic including `simulator.py`, `policy.py`, and `model.py`.  
`app/`| Streamlit dashboard files (`streamlit_app.py`, `style.css`).  
`scripts/`| CLI utilities for training, evaluation, and baseline runs.  
`artifacts/`| Destination for trained `.pkl` models and generated `.csv` data.  
`tests/`| Unit and integration tests for simulation logic.  
  
**Sources:** [README.md:15-22](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/README.md?plain=1#L15-L22)
