# SurrogateModel and BootstrapSurrogateEnsemble

Loading...


# SurrogateModel and BootstrapSurrogateEnsemble

Relevant source files

  * (src/quarryflow/evaluation.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py)
  * (src/quarryflow/model.py)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py)



The machine learning layer of QuarryFlow Crossing relies on surrogate modeling to predict traffic outcomes based on the current state of the railway crossing and a proposed control action. This page documents the `SurrogateModel` class, which handles single-model regression, and the `BootstrapSurrogateEnsemble` class, which provides uncertainty estimates through bootstrapping.

### Overview of Surrogate Modeling

The surrogate models serve as a "fast-forward" mechanism for the `HybridAdaptivePolicy`. Instead of running a full microsimulation rollout for every possible action, the policy queries the surrogate to estimate the likely impact on key performance indicators (KPIs) like throughput, waiting time, and safety risks.

#### Target Columns

The models are trained to predict a specific set of horizon-based metrics defined in `TARGET_COLUMNS`:

  * `average_waiting_time`: Predicted mean delay for vehicles.
  * `throughput`: Predicted number of vehicles clearing the crossing.
  * `max_congestion_length`: Predicted peak queue size.
  * `occupancy_risk_horizon`: Predicted risk of vehicles being trapped on tracks.
  * `fairness_gap_horizon`: Predicted imbalance between left and right lane service.
  * `wrong_side_queue_share_horizon`: Predicted percentage of vehicles in opposing lanes.
  * `idling_fuel_liters_horizon`: Predicted fuel consumption.
  * `mean_clearance_time_horizon` / `worst_clearance_time_horizon`: Predicted safety margins during barrier closure.



Sources: [src/quarryflow/model.py:20-30](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L20-L30)

* * *

### SurrogateModel Implementation

The `SurrogateModel` class is designed with a dual-backend approach to ensure functionality even in environments where `scikit-learn` is not installed.

#### Backend Logic

  1. **sklearn-gbr** : If `scikit-learn` is available, the model uses a `MultiOutputRegressor` wrapping a `GradientBoostingRegressor`. It is configured with `n_estimators=180` and `max_depth=3` to balance accuracy and inference speed [src/quarryflow/model.py:47-56](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L47-L56)
  2. **numpy-ridge** : As a fallback, the model implements a Ridge Regression solver using `numpy.linalg.pinv`. This ensures that the simulation can still run and predict using basic linear algebra [src/quarryflow/model.py:58-59](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L58-L59) [src/quarryflow/model.py:140-146](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L140-L146)



#### Feature Encoding

The `_encode_features` method handles the transformation of raw state dictionaries into numerical design matrices. It automatically identifies categorical columns and applies one-hot encoding via `pd.get_dummies` [src/quarryflow/model.py:123-129](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L123-L129) During prediction, it ensures that the feature columns match those seen during training, filling missing columns with zeros [src/quarryflow/model.py:134-138](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L134-L138)

#### Model Lifecycle Diagram

The following diagram illustrates the lifecycle of a `SurrogateModel` from training data collection to prediction.

**SurrogateModel Data Flow**

```mermaid
graph TD
    subgraph "Data Preparation"
 
       A["collect_counterfactual_rows"] --> B["StateVectorBuilder.build"]
B --> C["training_data.csv"]
end

    subgraph "SurrogateModel.fit()"
 
       C --> D["_encode_features"]
D --> E{"SKLEARN_AVAILABLE?"}
E -- "Yes" --> F["MultiOutputRegressor(GBR)"]
E -- "No" --> G["_fit_numpy_ridge"]
end

    subgraph "SurrogateModel.predict_row()"
 
       H["Snapshot + Action"] --> I["_encode_features (fit=False)"]
I --> J["Model Backend"]
J --> K["Predicted TARGET_COLUMNS"]
end
```



Sources: [src/quarryflow/model.py:33-153](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L33-L153) [src/quarryflow/evaluation.py:30-55](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/evaluation.py#L30-L55)

* * *

### BootstrapSurrogateEnsemble

The `BootstrapSurrogateEnsemble` class wraps multiple `SurrogateModel` instances to provide a measure of epistemic uncertainty. This uncertainty is critical for the `HybridAdaptivePolicy` to decide when to trust a model versus when to apply a safety penalty or explore.

#### Training and Sampling

When `fit()` is called, the ensemble performs bootstrap sampling (sampling with replacement) on the input rows. It creates `n_models` (default: 3) and trains each one on a different bootstrap sample [src/quarryflow/model.py:164-180](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L164-L180)

#### Uncertainty Estimation

The core functionality of the ensemble is `predict_row_with_uncertainty`. It aggregates predictions from all internal models and calculates:

  * **Mean** : The average prediction across all models for each target column.
  * **Standard Deviation** : The disagreement between models, serving as the uncertainty score.



This allows the controller to penalize actions where the models disagree significantly, effectively implementing a "safety-first" approach [src/quarryflow/model.py:189-204](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L189-L204)

```mermaid
graph LR
    subgraph "Input Space"
        S["CrossingStateSnapshot"]
A["PolicyAction.name"]
end

    subgraph "BootstrapSurrogateEnsemble"
        S &
 A --> M1["SurrogateModel 1"]
S &
 A --> M2["SurrogateModel 2"]
S &
 A --> Mn["SurrogateModel N"]
M1 --> P1["Preds 1"]
M2 --> P2["Preds 2"]
Mn --> Pn["Preds N"]
P1 & P2 &
 Pn --> AGG["predict_row_with_uncertainty"]
end

    subgraph "Output Space"
 
       AGG --> MEAN["Mean Estimates"]
AGG --> STD["Standard Deviation (Uncertainty)"]
end
```


#### Ensemble Prediction Flow

The diagram below shows how the ensemble bridges the gap between raw simulation data and the uncertainty-aware policy.

**Ensemble Uncertainty Bridge**


Sources: [src/quarryflow/model.py:155-204](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L155-L204)

* * *

### Serialization and Persistence

Both classes support standard `save` and `load` methods using `pickle`.

  * **SurrogateModel** : Saves the backend type, feature column list, target column list, and the underlying model (either the sklearn object or the numpy coefficient matrix) [src/quarryflow/model.py:92-106](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L92-L106)
  * **BootstrapSurrogateEnsemble** : Saves the entire list of `SurrogateModel` instances, preserving the ensemble's ability to generate identical uncertainty estimates after being reloaded from disk [src/quarryflow/model.py:214-230](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L214-L230)



These artifacts are typically stored in `artifacts/models/surrogate_ensemble.pkl` and are consumed by the `HybridAdaptivePolicy` during initialization.

Sources: [src/quarryflow/model.py:92-121](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L92-L121) [src/quarryflow/model.py:206-230](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/src/quarryflow/model.py#L206-L230)
