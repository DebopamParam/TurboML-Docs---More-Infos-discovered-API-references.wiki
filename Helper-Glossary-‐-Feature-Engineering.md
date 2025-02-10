
# TurboML Feature Engineering Functions and Classes

This document provides a breakdown of feature engineering-related functions and classes from the TurboML documentation, including their definitions (implied or explicit) and usage contexts.

## 1. `FeatureEngineering` Class

The `FeatureEngineering` class (accessed via an `OnlineDataset` or `LocalDataset`'s `.feature_engineering` property) is the primary interface for defining and managing feature transformations.  It handles both SQL-based and aggregation-based features, as well as UDFs and UDAFs.

```python
# Implied Definition (accessed via OnlineDataset or LocalDataset)
class FeatureEngineering:
    def create_sql_features(self, sql_definition: str, new_feature_name: str):
        # Defines a new feature using a SQL expression.
        ...

    def create_aggregate_features(self, column_to_operate: str, column_to_group: str,
                                 operation: str, new_feature_name: str,
                                 timestamp_column: str, window_duration: int,
                                 window_unit: str):
        # Defines a new feature using time-windowed aggregation.
        ...

    def register_timestamp(self, column_name: str, format_type: str):
        # Registers a timestamp column for time-based operations.
        ...

    def get_local_features(self) -> pd.DataFrame:
        # Retrieves a DataFrame with locally computed feature values (for preview/debugging).
        ...

    def materialize_features(self, feature_names: list[str]):
        # Submits the specified features for continuous computation in the streaming pipeline.
        ...
    
    def get_materialized_features(self) -> pd.DataFrame:
        # Retrieves a DataFrame with the materialized feature values.
        ...

    def create_udf_features(self, new_feature_name: str, argument_names: list[str],
                            function_name: str, function_file_contents: str,
                            libraries: list[str] = None):
        # Defines a new feature using a Python User-Defined Function (UDF).
        ...

    def create_rich_udf_features(self, new_feature_name: str, argument_names: list[str],
                                 function_name: str, class_file_contents: str,
                                 libraries: list[str], class_name: str,
                                 dev_initializer_arguments: list[str],
                                 prod_initializer_arguments: list[str]):
        # Defines a new feature using a "rich" Python UDF (with external connections).
        ...

    def create_udaf_features(self, new_feature_name: str, column_to_operate: list[str],
                             function_name: str, return_type: str,
                             function_file_contents: str, column_to_group: list[str],
                             timestamp_column: str, window_duration: int,
                             window_unit: str):
        # Defines a new feature using a Python User-Defined Aggregate Function (UDAF).
        ...
    
    def create_ibis_features(self, table: ibis.Table):
        # Defines new features using Ibis expressions.
        ...

    def materialize_ibis_features(self):
        # Submits Ibis-defined features for continuous computation.
        ...

#Example Usage (accessing the class)
transactions.feature_engineering.create_sql_features(...)
```

*   **Context:**  The core class for all feature engineering operations.  Accessed through an `OnlineDataset` or `LocalDataset`.
*   **Documentation Links:**
    *   https://docs.turboml.com/quickstart/#feature-engineering
    *   https://docs.turboml.com/feature_engineering/udf/
    *   https://docs.turboml.com/feature_engineering/udaf/
    *   https://docs.turboml.com/feature_engineering/advanced/ibis_feature_engineering/
    *   https://docs.turboml.com/feature_engineering/advanced/ibis_quickstart/

Let's break down the methods of the `FeatureEngineering` class:

### 1.1. `create_sql_features(...)`

```python
#Example Usage
transactions.feature_engineering.create_sql_features(
    sql_definition='"transactionAmount" + "localHour"',
    new_feature_name="my_sql_feat",
)
```

*   **Description:** Defines a new feature using a SQL expression.  Column names within the SQL expression *must* be enclosed in double quotes.
*   **Parameters:**
    *   `sql_definition`: The SQL expression defining the feature.
    *   `new_feature_name`: The name of the new feature column.
*   **Context:** Used for creating features based on simple SQL transformations.
*   **Documentation Links:**
    *   https://docs.turboml.com/quickstart/#add-feature-definitions
    *   https://docs.turboml.com/intro/#sql-features

### 1.2. `create_aggregate_features(...)`

```python
#Example Usage
transactions.feature_engineering.create_aggregate_features(
    column_to_operate="transactionAmount",
    column_to_group="accountID",
    operation="SUM",
    new_feature_name="my_sum_feat",
    timestamp_column="timestamp",
    window_duration=24,
    window_unit="hours",
)
```

*   **Description:** Defines a new feature based on a time-windowed aggregation.  A `timestamp_column` must be registered first using `register_timestamp`.
*   **Parameters:**
    *   `column_to_operate`: The column on which to perform the aggregation.
    *   `column_to_group`: The column to group by.
    *   `operation`: The aggregation operation (e.g., "SUM", "AVG", "MIN", "MAX", "COUNT").
    *   `new_feature_name`: The name of the new feature column.
    *   `timestamp_column`: The name of the registered timestamp column.
    *   `window_duration`: The duration of the time window.
    *   `window_unit`: The unit of the time window (e.g., "hours", "days", "minutes").
*   **Context:** Used for creating features that aggregate values over time.
*   **Documentation Links:**
    *   https://docs.turboml.com/quickstart/#add-feature-definitions
    *   https://docs.turboml.com/intro/#aggregate-features

### 1.3. `register_timestamp(...)`

```python
#Example Usage
transactions.feature_engineering.register_timestamp(
    column_name="timestamp", format_type="epoch_seconds"
)
```

*   **Description:** Registers a column as the timestamp column for time-based operations (like aggregations).  The `format_type` must be one of the supported formats (see `tb.get_timestamp_formats()`).
*   **Parameters:**
    *   `column_name`: The name of the timestamp column.
    *   `format_type`:  The format of the timestamp (e.g., "epoch_seconds", "epoch_milliseconds", "iso8601").
*   **Context:**  A prerequisite for using `create_aggregate_features`.
*   **Documentation Links:**
    *   https://docs.turboml.com/quickstart/#add-feature-definitions
    *   https://docs.turboml.com/intro/#aggregate-features

### 1.4. `get_local_features()`

```python
#Example Usage
transactions.feature_engineering.get_local_features()
```

*   **Description:** Retrieves a Pandas DataFrame with the locally computed feature values.  This is primarily for previewing and debugging feature definitions *before* submitting them for streaming computation.  The returned DataFrame includes the original columns plus any newly defined features.
*   **Context:** Used during the feature development and experimentation phase.
*   **Documentation Links:**
    *   https://docs.turboml.com/quickstart/#add-feature-definitions

### 1.5. `materialize_features(...)`

```python
#Example Usage
transactions.feature_engineering.materialize_features(["my_sql_feat", "my_sum_feat"])
```

*   **Description:** Submits the specified features for continuous computation in the streaming pipeline.  Once materialized, these features will be continuously updated as new data arrives.
*   **Parameters:**
    *   `feature_names`: A list of the names of the features to materialize.
*   **Context:**  The crucial step that moves features from the development/testing phase to the live, streaming environment.
*   **Documentation Links:**
    *   https://docs.turboml.com/quickstart/#submit-feature-definitions
    
### 1.6. `get_materialized_features()`
```python
#Example Usage
materialized_features = transactions.feature_engineering.get_materialized_features()
materialized_features
```
*   **Description:** Retrieves a Pandas DataFrame with the materialized feature values.
*   **Context:**  Used for accessing the materialized features.
*   **Documentation Links:**
    *   https://docs.turboml.com/quickstart/#submit-feature-definitions

### 1.7. `create_udf_features(...)`

```python
#Example Usage
transactions.feature_engineering.create_udf_features(
    new_feature_name="sine_of_amount",
    argument_names=["transactionAmount"],
    function_name="myfunction",
    function_file_contents=myfunction_contents,
    libraries=["numpy"],
)
```

*   **Description:** Defines a new feature using a Python User-Defined Function (UDF).  The UDF is executed in a separate Python process.
*   **Parameters:**
    *   `new_feature_name`: The name of the new feature column.
    *   `argument_names`: A list of column names to be passed as arguments to the UDF.
    *   `function_name`: The name of the function within the `function_file_contents`.
    *   `function_file_contents`:  A string containing the Python code for the UDF.
    *   `libraries`: A list of required pip-installable libraries.
*   **Context:** Used for creating features with custom Python logic that cannot be expressed in SQL.
*   **Documentation Links:**
    *   https://docs.turboml.com/feature_engineering/udf/

### 1.8. `create_rich_udf_features(...)`

```python
#Example Usage
transactions.feature_engineering.create_rich_udf_features(
    new_feature_name="lookup_feature",
    argument_names=["index"],
    function_name="lookup",
    class_file_contents=my_rich_function_contents,
    libraries=["psycopg_pool", "psycopg[binary]", "psycopg2-binary"],
    class_name="PostgresLookup",
    dev_initializer_arguments=["reader", "NWDMCE5xdipIjRrp", "hh-pgsql-public.ebi.ac.uk", "5432", "pfmegrnargs"],
    prod_initializer_arguments=["reader", "NWDMCE5xdipIjRrp", "hh-pgsql-public.ebi.ac.uk", "5432", "pfmegrnargs"],
)
```

*   **Description:**  Defines a "rich" UDF, which is a Python class that can maintain state and interact with external resources (like databases).
*   **Parameters:**
    *   `new_feature_name`, `argument_names`, `function_name`, `libraries`:  Same as `create_udf_features`.
    *   `class_file_contents`: A string containing the Python code for the UDF class.  The class must inherit from `turboml.common.feature_engineering.TurboMLScalarFunction`.
    *   `class_name`: The name of the UDF class.
    *   `dev_initializer_arguments`: Arguments to the class constructor during development.
    *   `prod_initializer_arguments`: Arguments to the class constructor in production.
*   **Context:** Used for more complex UDFs that require external connections or state management.
*   **Documentation Links:**
     *   https://docs.turboml.com/feature_engineering/udf/

### 1.9. `create_udaf_features(...)`

```python
#Example Usage
transactions.feature_engineering.create_udaf_features(
    new_feature_name="weighted_avg",
    column_to_operate=["transactionAmount", "transactionTime"],
    function_name="weighted_avg",
    return_type="DOUBLE",
    function_file_contents=function_file_contents,
    column_to_group=["accountID"],
    timestamp_column="timestamp",
    window_duration=1,
    window_unit="hours",
)
```

*   **Description:** Defines a new feature using a Python User-Defined Aggregate Function (UDAF).  UDAFs allow for custom aggregation logic. The UDAF must implement specific methods (`create_state`, `accumulate`, `retract`, `merge_states`, `finish`).
*   **Parameters:**
    *   `new_feature_name`: The name of the new feature column.
    *   `column_to_operate`:  A list of columns to be passed as arguments to the UDAF.
    *   `function_name`: The name of the UDAF (used internally).
    *   `return_type`: The data type of the UDAF's output (e.g., "DOUBLE", "INT").
    *   `function_file_contents`: A string containing the Python code for the UDAF.
    *   `column_to_group`:  A list of columns to group by.
    *   `timestamp_column`: The name of the registered timestamp column.
    *   `window_duration`: The duration of the time window.
    *   `window_unit`: The unit of the time window.
*   **Context:** Used for creating custom aggregations that are not available with the standard `create_aggregate_features` method.
*   **Documentation Links:**
    *   https://docs.turboml.com/feature_engineering/udaf/

### 1.10. `create_ibis_features(...)`

```python
#Example Usage
transactions.feature_engineering.create_ibis_features(agged)
```

*   **Description:** Defines new features using Ibis expressions.  This allows for more complex stream processing logic than SQL or simple aggregations.
*   **Parameters:**
    *   `table`: An Ibis `Table` object representing the transformed data.
*   **Context:** Used for advanced feature engineering with Ibis.
*   **Documentation Links:**
    *   https://docs.turboml.com/feature_engineering/advanced/ibis_quickstart/

### 1.11. `materialize_ibis_features()`

```python
#Example Usage
transactions.feature_engineering.materialize_ibis_features()
```

*   **Description:** Submits Ibis-defined features for continuous computation. This is analogous to `materialize_features`, but for features defined using Ibis.
*   **Context:** Used within the Ibis feature engineering workflow.
*   **Documentation Links:**
    *   https://docs.turboml.com/feature_engineering/advanced/ibis_quickstart/

## 2. `IbisFeatureEngineering` Class

This class is used specifically for Ibis-based feature engineering.

```python
# Implied Definition
class IbisFeatureEngineering:
    def get_ibis_table(self, source_name: str) -> ibis.Table:
        # Retrieves an Ibis Table object for a registered data source.
        ...

    def get_model_inputs(self, source_name: str, numerical_fields: list[str] = None,
                         categorical_fields: list[str] = None,
                         textual_fields: list[str] = None,
                         imaginal_fields: list[str] = None,
                         time_field: str = None) -> ModelInput:
        # Prepares data for model input, similar to OnlineDataset.get_model_inputs.
        ...

    def materialize_features(self, table: ibis.Table, feature_group_name: str,
                             key_fields: list[str], backend: BackEnd,
                             source_name: str):
        # Materializes Ibis-defined features.
        ...

#Example Usage
fe = tb.IbisFeatureEngineering()
transactions = fe.get_ibis_table("transactions_stream")
```

* **Context:** Used for advanced feature engineering with Ibis, supporting complex stream processing logic.
* **Documentation Links:**
    *   https://docs.turboml.com/feature_engineering/advanced/ibis_feature_engineering/

### 2.1. `get_ibis_table(...)`

```python
#Example Usage
transactions = fe.get_ibis_table("transactions_stream")
```

*   **Description:** Retrieves an Ibis `Table` object for a registered data source.  This is the starting point for defining feature transformations using the Ibis API.
*   **Parameters:**
    *   `source_name`: The name of the registered data source (defined using `tb.register_source`).
*   **Context:**  The entry point for Ibis-based feature engineering.
*   **Documentation Links:**
    *   https://docs.turboml.com/feature_engineering/advanced/ibis_feature_engineering/

### 2.2. `get_model_inputs(...)`

```python
#Example Usage
numerical_fields = ["frequency_score"]
features = fe.get_model_inputs(
    "transactions_with_frequency_score", numerical_fields=numerical_fields
)
```

*   **Description:**  Similar to `OnlineDataset.get_model_inputs`, this method prepares data for model input, specifying field types.  It operates on Ibis-defined features.
*   **Parameters:**
    *   `source_name`: The name of the feature group.
    *   `numerical_fields`, `categorical_fields`, `textual_fields`, `imaginal_fields`, `time_field`: Lists of column names for each data type.
*   **Context:** Used for preparing Ibis-derived features for model training or deployment.
*   **Documentation Links:**
    *   https://docs.turboml.com/feature_engineering/advanced/ibis_feature_engineering/

### 2.3. `materialize_features(...)`

```python
#Example Usage
fe.materialize_features(
    transactions_with_frequency_score,
    "transactions_with_frequency_score",
    "transactionID",
    BackEnd.Flink,
    "transactions_stream",
)
```

*   **Description:** Materializes Ibis-defined features, making them available for continuous computation.  This is the Ibis equivalent of `FeatureEngineering.materialize_features`.
*   **Parameters:**
    *   `table`: The Ibis `Table` object representing the transformed data.
    *   `feature_group_name`:  A name for the group of features being materialized.
    *   `key_fields`:  The primary key column(s).
    *   `backend`: The backend to use for execution (e.g., `BackEnd.Flink`, `BackEnd.Risingwave`).
    *   `source_name`: The name of the input data source.
*   **Context:**  The core function for deploying Ibis-based feature pipelines.
*   **Documentation Links:**
    *   https://docs.turboml.com/feature_engineering/advanced/ibis_feature_engineering/

## 3. Helper Functions and Classes (Related to Feature Engineering)

*   **`tb.get_timestamp_formats()`:** (Same as in dataset section - no changes needed)
*   **`@ibis.udf.scalar.python()`:** (Decorator)

    ```python
    # From Ibis Feature Engineering
    @ibis.udf.scalar.python()
    def add_one(x: float) -> float:
        return x + 1
    ```

    *   **Description:**  A decorator used to define Ibis scalar User-Defined Functions (UDFs).  These UDFs can be used within Ibis expressions.
    *   **Context:** Used within the Ibis feature engineering workflow.
    *   **Documentation Links:**
        *   https://docs.turboml.com/feature_engineering/advanced/ibis_quickstart/
        *   https://docs.turboml.com/feature_engineering/advanced/ibis_feature_engineering/

* **`ModelMetricAggregateFunction`**
    ```python
    #Example Usage
    class FocalLoss(ModelMetricAggregateFunction):
        def __init__(self):
            super().__init__()

        def create_state(self):
            """
            Initialize the aggregation state.
            Returns:
                Any: A serializable object representing the initial state of the metric.
                This can be a tuple, dictionary, or any other serializable data structure.
                Note:
                    - The serialized size of the state should be less than 8MB to ensure
                      compatibility with distributed systems and to avoid exceeding storage
                      or transmission limits.
                    - Ensure the state is lightweight and efficiently encodable for optimal
                      performance.
            """
            return (0.0, 0)

        def _compute_focal_loss(self, prediction, label, gamma=2.0, alpha=0.25):
            if prediction is None or label is None:
                return None
            pt = prediction if label == 1 else 1 - prediction
            pt = max(min(pt, 1 - 1e-6), 1e-6)
            return -alpha * ((1 - pt) ** gamma) * math.log(pt)

        def accumulate(self, state, prediction, label):
            """
            Update the state with a new prediction-target pair.
            Args:
                state (Any): The current aggregation state.
                prediction (float): Predicted value.
                label (float): Ground truth.
            Returns:
                Any: The updated aggregation state, maintaining the same format and requirements as `create_state`.
            """
            loss_sum, weight_sum = state
            focal_loss = self._compute_focal_loss(prediction, label)
            if focal_loss is None:
                return state
            return loss_sum + focal_loss, weight_sum + 1

        def finish(self, state):
            """
            Compute the final metric value.
            Args:
                state (Any): Final state.
            Returns:
                float: The result.
            """
            loss_sum, weight_sum = state
            return 0 if weight_sum == 0 else loss_sum / weight_sum

        def merge_states(self, state1, state2):
            """
            Merge two states (for distributed computations).
            Args:
                state1 (Any): The first aggregation state.
                state2 (Any): The second aggregation state.

            Returns:
                tuple: Merged state, maintaining the same format and requirements as `create_state`.
            """
            loss_sum1, weight_sum1 = state1
            loss_sum2, weight_sum2 = state2
            return loss_sum1 + loss_sum2, weight_sum1 + weight_sum2
    ```
 *   **Description:** Metric aggregate functions are used to add and compute any custom metric over model predictions and labels.
    *   **Context:** Used within the custom model metric.
    *   **Documentation Links:**
        *   https://docs.turboml.com/post_deployment_ml/custom_metric/

