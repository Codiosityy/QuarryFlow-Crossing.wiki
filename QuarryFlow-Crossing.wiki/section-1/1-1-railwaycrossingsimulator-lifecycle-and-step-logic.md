# RailwayCrossingSimulator: Lifecycle and Step Logic

Loading...


# RailwayCrossingSimulator: Lifecycle and Step Logic

Relevant source files

  * (src/quarryflow/domain_types.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py)
  * (src/quarryflow/simulator.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py)



The `RailwayCrossingSimulator` class, defined in `src/quarryflow/simulator.py`, is the central orchestration engine for the microsimulation. It manages the temporal progression of the episode, vehicle physics, barrier state transitions, and the interface with control policies.

## Episode Lifecycle

The simulator follows a standard reinforcement-learning-style lifecycle: `reset` $\rightarrow$ `step` (repeated) $\rightarrow$ `build_result`.

### Initialization and Reset

Upon instantiation, the simulator validates the `ScenarioConfig` [src/quarryflow/simulator.py:38-39](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L38-L39) and initializes the random number generators for spawning and behavior [src/quarryflow/simulator.py:50-51](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L50-L51) The `reset` method clears all vehicle lists, resets the global clock to zero, and determines the initial barrier state based on the scenario's train closure schedule [src/quarryflow/simulator.py:52-53](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L52-L53)

### The Step Function

The `step` method [src/quarryflow/simulator.py:161-240](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L161-L240) represents a single atomic time increment (`config.time_step`). Its execution flow is as follows:

  1. **Barrier State Update** : Checks if the barrier has transitioned from closed to open [src/quarryflow/simulator.py:163-165](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L163-L165)
  2. **Vehicle Spawning** : Injects new vehicles into the queues based on arrival rates [src/quarryflow/simulator.py172](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L172-L172)
  3. **Policy Decision** : If the barrier is open and the `decision_interval` has elapsed, the provided policy is queried to select a new `PolicyAction` [src/quarryflow/simulator.py:175-177](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L175-L177)
  4. **Movement Physics** : Iterates through all active vehicles on both sides to update their positions, speeds, and lateral offsets [src/quarryflow/simulator.py:188-210](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L188-L210)
  5. **Conflict Resolution** : Detects if vehicles from opposite sides are attempting to enter the crossing box simultaneously [src/quarryflow/simulator.py:214-222](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L214-L222)
  6. **Clearance Tracking** : Monitors when the initial queue formed during a closure is fully dissipated [src/quarryflow/simulator.py:228-232](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L228-L232)



### Result Construction

At the end of an episode, `_build_result` [src/quarryflow/simulator.py:348-373](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L348-L373) aggregates cumulative statistics into an `EpisodeMetrics` object, including throughput, mean waiting times, and total emissions (CO2/Fuel) [src/quarryflow/simulator.py:353-366](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L353-L366)

**Simulator Lifecycle Flow**


Sources: [src/quarryflow/simulator.py:36-101](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L36-L101) [src/quarryflow/simulator.py:161-240](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L161-L240) [src/quarryflow/simulator.py:348-373](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L348-L373)

* * *

## Vehicle Spawning and Physics

### Spawning Logic

The `_spawn_new_vehicles` method [src/quarryflow/simulator.py:242-261](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L242-L261) uses a Poisson-like process. For each side (LEFT/RIGHT), it calculates the probability of arrival based on `arrival_rate_per_minute` [src/quarryflow/simulator.py246](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L246-L246) If a vehicle is spawned, `spawn_vehicle` from `behaviors.py` is called to select a `VehicleSpec` and `DriverProfileSpec` from the configured mixes [src/quarryflow/simulator.py253](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L253-L253)

### Movement and Constraints

