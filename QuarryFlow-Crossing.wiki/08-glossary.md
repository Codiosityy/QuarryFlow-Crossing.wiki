# Glossary

Relevant source files

  * [Planning/plan.md](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/Planning/plan.md?plain=1)
  * [README.md](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/README.md?plain=1)
  * (app/streamlit_app.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/streamlit_app.py)
  * (src/quarryflow/behaviors.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/behaviors.py)
  * (src/quarryflow/domain_types.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py)
  * (src/quarryflow/hybrid.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py)
  * (src/quarryflow/model.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py)
  * (src/quarryflow/policy.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py)
  * (src/quarryflow/scenarios.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/scenarios.py)
  * (src/quarryflow/simulator.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py)



This page provides definitions for codebase-specific terms, domain concepts, and key class entities within the **QuarryFlow Crossing** simulation environment. It serves as a technical reference for onboarding engineers to understand the mapping between traffic engineering concepts and their implementation in the Python source code.

## System Architecture Overview

The simulation operates as a discrete-time microsimulation where individual `VehicleAgent` entities interact based on `DriverProfileSpec` behaviors and are regulated by `PolicyAction` decisions.

### Core Data Flow

The following diagram illustrates how simulation state is transformed into actionable intelligence by the control policies.

**Natural Language to Code Entity Mapping**

```mermaid
graph TD
    subgraph "Simulation Space"
        A["Traffic State"] -- "build_snapshot()" --> B["CrossingStateSnapshot"]
B -- "to_feature_row()" --> C["Feature Vector"]
end

    subgraph "Decision Space"
        C -- "predict_row()" --> D["SurrogateModel"]
D -- "HorizonOutcome" --> E["AdaptivePolicy"]
E -- "decide()" --> F["PolicyAction"]
end

    subgraph "Execution Space"
        F -- "step()" --> G["RailwayCrossingSimulator"]
G -- "Updates Positions" --> A
    end
```



Sources: [src/quarryflow/simulator.py:131](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L131-L131) [src/quarryflow/domain_types.py:132-160](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L132-L160) [src/quarryflow/policy.py:130-152](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L130-L152)

* * *

## Domain Concepts & Definitions

### 1\. Approach and Recovery

  * **Approach Length** : The distance (in meters) from the spawn point to the railway barrier. Vehicles queue within this zone during a closure.
  * **Recovery Length** : The distance after the crossing box where vehicles are considered "cleared" from the simulation's primary bottleneck.
  * **Crossing Box** : The shared conflict zone where the railway tracks intersect the road.



Sources: [src/quarryflow/domain_types.py:55-58](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L55-L58) [src/quarryflow/scenarios.py:105-108](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/scenarios.py#L105-L108)

### 2\. Behavioral Metrics

  * **Disorder Index** : A measure of lateral friction and non-lane-based behavior, calculated based on the standard deviation of vehicle lateral offsets near the gate.
  * **Bike Infiltration** : The ratio of two-wheelers that filter to the front of the queue during a red light.
  * **Wrong-Side Queue Share** : The percentage of vehicles occupying the opposing lane's space to bypass the queue.
  * **Dilemma Zone Pressure** : A calculated stress level for drivers approaching the gate as it begins to close.



Sources: [src/quarryflow/behaviors.py:87-129](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/behaviors.py#L87-L129) [src/quarryflow/domain_types.py:114-117](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L114-L117)

* * *

## Key Class Entities

### Simulation Core

Class| File| Responsibility  
---|---|---  
`RailwayCrossingSimulator`| [src/quarryflow/simulator.py:36](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L36-L36)| Orchestrates the episode lifecycle, vehicle movement, and barrier state transitions.  
`VehicleAgent`| [src/quarryflow/domain_types.py:72](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L72-L72)| Dataclass representing a single vehicle's physical state (position, speed, fuel) and driver traits.  
`ScenarioConfig`| [src/quarryflow/domain_types.py:51](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L51-L51)| Defines environment parameters: arrival rates, train closure timings, and geometry.  
  
### Intelligence & Policy

Class| File| Responsibility  
---|---|---  
`AdaptivePolicy`| [src/quarryflow/policy.py:126](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/policy.py#L126-L126)| High-level controller that selects actions using heuristics, rollouts, or ML models.  
`SurrogateModel`| [src/quarryflow/model.py:33](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L33-L33)| Predicts `HorizonOutcome` (throughput, delay) for a given state-action pair.  
`LinUCBResidual`| [src/quarryflow/hybrid.py:129](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L129-L129)| A contextual bandit implementation used for online exploration and residual reward learning.  
`StateVectorBuilder`| [src/quarryflow/hybrid.py:58](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L58-L58)| Utility to transform `CrossingStateSnapshot` into the numerical arrays required by ML models.  
  
* * *

## Technical Abbreviations

  * **LPH / KGPH** : Liters Per Hour / Kilograms Per Hour. Units for `idling_fuel_rate_lph` and `idling_co2_rate_kgph`.
  * **UCB** : Upper Confidence Bound. Refers to the exploration mechanism in `LinUCBResidual`.
  * **GBR** : Gradient Boosting Regressor. The default ML backend in `SurrogateModel`.
  * **MSE** : Mean Squared Error. Used during `SurrogateModel` training (implied by `sklearn` usage).



Sources: [src/quarryflow/domain_types.py:121-122](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L121-L122) [src/quarryflow/model.py:49-55](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L49-L55)

* * *

```mermaid
graph LR
    subgraph "PolicyAction Modes"
        P1["'free'"] -- "No restrictions" --> S1["Simulator: All Move"]
P2["'alternating'"] -- "burst_seconds" --> S2["Simulator: Side Flip"]
P3["'priority'"] -- "priority_side" --> S3["Simulator: One Side Only"]
end

    subgraph "Simulator Constraints"
        S1 -- "Update" --> V["VehicleAgent.speed"]
S2 -- "Update" --> V
        S3 -- "Update" --> V
    end
```


## Control Action Logic

The system regulates traffic via `PolicyAction` objects. The logic for how these affect the simulator is distributed between the policy's decision and the simulator's physics step.

**Action Implementation Mapping**


Sources: [src/quarryflow/domain_types.py:40-48](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L40-L48) [src/quarryflow/simulator.py:161-180](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L161-L180)

### Policy Parameters

  * **burst_seconds** : The duration one side is allowed to flow before a switch occurs in `alternating` mode.
  * **settling_delay** : A pause introduced after a barrier opens to allow "disordered" vehicles to clear the box before high-speed flow begins.
  * **discipline_bonus** : A modifier that reduces the `lateral_offset` (weaving) of vehicles when a specific policy is active.



Sources: [src/quarryflow/domain_types.py:43-47](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L43-L47) [src/quarryflow/behaviors.py:75-76](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/behaviors.py#L75-L76)

