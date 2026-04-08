# Scenarios and ScenarioConfig

Loading...


# Scenarios and ScenarioConfig

Relevant source files

  * (src/quarryflow/config.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/config.py)
  * (src/quarryflow/domain_types.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py)
  * (src/quarryflow/scenarios.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/scenarios.py)



This page documents the configuration system used to define simulation environments in QuarryFlow Crossing. It covers the `ScenarioConfig` dataclass, the factory patterns for generating scenarios, and the predefined library of traffic conditions used for benchmarking and training.

## Scenario Configuration Architecture

The simulation environment is governed by the `ScenarioConfig` dataclass, which aggregates spatial dimensions, temporal parameters, traffic demand, and available control actions.

### ScenarioConfig Dataclass

The `ScenarioConfig` [src/quarryflow/domain_types.py:51-68](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L51-L68) defines the following key attributes:

Attribute| Type| Description  
---|---|---  
`name`| `str`| Identifier for the scenario preset.  
`episode_seconds`| `int`| Total duration of the simulation episode.  
`time_step`| `float`| Simulation resolution (typically 0.5s).  
`approach_length`| `float`| Length of the road segment before the crossing box.  
`disorder_zone_length`| `float`| Distance from the gate where "wrong-side" behavior occurs.  
`arrival_rate_per_minute`| `dict[str, float]`| Poisson arrival rates for `left` and `right` sides.  
`vehicle_mix`| `dict[str, float]`| Probability distribution of vehicle classes (car, bike, auto).  
`driver_mix`| `dict[str, float]`| Probability distribution of driver archetypes.  
`train_closures`| `list[tuple[float, float]]`| Start and end timestamps for barrier closures.  
`actions`| `list[PolicyAction]`| The set of control strategies available to the policy.  
  
**Sources:** [src/quarryflow/domain_types.py:51-68](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L51-L68) [src/quarryflow/scenarios.py:101-131](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/scenarios.py#L101-L131)

### Configuration Factory and Validation

Scenarios are instantiated via the `build_scenario` factory function [src/quarryflow/scenarios.py:96-133](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/scenarios.py#L96-L133) This function merges preset values from the `SCENARIO_LIBRARY` with default system parameters (such as `DEFAULT_ACTIONS` [src/quarryflow/config.py:122-159](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/config.py#L122-L159)).

Before a configuration is returned, it is passed through `validate_scenario_config` [src/quarryflow/scenarios.py:60-94](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/scenarios.py#L60-L94) which enforces:

  * Positive values for all physical and temporal lengths [src/quarryflow/scenarios.py:61-74](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/scenarios.py#L61-L74)
  * Probability distributions (`vehicle_mix`, `driver_mix`) must sum to 1.0 [src/quarryflow/scenarios.py:81-84](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/scenarios.py#L81-L84)
  * Valid `PolicyAction` modes and positive burst durations [src/quarryflow/scenarios.py:85-93](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/scenarios.py#L85-L93)



**Sources:** [src/quarryflow/scenarios.py:60-133](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/scenarios.py#L60-L133) [src/quarryflow/config.py:122-159](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/config.py#L122-L159)

## Scenario Library Presets

The `SCENARIO_LIBRARY` [src/quarryflow/scenarios.py:9-53](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/scenarios.py#L9-L53) contains predefined traffic patterns designed to test different aspects of the control policies.

### Traffic Demand Presets

Preset Name| Arrival Rate (L/R)| Closure Schedule| Complexity  
---|---|---|---  
`light`| 13.0 / 12.0| Two short closures| Low  
`peak`| 18.0 / 18.0| Moderate duration| Medium  
`chaotic`| 22.0 / 20.0| Long, frequent closures| High  
`peak_left_skew`| 24.0 / 14.0| Unbalanced demand| High  
`peak_right_skew`| 14.0 / 24.0| Unbalanced demand| High  
  
### Behavioral Presets

  * **`chaotic_aggressive`** : Uses the `chaotic` arrival rates but shifts the `driver_mix` toward `assertive`, `aggressive`, and `reckless` profiles (65% combined) [src/quarryflow/scenarios.py:35-47](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/scenarios.py#L35-L47)
  * **`chaotic_long_gate`** : Extends the episode duration to 720s and increases the duration of train closures to maximize queue pressure [src/quarryflow/scenarios.py:48-52](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/scenarios.py#L48-L52)



**Sources:** [src/quarryflow/scenarios.py:9-53](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/scenarios.py#L9-L53)

## Data Flow: From Preset to Simulation

The following diagram illustrates how natural language scenario requirements are transformed into code entities and eventually consumed by the `RailwayCrossingSimulator`.

### Scenario Construction Flow
NODE["Preset Selection to Simulator Injection"]
**Sources:** [src/quarryflow/scenarios.py:9-133](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/scenarios.py#L9-L133) [src/quarryflow/domain_types.py:51-68](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L51-L68)

## Behavioral Distributions

Scenarios define the "personality" of the traffic through `vehicle_mix` and `driver_mix`. These distributions are used by the simulator to sample specific `VehicleAgent` properties during the `spawn_vehicle` process.

### Default Distributions

Unless overridden by a specific preset (like `chaotic_aggressive`), `build_scenario` applies the following defaults:

**Vehicle Mix[ src/quarryflow/scenarios.py114](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/scenarios.py#L114-L114):**

  * `car`: 60%
  * `bike`: 25%
  * `auto`: 15%



**Driver Mix[ src/quarryflow/scenarios.py118-125](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/scenarios.py#L118-L125):**

  * `cautious`: 8%
  * `compliant`: 22%
  * `opportunistic`: 34%
  * `assertive`: 16%
  * `aggressive`: 14%
  * `reckless`: 6%

```mermaid
graph LR
    subgraph "ScenarioConfig"
        direction TB
        VM["vehicle_mix"]
DM["driver_mix"]
end

    subgraph "src/quarryflow/config.py"
        direction TB
        VL["VEHICLE_LIBRARY"]
DP["DRIVER_PROFILES"]
end

    subgraph "src/quarryflow/domain_types.py"
        direction TB
        VS["VehicleSpec"]
DPS["DriverProfileSpec"]
VA["VehicleAgent"]
end

 
   VM -.->|references keys in| VL
 
   DM -.->|references keys in| DP
    VL ---|contains| VS
    DP ---|contains| DPS
 
   VS -->|parameters for| VA
 
   DPS -->|parameters for| VA
```




### Behavioral Entity Mapping

The following diagram bridges the high-level configuration to the specific behavioral specs defined in the engine.
NODE["Config to Behavioral Specification Mapping"]
**Sources:** [src/quarryflow/config.py:6-119](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/config.py#L6-L119) [src/quarryflow/domain_types.py:12-37](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L12-L37) [src/quarryflow/scenarios.py:114-127](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/scenarios.py#L114-L127)
