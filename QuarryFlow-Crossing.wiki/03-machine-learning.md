# Machine Learning: Surrogate Models and Bandit Controller

Relevant source files

  * (src/quarryflow/hybrid.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py)
  * (src/quarryflow/model.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py)



This page provides a high-level overview of the Machine Learning (ML) layer within QuarryFlow Crossing. The ML subsystem is responsible for predicting the long-term traffic consequences of immediate control actions and refining those decisions through online exploration. It bridges the gap between raw simulation snapshots and the `HybridAdaptivePolicy` by providing expected rewards and uncertainty estimates.

### Architecture Overview

The ML layer consists of two primary components that work in tandem:

  1. **Surrogate Models** : Supervised learning models trained on historical or counterfactual simulation data to predict horizon metrics (e.g., average waiting time, occupancy risk) based on the current state and a chosen action.
  2. **Contextual Bandit (LinUCB)** : A reinforcement learning component that learns a residual reward function. It accounts for the gap between surrogate predictions and actual outcomes, using Upper Confidence Bounds (UCB) to manage the exploration-exploitation trade-off.



### Component Relationship

The following diagram illustrates how the ML entities interact to transform a simulation `CrossingStateSnapshot` into a scored action.

**ML Decision Flow: Snapshot to Action Score**

```mermaid
graph TD
    subgraph "State Preparation"
 
       A["CrossingStateSnapshot"] --> B["StateVectorBuilder.build()"]
C["ScenarioConfig"] --> B
 
       D["PolicyAction"] --> B
    end

    subgraph "Prediction Layer"
        B -- "Feature Dict" --> E["BootstrapSurrogateEnsemble"]
E -- "mean + std" --> F["Surrogate Prediction"]
end

    subgraph "Exploration Layer"
        B -- "Feature Array" --> G["LinUCBResidual"]
G -- "bonus" --> H["Exploration Bonus"]
end

    subgraph "Final Scoring"
 
       F --> I["Hybrid Scoring Logic"]
H --> I
        I -- "Ranked Actions" --> J["HybridAdaptivePolicy"]
end
```



**Sources:** [src/quarryflow/hybrid.py:58-104](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L58-L104) [src/quarryflow/model.py:155-190](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L155-L190) [src/quarryflow/hybrid.py:129-154](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L129-L154)

* * *

### 4.1 Surrogate Model and Bootstrap Ensemble

The `SurrogateModel` serves as a "world model" that approximates the simulator's behavior. It maps a high-dimensional feature vector—containing queue lengths, vehicle types, and frustration indices—to a set of `TARGET_COLUMNS` representing outcomes over a future horizon.

  * **SurrogateModel** : Uses `sklearn.ensemble.GradientBoostingRegressor` as the primary backend [src/quarryflow/model.py:47-56](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L47-L56) If scikit-learn is unavailable, it gracefully falls back to a basic `numpy-ridge` implementation [src/quarryflow/model.py:57-59](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L57-L59)
  * **BootstrapSurrogateEnsemble** : Wraps multiple `SurrogateModel` instances. By training each on a bootstrap sample of the data, the ensemble can provide both a mean prediction and an uncertainty (standard deviation) estimate [src/quarryflow/model.py:155-180](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L155-L180) This uncertainty is critical for the "Safety Shield" mechanism to penalize actions with highly unpredictable outcomes.



For technical details on model training, feature encoding, and serialization, see **[SurrogateModel and BootstrapSurrogateEnsemble](section-3/3-1-surrogatemodel-and-bootstrapsurrogateensemble.md)**.

**Sources:** [src/quarryflow/model.py:20-30](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L20-L30) [src/quarryflow/model.py:33-62](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L33-L62) [src/quarryflow/model.py:189-210](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L189-L210)

* * *

### 4.2 LinUCBResidual Bandit and StateVectorBuilder

While the surrogate models capture general traffic physics, the `LinUCBResidual` bandit adapts to specific scenario nuances and learns from real-time feedback during "training mode" episodes.

  * **StateVectorBuilder** : A utility class that flattens complex simulation objects into the `FEATURE_COLUMNS` schema [src/quarryflow/hybrid.py:58-61](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L58-L61) It performs one-hot encoding for scenarios and actions, ensuring the ML models receive a consistent numerical input [src/quarryflow/hybrid.py:64-104](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L64-L104)
  * **LinUCBResidual** : Implements a contextual bandit that maintains a weight vector `theta` and a covariance matrix `A` [src/quarryflow/hybrid.py:129-136](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L129-L136) It calculates an exploration bonus based on how "novel" the current state-action pair is relative to the training data [src/quarryflow/hybrid.py:148-152](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L148-L152)



For details on the linear algebra behind the bandit, the state vector schema, and how the controller is persisted to JSON, see **[LinUCBResidual Bandit and StateVectorBuilder](section-3/3-2-linucbresidual-bandit-and-statevectorbuilder.md)**.

**Sources:** [src/quarryflow/hybrid.py:25-56](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L25-L56) [src/quarryflow/hybrid.py:141-160](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L141-L160) [src/quarryflow/hybrid.py:177-185](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L177-L185)

* * *

### Data and Feature Schema

The ML layer relies on a structured set of features defined in `hybrid.py`. This ensures that the surrogate and the bandit are always looking at the same representation of the world.

Category| Entities / Fields| Code Reference  
---|---|---  
**Base Features**| `queue_left`, `disorder_index`, `occupancy_risk`, `idling_co2_rate_kgph`| [src/quarryflow/hybrid.py:25-53](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L25-L53)  
**Action Context**| `action_free`, `action_alternating`, `action_priority_left`, etc.| [src/quarryflow/hybrid.py:23](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L23-L23)  
**Scenario Context**| `scenario_light`, `scenario_peak`, `scenario_chaotic`, etc.| [src/quarryflow/hybrid.py:13-21](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L13-L21)  
**Targets**| `average_waiting_time`, `throughput`, `fairness_gap_horizon`| [src/quarryflow/model.py:20-30](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L20-L30)  
  
**Code Entity Mapping**


**Sources:** [src/quarryflow/hybrid.py:58-175](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L58-L175) [src/quarryflow/model.py:33-210](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L33-L210)

