# Streamlit Dashboard

Loading...


# Streamlit Dashboard

Relevant source files

  * (app/streamlit_app.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py)
  * (app/style.css)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/style.css)



The **QuarryFlow Crossing Dashboard** is an interactive web application built with Streamlit that serves as the primary interface for visualizing simulation results, comparing control policies, and inspecting machine learning model decisions. It provides a "Judge-centric" view of traffic optimization, translating raw microsimulation data into actionable insights for stakeholders.

The application is primarily contained within `app/streamlit_app.py` [app/streamlit_app.py:1-200](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L1-L200) utilizing a custom CSS design system defined in `app/style.css` [app/style.css:1-167](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/style.css#L1-L167) to provide a high-fidelity technical aesthetic.

## System Overview

The dashboard acts as a consumer of the `quarryflow` library, orchestrating simulation runs through `run_policy_suite` and transforming the resulting data into visual components.

### Dashboard-to-Code Mapping

The following diagram illustrates how dashboard UI components map to the underlying codebase entities.

**UI to Code Entity Mapping**

```mermaid
graph TD
    subgraph "Streamlit UI (app/streamlit_app.py)"
        UI_SIDEBAR["Sidebar (Scenario/Seed Select)"]
UI_REPLAY["Crossing Replay Tab"]
UI_JUDGE["Judge Snapshot Tab"]
UI_RATIONALE["Decision Rationale Tab"]
end

    subgraph "Data & Logic (src/quarryflow/)"
        DP_SUITE["run_policy_suite()"]
DP_JUDGE["judge_summary()"]
DP_TRACE["decision_trace_frame()"]
SIM["RailwayCrossingSimulator"]
end

 
   UI_SIDEBAR -->|Triggers| DP_SUITE
 
   DP_SUITE -->|Executes| SIM
 
   UI_JUDGE -->|Displays| DP_JUDGE
 
   UI_REPLAY -->|Calls| build_snapshot_figure["build_snapshot_figure()"]
UI_RATIONALE -->|Visualizes| DP_TRACE
```



**Sources:** [app/streamlit_app.py:150-182](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L150-L182) [app/streamlit_app.py:104-147](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L104-L147)

## Dashboard Architecture and Visualization

The application uses a multi-tab layout to separate high-level summaries from deep technical diagnostics. It maintains state using `st.session_state` to cache simulation results [app/streamlit_app.py:162-168](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L162-L168) preventing redundant computations when switching between tabs.

  * **Orchestration** : The `load_run` function serves as the central data loader, initializing the simulator with specific models (Surrogate, Ensemble, or Hybrid Controller) and storing the output [app/streamlit_app.py:150-183](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L150-L183)
  * **Visual Language** : The dashboard uses Plotly for interactive charts. Functions like `style_figure` [app/streamlit_app.py:91-101](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L91-L101) and `add_closure_bands` [app/streamlit_app.py:79-88](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L79-L88) ensure a consistent visual style, marking rail closure periods in red and approach lanes in green.
  * **Crossing Replay** : A spatial scatter plot built via `build_snapshot_figure` [app/streamlit_app.py:104-147](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L104-L147) maps vehicle progress and lateral offsets to a 2D coordinate system, allowing users to scrub through the timeline of a surge event.



For details on the UI tabs and Plotly implementations, see **[Dashboard Architecture and Visualization Tabs (6.1)](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/Dashboard Architecture and Visualization Tabs \(6.1\))**.

**Sources:** [app/streamlit_app.py:79-147](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L79-L147) [app/streamlit_app.py:150-183](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L150-L183)

## Data Layer and Reporting

The dashboard relies on `src/quarryflow/dashboard_data.py` to process raw simulation metrics into pandas DataFrames suitable for UI rendering.

```mermaid
graph LR
 
   RAW["SimulationResult"] --> PROC["dashboard_data.py"]
PROC -->|Metrics| COMP["comparison_frame()"]
PROC -->|Time Series| HIST["history_frame()"]
PROC -->|Decisions| TRACE["decision_trace_frame()"]
COMP --> UI["Streamlit Dashboard"]
HIST --> UI
 
   TRACE --> UI
    
 
   UI -->|Export| REP["reporting.py"]
REP -->|Markdown| MD["Judge Packet / Pitch Brief"]
```


### Data Flow Pipeline


**Sources:** [app/streamlit_app.py:14-24](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L14-L24) [app/streamlit_app.py:27-28](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L27-L28)

Key data processing features include:

  * **Comparison Logic** : Calculating "Improvement vs Baseline" percentages for metrics like `avg_delay_seconds` and `disorder_index`.
  * **Decision Tracing** : Extracting the internal logic of the `HybridAdaptivePolicy`, including surrogate predictions and bandit exploration bonuses.
  * **Reporting** : The `reporting.py` module generates Markdown reports (e.g., `build_pitch_markdown`) that can be exported directly from the UI [app/streamlit_app.py27](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L27-L27)



For details on data frames and report generation, see **[Dashboard Data Layer and Reporting (6.2)](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/Dashboard Data Layer and Reporting \(6.2\))**.

**Sources:** [app/streamlit_app.py:14-28](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L14-L28)

## UI Styling System

The dashboard's visual identity is controlled by `app/style.css`. It overrides default Streamlit styles to create a "Dark Mode" technical interface using CSS custom properties (variables).

  * **Color Palette** : Defined in the `:root` selector, using colors like `--accent-green` (`#55f0a6`) for flow and `--accent-amber` (`#ffbf4d`) for warnings [app/style.css:1-12](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/style.css#L1-L12)
  * **Custom Components** : The dashboard uses Python helper functions like `metric_card` [app/streamlit_app.py:57-65](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L57-L65) and `judge_card` [app/streamlit_app.py:68-76](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L68-L76) to inject HTML strings styled by specific CSS classes such as `.metric-panel` [app/style.css:74-81](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/style.css#L74-L81) and `.judge-card` [app/style.css:110-116](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/style.css#L110-L116)



For details on the CSS design system and custom components, see **[UI Styling System (6.3)](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/UI Styling System \(6.3\))**.

**Sources:** [app/style.css:1-167](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/style.css#L1-L167) [app/streamlit_app.py:38-40](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L38-L40) [app/streamlit_app.py:57-76](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L57-L76)
