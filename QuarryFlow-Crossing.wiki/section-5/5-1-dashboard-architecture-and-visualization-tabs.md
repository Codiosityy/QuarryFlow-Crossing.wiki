# Dashboard Architecture and Visualization Tabs

Loading...


# Dashboard Architecture and Visualization Tabs

Relevant source files

  * (app/streamlit_app.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py)
  * (src/quarryflow/dashboard_data.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py)



The QuarryFlow Crossing dashboard is a **Streamlit-based interactive application** designed to visualize the impact of different control policies on railway crossing congestion. It serves as the primary interface for orchestrating simulations, evaluating ML-based surrogate models, and inspecting the decision-making logic of the `HybridAdaptivePolicy`.

### Application Orchestration and State Management

The dashboard uses a centralized orchestration pattern where the UI interacts with the simulation engine through `src/quarryflow/dashboard_data.py`.

#### Scenario Selection and Execution

When a user selects a scenario and seed in the sidebar, the application calls `load_run` [app/streamlit_app.py:150-182](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L150-L182) which triggers `run_policy_suite` [src/quarryflow/dashboard_data.py:16-60](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py#L16-L60) This function initializes the following policy set for comparison:

  1. **Free Flow** : The baseline release strategy.
  2. **Static Alternating** : A fixed-timer directional release.
  3. **Legacy Adaptive** : A model-based policy using a single `SurrogateModel`.
  4. **Hybrid Adaptive** : The full ensemble-based policy with `LinUCBResidual` exploration and a safety shield [src/quarryflow/dashboard_data.py:49-54](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py#L49-L54)



#### Session State Caching

To ensure responsiveness, simulation results are stored in `st.session_state` [app/streamlit_app.py:162-168](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L162-L168) This prevents re-running expensive simulations (especially those involving rollouts) when the user switches between visualization tabs.

**Data Flow: From Sidebar to Visualization**

```mermaid
graph TD
    subgraph "Sidebar (Input)"
 
       A["Scenario Select"] --> D["load_run()"]
B["Seed Select"] --> D
 
       C["Model Paths"] --> D
    end

    subgraph "Orchestration (dashboard_data.py)"
 
       D --> E["run_policy_suite()"]
E --> F["build_scenario()"]
E --> G["RailwayCrossingSimulator.run_episode()"]
G --> H["SimulationResult"]
end

    subgraph "State & UI (streamlit_app.py)"
 
       H --> I["st.session_state['quarryflow_results']"]
I --> J["Tab: Judge Snapshot"]
I --> K["Tab: Crossing Replay"]
I --> L["Tab: Decision Rationale"]
end
```



Sources: [app/streamlit_app.py:150-182](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L150-L182) [src/quarryflow/dashboard_data.py:16-60](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py#L16-L60)

* * *

### Visualization Tabs

The dashboard is organized into five specialized tabs, each targeting a different level of technical abstraction.

#### 1\. Judge Snapshot

This tab provides a high-level executive summary of policy performance. It uses `judge_summary` [src/quarryflow/dashboard_data.py:131-132](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py#L131-L132) and `metric_card` [app/streamlit_app.py:57-65](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L57-L65) to display:

  * **Throughput Gains** : Percentage improvement in vehicle clearance.
  * **Wait Time Reduction** : Delta in average delay compared to Free Flow.
  * **Disorder Index** : A metric representing the "chaos" or lack of lane discipline in the crossing.



#### 2\. Crossing Replay

The Replay tab provides a 2D spatial visualization of the simulation.

  * **Function** : `build_snapshot_figure` [app/streamlit_app.py:104-147](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L104-L147) transforms vehicle progress and lateral offsets into Cartesian coordinates.
  * **Coordinate Mapping** : Vehicles on the "left" side move along the positive X-axis, while "right" side vehicles move along the negative X-axis [app/streamlit_app.py:110-121](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L110-L121)
  * **Visual Cues** : 
    * `add_closure_bands` [app/streamlit_app.py:79-88](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L79-L88): Renders red vertical rectangles representing periods when the railway barrier is closed.
    * **Crossing Box** : A yellow highlighted region `[-half_box, half_box]` indicating the conflict zone [app/streamlit_app.py142](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L142-L142)



#### 3\. Decision Rationale

This tab exposes the internal logic of the `HybridAdaptivePolicy`. It visualizes the `DecisionTrace` data using `decision_trace_frame` [src/quarryflow/dashboard_data.py:111-128](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py#L111-L128)

  * **Scoring Components** : Users can see the breakdown of the final score: `base_utility` (from the Surrogate Ensemble) + `linucb_bonus` (exploration) - `uncertainty_penalty`.
  * **Veto Tracking** : If an action was discarded by the Safety Shield, the `veto_reason` is displayed (e.g., "Occupancy Risk" or "Fairness Gap") [src/quarryflow/dashboard_data.py125](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py#L125-L125)



#### 4\. Curriculum Validation

Used for ML engineers to verify that the `HybridAdaptivePolicy` has been trained on a sufficient variety of scenarios. It displays metadata from the `controller_path` [app/streamlit_app.py:177-181](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L177-L181) including the training seeds and scenario distributions.

#### 5\. Technical Depth

Displays raw dataframes and system logs.

  * `vehicle_frame`: Per-vehicle telemetry at a specific timestep [src/quarryflow/dashboard_data.py:83-88](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py#L83-L88)
  * `action_summary_frame`: Frequency distribution of policy actions (e.g., how often "Priority Left" was chosen over "Alternating") [src/quarryflow/dashboard_data.py:95-108](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py#L95-L108)



* * *

### UI Styling and Color Language

The dashboard utilizes a custom CSS layer (`app/style.css`) to maintain a "Cyber-Industrial" aesthetic that differentiates between safe and hazardous states.

Element| Color Logic| Implementation  
---|---|---  
**Barrier Closed**| `rgba(255, 106, 106, 0.12)` (Soft Red)| `add_closure_bands` [app/streamlit_app.py84](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L84-L84)  
**Conflict Zone**| `rgba(255, 191, 77, 0.12)` (Amber)| `build_snapshot_figure` [app/streamlit_app.py142](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L142-L142)  
**Flow/Lanes**| `rgba(85, 240, 166, 0.05)` (Emerald)| `build_snapshot_figure` [app/streamlit_app.py140](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L140-L140)  
**Grid Lines**| `rgba(85, 240, 166, 0.12)`| `style_figure` [app/streamlit_app.py:99-100](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L99-L100)  
  
**UI Component Architecture**


Sources: [app/streamlit_app.py:38-101](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L38-L101) [src/quarryflow/dashboard_data.py:16-128](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py#L16-L128)

### Key Implementation Details

  * **`style_figure(fig)`** : Standardizes the appearance of all Plotly charts, setting transparent backgrounds and consistent font colors (`#dbf8ea`) to match the CSS theme [app/streamlit_app.py:91-101](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L91-L101)
  * **`action_summary_frame(result)`** : Aggregates categorical action data into a distribution (share percentage), allowing developers to see if a policy is "stuck" on a specific action [src/quarryflow/dashboard_data.py:95-108](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py#L95-L108)
  * **`metric_card` and `judge_card`**: Pure HTML/CSS components injected via `st.markdown` to provide a custom UI look that standard Streamlit `st.metric` components cannot achieve [app/streamlit_app.py:57-76](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L57-L76)



Sources: [app/streamlit_app.py:38-147](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py#L38-L147) [src/quarryflow/dashboard_data.py:1-133](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/dashboard_data.py#L1-L133)
