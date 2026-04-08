# Vehicle and Driver Models

Loading...


# Vehicle and Driver Models

Relevant source files

  * (src/quarryflow/behaviors.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/behaviors.py)
  * (src/quarryflow/config.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/config.py)
  * (src/quarryflow/domain_types.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py)



This page documents the modeling of individual entities within the QuarryFlow Crossing simulation. The system uses a decoupled architecture where physical properties are defined by **Vehicle Models** , while behavioral traits and decision-making parameters are defined by **Driver Models**.

## 1\. Core Data Structures

The simulation defines three primary dataclasses in `src/quarryflow/domain_types.py` to manage vehicle and driver specifications.

### VehicleSpec

Defines the physical and environmental footprint of a vehicle type.

  * **Dimensions** : `length` and `width` impact queue packing and crossing occupancy [src/quarryflow/domain_types.py:30-31](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L30-L31)
  * **Performance** : `desired_speed` and `acceleration` set the base physical limits [src/quarryflow/domain_types.py:32-33](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L32-L33)
  * **Maneuverability** : `lateral_flexibility` determines how much the vehicle can deviate from the lane center (e.g., for filtering or "squeezing") [src/quarryflow/domain_types.py34](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L34-L34)
  * **Emissions** : `idle_fuel_liters_per_second` and `idle_co2_kg_per_second` track environmental impact during barrier closures [src/quarryflow/domain_types.py:35-36](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L35-L36)



### DriverProfileSpec

Defines the behavioral characteristics and psychological traits of a driver archetype.

  * **Aggression** : Influences lateral pressure and "squeezing" behavior [src/quarryflow/domain_types.py19](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L19-L19)
  * **Reaction Time** : Defined by `reaction_time_mean` and `reaction_time_jitter` to model the delay in starting after a barrier opens or a lead vehicle moves [src/quarryflow/domain_types.py:21-22](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L21-L22)
  * **Risk Factors** : `gate_rush_bias` (tendency to cross as the barrier closes) and `encroachment_bias` [src/quarryflow/domain_types.py:18-23](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L18-L23)
  * **Compliance** : `idling_propensity` determines the probability of a driver turning off their engine during a long wait [src/quarryflow/domain_types.py24](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L24-L24)



### VehicleAgent

The runtime instance representing a single vehicle on the road. It combines a `VehicleSpec` and a `DriverProfileSpec` into a set of active state variables like `progress`, `speed`, and `lateral_offset` [src/quarryflow/domain_types.py:72-101](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L72-L101)

* * *

## 2\. Vehicle Library