Vehicle movement is governed by a simplified car-following and lateral movement model:

  * **Longitudinal** : Vehicles accelerate toward their `desired_speed` unless limited by the vehicle in front or the barrier [src/quarryflow/simulator.py:444-460](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L444-L460)
  * **Lateral** : Vehicles use `update_lateral_offset` to model "filtering" behavior (e.g., bikes moving to the front of the queue) [src/quarryflow/simulator.py429](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L429-L429)
  * **Barrier Constraints** : When `barrier_closed` is true, vehicles must stop before the `approach_length` mark [src/quarryflow/simulator.py:446-447](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L446-L447)



**Vehicle State Transitions**


Sources: [src/quarryflow/simulator.py:242-261](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L242-L261) [src/quarryflow/simulator.py:417-463](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L417-L463) [src/quarryflow/domain_types.py:72-102](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L72-L102)

* * *

## Conflict Resolution and Clearance

### Barrier State Transitions

The barrier state is a deterministic function of time, defined by `train_closures` in the `ScenarioConfig` [src/quarryflow/simulator.py:263-270](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L263-L270)

### Conflict Resolution

When the barrier opens, the `_resolve_conflicts` method [src/quarryflow/simulator.py:214-222](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L214-L222) prevents gridlock. If vehicles from both `LEFT` and `RIGHT` sides are within the `disorder_zone` and trying to enter the `crossing_box`, the simulator applies a "freeze" to one side [src/quarryflow/simulator.py:217-219](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L217-L219) This is influenced by the `PolicyAction` currently in effect (e.g., `priority_side`) [src/quarryflow/simulator.py:449-451](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L449-L451)

### Clearance Tracking

The simulator tracks the "Clearance Duration"—the time required to empty the crossing after a barrier opens [src/quarryflow/simulator.py:228-232](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L228-L232)

  1. **Start** : Triggered when the barrier opens and `queue_counts > 0` [src/quarryflow/simulator.py:168-170](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L168-L170)
  2. **End** : Triggered when `crossing_occupancy` becomes 0 and both queues are empty [src/quarryflow/simulator.py230](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L230-L230)
  3. **Data** : Stored in `clearance_durations` list for metric calculation [src/quarryflow/simulator.py74](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L74-L74)



Sources: [src/quarryflow/simulator.py:165-171](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L165-L171) [src/quarryflow/simulator.py:214-222](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L214-L222) [src/quarryflow/simulator.py:228-232](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L228-L232)

* * *

## The evaluate_horizon Mechanism

A critical feature for `AdaptivePolicy` is the `evaluate_horizon` method [src/quarryflow/simulator.py:102-159](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L102-L159) This allows the system to perform a "look-ahead" or "rollout" to predict the consequences of an action.

  1. **Cloning** : The simulator creates a deep copy of its current state using `clone()` [src/quarryflow/simulator.py103](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L103-L103)
  2. **Fast-Forward** : The clone runs for a specified `duration` (e.g., 20 seconds) using a specific policy [src/quarryflow/simulator.py:119-120](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L119-L120)
  3. **Outcome Capture** : It records the `HorizonOutcome`, which includes: 
     * `throughput`: Vehicles cleared per hour [src/quarryflow/simulator.py136](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L136-L136)
     * `occupancy_risk_horizon`: Peak risk observed during the rollout [src/quarryflow/simulator.py153](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L153-L153)
     * `fairness_gap_horizon`: The difference in throughput between the two sides [src/quarryflow/simulator.py:138-141](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L138-L141)

Metric| Code Entity| Calculation Logic  
---|---|---  
**Throughput**| `HorizonOutcome.throughput`| `(cleared_end - cleared_start) / elapsed * 3600`  
**Congestion**| `HorizonOutcome.max_congestion_length`| `max(snapshot.queue_lengths)` over horizon  
**Fairness**| `HorizonOutcome.fairness_gap_horizon`| `abs(delta_left - delta_right) / max(1, total_delta)`  
**Risk**| `HorizonOutcome.occupancy_risk_horizon`| `max(snapshot.occupancy_risk)` over horizon  
  
Sources: [src/quarryflow/simulator.py:102-159](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/simulator.py#L102-L159) [src/quarryflow/domain_types.py:164-174](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L164-L174)
