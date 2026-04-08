# LinUCBResidual Bandit and StateVectorBuilder

Loading...


# LinUCBResidual Bandit and StateVectorBuilder

Relevant source files

  * (src/quarryflow/domain_types.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py)
  * (src/quarryflow/hybrid.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py)



The machine learning layer of QuarryFlow Crossing utilizes a contextual bandit to learn from the "residuals" of the surrogate model's predictions. While the surrogate ensemble provides a baseline expectation of traffic outcomes, the `LinUCBResidual` bandit explores action-state pairs to refine decision-making in real-time, accounting for nuances the static models might miss.

### LinUCBResidual Bandit Implementation

The `LinUCBResidual` class implements a Linear Upper Confidence Bound (LinUCB) algorithm [src/quarryflow/hybrid.py:129-130](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L129-L130) It is specifically designed to work with "residual rewards"—the difference between the actual observed reward and the reward predicted by the surrogate ensemble.

#### Mathematical Components

The bandit maintains two primary data structures to calculate the payoff estimate and the exploration bonus:

  * **Matrix A** : A square matrix of size $d \times d$ (where $d$ is the number of features) representing the covariance of the observed context vectors [src/quarryflow/hybrid.py134](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L134-L134)
  * **Vector b** : A vector of size $d$ representing the weighted sum of observed residual rewards [src/quarryflow/hybrid.py135](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L135-L135)



#### Key Operations

Function| Description| Implementation  
---|---|---  
`theta()`| Computes the coefficient vector $\theta$ by solving the linear system $A\theta = b$.| [src/quarryflow/hybrid.py:141-142](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L141-L142)  
`mean()`| Predicts the expected residual reward for a given context vector.| [src/quarryflow/hybrid.py:144-146](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L144-L146)  
`bonus()`| Calculates the UCB exploration bonus based on the uncertainty of the context (the "width" of the confidence interval).| [src/quarryflow/hybrid.py:148-151](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L148-L151)  
`score()`| Returns the sum of `mean` and `bonus`. This is the value used to rank actions.| [src/quarryflow/hybrid.py:153-154](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L153-L154)  
`update()`| Performs an online update of $A$ and $b$ using a new observation (rank-1 update).| [src/quarryflow/hybrid.py:156-159](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L156-L159)  
  
**Sources:** [src/quarryflow/hybrid.py:129-174](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L129-L174)

* * *

### Feature Schema and StateVectorBuilder

To bridge the simulation state with the bandit's linear algebra requirements, the system uses a standardized feature schema defined in `FEATURE_COLUMNS` [src/quarryflow/hybrid.py55](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L55-L55)

#### FEATURE_COLUMNS Schema

The vector is composed of three distinct segments:

  1. **BASE_COLUMNS** : 27 continuous metrics from the `CrossingStateSnapshot`, including queue lengths, speeds, and environmental factors like `idling_fuel_rate_lph` [src/quarryflow/hybrid.py:25-53](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L25-L53)
  2. **SCENARIO_COLUMNS** : One-hot encoded indicators for the active scenario (e.g., `scenario_peak`, `scenario_chaotic`) [src/quarryflow/hybrid.py:13-21](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L13-L21)
  3. **ACTION_COLUMNS** : One-hot encoded indicators for the candidate action being evaluated (e.g., `action_free_flow`, `action_priority_left`) [src/quarryflow/hybrid.py23](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L23-L23)



#### StateVectorBuilder.build()

The `StateVectorBuilder` class provides the logic for transforming raw simulation data into this flat vector format.

  * **`build()`** : Takes a `CrossingStateSnapshot`, a candidate `action_name`, and the current `ScenarioConfig` to produce a dictionary of features [src/quarryflow/hybrid.py:64-104](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L64-L104)
  * **`as_array()`** : Converts the feature dictionary into a `numpy.ndarray` suitable for matrix multiplication [src/quarryflow/hybrid.py:107-109](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L107-L109)



**Sources:** [src/quarryflow/hybrid.py:13-126](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L13-L126)

* * *

### Data Flow: From Snapshot to Bandit Score

The following diagram illustrates how the simulation state is transformed into a feature vector and processed by the bandit to produce a score.

**Bandit Decision Logic Flow**

```mermaid
graph TD
    subgraph "Simulation Space"
        S["CrossingStateSnapshot"]
C["ScenarioConfig"]
end

    subgraph "Code Entity: StateVectorBuilder"
        B["StateVectorBuilder.build()"]
A["StateVectorBuilder.as_array()"]
end

    subgraph "Code Entity: LinUCBResidual"
        TH["theta() = solve(A, b)"]
MN["mean() = theta ⋅ vector"]
BN["bonus() = alpha * sqrt(vector ⋅ A⁻¹ ⋅ vector)"]
SC["score() = mean + bonus"]
end

 
   S --> B
 
   C --> B
    B -- "Feature Dict" --> A
    A -- "np.ndarray" --> MN
    A -- "np.ndarray" --> BN
 
   TH --> MN
 
   MN --> SC
 
   BN --> SC
    SC -- "Action Utility" --> FinalDecision["Policy Selection"]
```



**Sources:** [src/quarryflow/hybrid.py:58-104](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L58-L104) [src/quarryflow/hybrid.py:141-154](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L141-L154)

* * *

### Serialization and Persistence

The bandit state and the controller configuration are persisted as JSON to allow for offline training and online deployment.

#### save_hybrid_controller

This function serializes the entire hybrid control state into a single JSON file. It captures:

  * **AdaptivePolicyConfig** : Reward weights and safety thresholds [src/quarryflow/hybrid.py180](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L180-L180)
  * **LinUCBResidual State** : The `A` matrix, `b` vector, and `alpha` parameter [src/quarryflow/hybrid.py181](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L181-L181)
  * **Metadata** : Training timestamps or versioning info [src/quarryflow/hybrid.py182](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L182-L182)



#### load_hybrid_controller

This function reconstructs the objects from JSON. It uses the `from_dict` methods of both `AdaptivePolicyConfig` [src/quarryflow/domain_types.py:208-210](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L208-L210) and `LinUCBResidual` [src/quarryflow/hybrid.py:170-174](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L170-L174) to restore state.

**Hybrid Controller Persistence Structure**


**Sources:** [src/quarryflow/hybrid.py:161-174](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L161-L174) [src/quarryflow/hybrid.py:177-190](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/hybrid.py#L177-L190) [src/quarryflow/domain_types.py:205-210](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/domain_types.py#L205-L210)