The simulation provides three standard vehicle classes in `VEHICLE_LIBRARY` [src/quarryflow/config.py:6-37](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/config.py#L6-L37)

Vehicle Class| Length (m)| Width (m)| Lat. Flex| Role  
---|---|---|---|---  
**Car**|  4.4| 1.8| 0.4| Standard passenger vehicle; occupies full lane width.  
**Bike**|  2.0| 0.7| 1.0| High flexibility; capable of "infiltration" and filtering through queues.  
**Auto-Rickshaw**|  3.2| 1.3| 0.6| Intermediate size; often contributes to "squeezing" at the gate.  
  
**Sources:** [src/quarryflow/config.py:6-37](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/config.py#L6-L37) [src/quarryflow/domain_types.py:28-37](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L28-L37)

* * *

## 3\. Driver Archetypes

The `DRIVER_PROFILES` dictionary defines six archetypes that scale from high compliance to high risk [src/quarryflow/config.py:40-119](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/config.py#L40-L119)

### Profile Comparison Table

Profile| Aggression| Reaction Mean (s)| Gate Rush Bias| Idling Propensity  
---|---|---|---|---  
**Cautious**|  0.10| 2.60| 0.08| 0.88  
**Compliant**|  0.20| 1.80| 0.18| 0.92  
**Opportunistic**|  0.55| 1.30| 0.42| 0.95  
**Assertive**|  0.72| 1.00| 0.58| 0.96  
**Aggressive**|  0.90| 0.74| 0.73| 0.98  
**Reckless**|  1.00| 0.52| 0.86| 0.99  
  
**Sources:** [src/quarryflow/config.py:40-119](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/config.py#L40-L119) [src/quarryflow/domain_types.py:13-25](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L13-L25)

* * *

## 4\. Spawning and Behavioral Logic

### Vehicle Spawning

The `spawn_vehicle` function in `behaviors.py` acts as the factory for new agents. It samples vehicle and driver types based on the `vehicle_mix` and `driver_mix` defined in the `ScenarioConfig` [src/quarryflow/behaviors.py:20-57](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/behaviors.py#L20-L57)

**Logic Flow for`spawn_vehicle`:**

  1. Sample `vehicle_key` and `driver_key` using a weighted random draw [src/quarryflow/behaviors.py:28-29](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/behaviors.py#L28-L29)
  2. Calculate `reaction_time` using a Gaussian distribution based on the driver's mean and jitter [src/quarryflow/behaviors.py:32-35](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/behaviors.py#L32-L35)
  3. Set the physical `max_accel` and `desired_speed` by multiplying the base `VehicleSpec` value by the `DriverProfileSpec` multiplier [src/quarryflow/behaviors.py:44-45](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/behaviors.py#L44-L45)
  4. Determine `engine_on_when_waiting` based on the driver's `idling_propensity` [src/quarryflow/behaviors.py56](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/behaviors.py#L56-L56)



### Lateral Movement and Disorder

The `update_lateral_offset` function simulates the "disorder" common at chaotic crossings. It calculates a `behavior_pressure` based on aggression and flexibility [src/quarryflow/behaviors.py:60-85](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/behaviors.py#L60-L85)

  * **Disorder Zone** : Lateral movement only occurs within the `disorder_zone_length` (area near the gate) [src/quarryflow/behaviors.py70](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/behaviors.py#L70-L70)
  * **Squeezing Logic** : If the barrier is closed, vehicles calculate a `target` lateral offset based on `gate_rush_bias` and `behavior_pressure`. This causes vehicles (especially bikes) to drift toward the edges or center-line to find gaps [src/quarryflow/behaviors.py:80-82](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/behaviors.py#L80-L82)
  * **Discipline Bonus** : Policies can reduce disorder by providing a `discipline_bonus`, which lowers the effective `behavior_pressure` [src/quarryflow/behaviors.py75](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/behaviors.py#L75-L75)



**Sources:** [src/quarryflow/behaviors.py:20-85](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/behaviors.py#L20-L85) [src/quarryflow/domain_types.py:51-69](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L51-L69)

* * *

## 5\. Behavioral Metrics Functions

`behaviors.py` contains several functions used to compute state features for the simulation snapshots.

  * **`bike_infiltration_score`** : Calculates the ratio of bikes that have moved significantly away from the lane center (lateral offset > 0.55) within 12 meters of the gate [src/quarryflow/behaviors.py:87-97](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/behaviors.py#L87-L97)
  * **`dilemma_zone_pressure`** : Measures the psychological pressure on drivers when the barrier is about to close, weighted by `gate_rush_bias` and `reaction_time` [src/quarryflow/behaviors.py:100-128](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/behaviors.py#L100-L128)
  * **`wrong_side_queue_share`** : Measures the proportion of vehicles that have drifted into the "wrong side" of the road near the gate, often caused by high congestion backlog [src/quarryflow/behaviors.py:131-152](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/behaviors.py#L131-L152)
  * **`idling_snapshot`** : Aggregates the number of vehicles with engines running while stopped and calculates the instantaneous fuel/CO2 rates [src/quarryflow/behaviors.py:155-172](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/behaviors.py#L155-L172)



**Sources:** [src/quarryflow/behaviors.py:87-188](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/behaviors.py#L87-L188)

* * *

## 6\. System Mapping Diagrams


```mermaid
graph TD
    subgraph "Natural Language Space (Config)"
        C["'car' (VehicleSpec)"]
D["'reckless' (DriverProfileSpec)"]
end

    subgraph "Code Entity Space (Runtime)"
        S["spawn_vehicle()"]
VA["VehicleAgent instance"]
S -->|samples| C
 
       S -->|samples| D
 
       S -->|constructs| VA
        
 
       VA -->|uses| L["length / width"]
VA -->|uses| DS["desired_speed * multiplier"]
VA -->|uses| RT["reaction_time (Gauss)"]
end
```

### Entity Association: Config to Agent

This diagram shows how static configuration data is transformed into a dynamic `VehicleAgent`.


**Sources:** [src/quarryflow/behaviors.py:20-57](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/behaviors.py#L20-L57) [src/quarryflow/config.py:6-119](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/config.py#L6-L119)

```mermaid
graph TD
    subgraph "Environment State"
        BC["barrier_closed (bool)"]
DZ["in_disorder_zone (bool)"]
DB["discipline_bonus (float)"]
end

    subgraph "Behavior Functions (behaviors.py)"
        ULO["update_lateral_offset()"]
BIS["bike_infiltration_score()"]
WSQ["wrong_side_queue_share()"]
end

 
   BC --> ULO
 
   DZ --> ULO
 
   DB --> ULO
    
 
   ULO -->|updates| LO["VehicleAgent.lateral_offset"]
LO --> BIS
 
   LO --> WSQ
    
 
   BIS -->|output| CSS["CrossingStateSnapshot"]
WSQ -->|output| CSS
```


### Behavioral State Transitions

This diagram maps the influence of environment states on vehicle behavior functions.


**Sources:** [src/quarryflow/behaviors.py:60-152](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/behaviors.py#L60-L152) [src/quarryflow/domain_types.py:105-131](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L105-L131)
