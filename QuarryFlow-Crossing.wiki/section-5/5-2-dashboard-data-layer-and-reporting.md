# Dashboard Data Layer and Reporting

Loading...


# Dashboard Data Layer and Reporting

Relevant source files

  * (scripts/build_judge_packet.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/build_judge_packet.py)
  * (scripts/generate_pitch_report.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/generate_pitch_report.py)
  * (src/quarryflow/dashboard_data.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py)
  * (src/quarryflow/reporting.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/reporting.py)



The Dashboard Data Layer and Reporting subsystem serves as the bridge between the core simulation engine and the user-facing presentation layers (both the Streamlit UI and static Markdown reports). It is responsible for orchestrating multi-policy simulations, transforming raw `SimulationResult` objects into analysis-ready DataFrames, and generating structured narrative reports for evaluation.

## Dashboard Data Orchestration

The `dashboard_data.py` module provides the primary interface for the Streamlit app to execute simulations and process results. It abstracts the complexity of loading models and configuring policies.

### Policy Suite Execution

The central function `run_policy_suite` [src/quarryflow/dashboard_data.py:16-60](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py#L16-L60) automates the comparison of different control strategies under identical scenario conditions. It performs the following steps:

  1. **Scenario Initialization** : Builds a `ScenarioConfig` using `build_scenario` based on the provided `scenario_name` and `seed` [src/quarryflow/dashboard_data.py25](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py#L25-L25)
  2. **Model Loading** : Attempts to load surrogate models (single or ensemble) and hybrid controller configurations from disk [src/quarryflow/dashboard_data.py:27-42](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py#L27-L42)
  3. **Policy instantiation** : Constructs a dictionary of policies, including `FreeFlowPolicy`, `StaticAlternatingPolicy`, `AdaptivePolicy`, and (if assets are available) `HybridAdaptivePolicy` [src/quarryflow/dashboard_data.py:44-54](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py#L44-L54)
  4. **Simulation Loop** : Executes `simulator.run_episode` for each policy using a fresh `RailwayCrossingSimulator` instance to ensure identical starting conditions [src/quarryflow/dashboard_data.py:57-59](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py#L57-L59)



### Data Transformation Functions

To support the various tabs in the dashboard, `dashboard_data.py` provides specialized functions to convert simulation artifacts into `pandas.DataFrame` objects:

Function| Input| Output Description  
---|---|---  
`comparison_frame`| `results` dict| High-level metrics (throughput, delay) across all policies [src/quarryflow/dashboard_data.py:63-64](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py#L63-L64)  
`improvement_frame`| `results` dict| Percentage improvements of policies relative to NODE["Free Flow (src/quarryflow/dashboard_data.py:67-76)"](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py#L67-L76)  
`history_frame`| `SimulationResult`| Time-series of state variables (disorder, occupancy, etc.) [src/quarryflow/dashboard_data.py:79-80](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py#L79-L80)  
`vehicle_frame`| `SimulationResult`, `time`| Snapshot of all vehicle positions/types at a specific timestep [src/quarryflow/dashboard_data.py:83-88](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py#L83-L88)  
`action_summary_frame`| `SimulationResult`| Aggregated counts and percentages of release actions taken [src/quarryflow/dashboard_data.py:95-108](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py#L95-L108)  
`decision_trace_frame`| `SimulationResult`| Detailed logs of the `HybridAdaptivePolicy` decision logic, including UCB scores and vetoes [src/quarryflow/dashboard_data.py:111-128](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py#L111-L128)  
  
**Sources:** [src/quarryflow/dashboard_data.py:1-132](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py#L1-L132)

## Reporting and Narrative Generation

The `reporting.py` module handles the logic for summarizing simulation outcomes into human-readable formats. It focuses on identifying the "best" policy and articulating the technical impact of the adaptive controllers.

### Result Summarization

The `summarize_results` function [src/quarryflow/reporting.py:45-106](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/reporting.py#L45-L106) calculates the primary "impact headline" for the dashboard. It compares the `Hybrid Adaptive` (or `Legacy Adaptive`) performance against the `Free Flow` baseline to determine gains in delay reduction, throughput, and congestion management [src/quarryflow/reporting.py:78-80](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/reporting.py#L78-L80)

### Markdown Document Builders

The system supports generating three types of reports:

  1. **Pitch Brief** : A high-level summary intended for stakeholders, focusing on the "One-Line Story" and scenario context [src/quarryflow/reporting.py:141-176](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/reporting.py#L141-L176)
  2. **Judge Packet** : A technical deep-dive that includes learning curves, holdout evaluation summaries, and simulation tables [src/quarryflow/reporting.py:179-205](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/reporting.py#L179-L205)
  3. **Assumptions Document** : A static reference of the physical and behavioral assumptions modeled in the simulation [src/quarryflow/reporting.py:109-138](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/reporting.py#L109-L138)



**Sources:** [src/quarryflow/reporting.py:1-211](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/reporting.py#L1-L211)

## Automated Reporting Scripts

Two CLI scripts allow for generating reports outside of the Streamlit environment:

  * **`generate_pitch_report.py`** : Executes a policy suite for a specific scenario and writes a `_pitch_brief.md` to the `artifacts/reports/` directory [scripts/generate_pitch_report.py:15-66](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/generate_pitch_report.py#L15-L66)
  * **`build_judge_packet.py`** : A more comprehensive script that pulls in `learning_curve.csv` and `holdout_summary.csv` from `artifacts/eval/` to produce a full technical evaluation [scripts/build_judge_packet.py:20-52](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/build_judge_packet.py#L20-L52)



**Sources:** [scripts/generate_pitch_report.py:1-71](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/generate_pitch_report.py#L1-L71) [scripts/build_judge_packet.py:1-57](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/build_judge_packet.py#L1-L57)

## Data Flow: From Simulation to Report

The following diagram illustrates how raw simulation data is processed into structured reports.

### Narrative and Data Synthesis
NODE["The reporting layer transforms numeric EpisodeMetrics into comparative DataFrames and eventually into Markdown narratives."]
**Sources:** [src/quarryflow/dashboard_data.py:16-128](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py#L16-L128) [src/quarryflow/reporting.py:45-205](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/reporting.py#L45-L205)

```mermaid
graph TD
    subgraph "Code Entity Space"
 
       A["run_policy_suite()"] --> B["SimulationResult"]
B --> C["summarize_results()"]
C --> D["build_pitch_markdown()"]
C --> E["build_judge_packet_markdown()"]
F["comparison_frame()"]
G["improvement_frame()"]
H["decision_trace_frame()"]
end

    subgraph "Natural Language Space"
 
       D --> I["'Impact Headline'"]
E --> J["'Technical Notes'"]
I --> K["Pitch Brief (.md)"]
J --> L["Judge Packet (.md)"]
end

 
   B -.-> F
 
   B -.-> G
 
   B -.-> H
```


## System Integration Diagram

This diagram maps the CLI scripts to the underlying data processing functions.

```mermaid
graph LR
    subgraph "CLI Scripts"
        PITCH["generate_pitch_report.py"]
JUDGE["build_judge_packet.py"]
end

    subgraph "Data Layer (dashboard_data.py)"
        RPS["run_policy_suite()"]
IF["improvement_frame()"]
DTF["decision_trace_frame()"]
end

    subgraph "Reporting Layer (reporting.py)"
        SR["summarize_results()"]
BPM["build_pitch_markdown()"]
BJM["build_judge_packet_markdown()"]
end

 
   PITCH --> RPS
 
   JUDGE --> RPS
 
   RPS --> SR
 
   SR --> BPM
 
   SR --> BJM
```


### CLI to Dashboard Data Mapping
NODE["User commands in the terminal trigger the dashboard data layer to orchestrate simulation and reporting."]
**Sources:** [scripts/generate_pitch_report.py:41-65](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/generate_pitch_report.py#L41-L65) [scripts/build_judge_packet.py:32-51](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/scripts/build_judge_packet.py#L32-L51) [src/quarryflow/dashboard_data.py:16-60](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py#L16-L60)

## Summary of Key Data Entities

Entity| Source File| Description  
---|---|---  
`SimulationResult`| `simulator.py`| Raw output of a single simulation run.  
`comparison_frame`| `dashboard_data.py`| DataFrame comparing metrics across policies.  
`DecisionTrace`| `hybrid.py`| Record of scores, UCB bonuses, and vetoes for a specific decision.  
`summarize_results`| `reporting.py`| Dictionary containing gains, headlines, and scenario context.  
  
**Sources:** [src/quarryflow/dashboard_data.py:63-132](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py#L63-L132) [src/quarryflow/reporting.py:45-106](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/reporting.py#L45-L106)
