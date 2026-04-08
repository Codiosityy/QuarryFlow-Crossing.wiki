# Core Simulation Engine

Loading...


# Core Simulation Engine

Relevant source files

  * (src/quarryflow/config.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/config.py)
  * (src/quarryflow/domain_types.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py)
  * (src/quarryflow/scenarios.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/scenarios.py)
  * (src/quarryflow/simulator.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py)



The **Core Simulation Engine** is the foundational microsimulation layer of QuarryFlow Crossing. It models the complex, high-disorder dynamics of a railway crossing where vehicles do not follow strict lane discipline. The engine simulates individual vehicle physics, driver behavioral archetypes, and the temporal constraints imposed by railway barrier schedules.

The engine is designed to be "pluggable," allowing different control policies to intervene during the "Clearance Phase" (the period immediately after a barrier opens) to manage the discharge of accumulated queues.

### System Architecture Overview

The simulation operates as a discrete-time stepping engine. At each time step, it updates vehicle positions, checks for conflicts, spawns new arrivals, and queries the active policy for instructions.

#### Code Entity Map: Simulation Flow

The following diagram maps the conceptual simulation stages to the specific classes and methods in the codebase.


**Sources:** [src/quarryflow/simulator.py:36-101](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L36-L101) [src/quarryflow/domain_types.py:51-131](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L51-L131) [src/quarryflow/config.py:6-119](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/config.py#L6-L119)

```mermaid
graph TD
    subgraph "Simulation Lifecycle"
 
       A["ScenarioConfig"] -->|initialized in| B["RailwayCrossingSimulator"]
B -->|reset| C["Initial State"]
C -->|step| D["Update Loop"]
D -->|_spawn_new_vehicles| E["VehicleAgent"]
D -->|_update_vehicles| F["Physics/Behaviors"]
D -->|decide| G["Policy Layer"]
D -->|build_snapshot| H["CrossingStateSnapshot"]
D -->|_build_result| I["SimulationResult"]
end

    subgraph "Logic Entities"
        E ---|spec from| J["VEHICLE_LIBRARY"]
E ---|profile from| K["DRIVER_PROFILES"]
G ---|returns| L["PolicyAction"]
end
```


* * *

### Key Components

The engine is composed of four primary subsystems, each detailed in its own child page:

#### 1\. RailwayCrossingSimulator: Lifecycle and Step Logic

The `RailwayCrossingSimulator` class in `simulator.py` manages the episode lifecycle. It handles the transition between the **Closure Phase** (where queues build up) and the **Clearance Phase** (where policies manage flow). It includes a unique `evaluate_horizon` mechanism that allows policies to "look ahead" by running cloned, fast-forwarded simulations to predict the outcome of specific actions.

For details, see [RailwayCrossingSimulator: Lifecycle and Step Logic](section-1/1-1-railwaycrossingsimulator-lifecycle-and-step-logic.md). **Sources:** [src/quarryflow/simulator.py:36-159](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L36-L159)

#### 2\. Vehicle and Driver Models

Vehicles are represented as `VehicleAgent` objects. Their movement is governed by `VehicleSpec` (physical dimensions/capabilities) and `DriverProfileSpec` (behavioral traits like aggression and reaction time). The engine supports heterogeneous traffic including cars, bikes, and auto-rickshaws, with behaviors ranging from "cautious" to "reckless."

For details, see [Vehicle and Driver Models](section-1/1-2-vehicle-and-driver-models.md). **Sources:** [src/quarryflow/domain_types.py:72-102](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L72-L102) [src/quarryflow/config.py:6-119](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/config.py#L6-L119)

#### 3\. Scenarios and ScenarioConfig

The `ScenarioConfig` defines the environment: approach lengths, arrival rates, vehicle/driver distributions, and the specific schedule of `train_closures`. The `SCENARIO_LIBRARY` provides presets like `peak`, `chaotic`, and `skewed` to test policies under various stress conditions.

For details, see [Scenarios and ScenarioConfig](section-1/1-3-scenarios-and-scenarioconfig.md). **Sources:** [src/quarryflow/scenarios.py:9-53](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/scenarios.py#L9-L53) [src/quarryflow/domain_types.py:51-69](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L51-L69)

#### 4\. State Snapshots and Metrics

The engine produces `CrossingStateSnapshot` objects at regular intervals. These snapshots calculate high-level features such as `disorder_index`, `occupancy_risk`, and `pressure_imbalance`. At the end of an episode, `EpisodeMetrics` aggregates these into a final report on throughput, safety, and fairness.

For details, see [State Snapshots and Metrics](section-1/1-4-state-snapshots-and-metrics.md). **Sources:** [src/quarryflow/domain_types.py:105-160](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L105-L160) [src/quarryflow/simulator.py:326-370](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L326-L370)

* * *

### Data Structures and Relationships

The relationship between configuration, the active agent, and the resulting state is summarized below:

Entity| Role| Key Fields  
---|---|---  
`ScenarioConfig`| Environment Definition| `arrival_rate_per_minute`, `train_closures`, `vehicle_mix`  
`VehicleAgent`| Active Participant| `progress`, `lateral_offset`, `waiting_time`, `speed`  
`PolicyAction`| Control Signal| `mode` (free/alt/priority), `burst_seconds`, `discipline_bonus`  
`CrossingStateSnapshot`| Feature Vector| `queue_lengths`, `disorder_index`, `occupancy_risk`  
  
#### Code Entity Map: Data Flow


**Sources:** [src/quarryflow/domain_types.py:51-160](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L51-L160) [src/quarryflow/simulator.py:161-210](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L161-L210)
