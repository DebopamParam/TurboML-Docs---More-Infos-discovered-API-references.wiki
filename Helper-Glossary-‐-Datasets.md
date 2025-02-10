# TurboML Dataset-Related Functions and Classes

This document provides a breakdown of dataset-related functions and classes from the TurboML documentation, including their definitions (implied or explicit) and usage contexts.

## 1. `turboml.datasets` Module (Pre-built Datasets)

This module provides convenient access to pre-loaded datasets for quick experimentation and demonstrations.

*   ### 1.1 **`FraudDetectionDatasetFeatures()`**

    ```python
    # Implied Definition (from Quickstart and other examples)
    class FraudDetectionDatasetFeatures:
        def __init__(self):
            # Likely loads data from a predefined source (e.g., CSV file)
            self.df = ...  # Pandas DataFrame

        def to_online(self, id: str, load_if_exists: bool = False) -> tb.OnlineDataset:
           # Converts to OnlineDataset
           ...
        
        def __getitem__(self, item):
            #Allows slicing of the dataset
            ...

    #Example Usage
    transactions = tb.datasets.FraudDetectionDatasetFeatures()
    transactions_df = tb.datasets.FraudDetectionDatasetFeatures().df
    transactions_100k = transactions[:100000]
    ```

    *   **Description:** Provides access to a pre-loaded fraud detection dataset (features). Returns an object that likely contains a Pandas DataFrame (`df` attribute). Supports slicing (`[:100000]`) and conversion to an `OnlineDataset`.
    *   **Context:** Used extensively in examples for quick demonstrations.
    *   **Documentation Links:**
        *   https://docs.turboml.com/quickstart/#inspecting-data
        *   https://docs.turboml.com/pre_deployment_ml/hyperparameter_tuning/

*   ### 1.2 **`FraudDetectionDatasetLabels()`**

    ```python
    # Implied Definition (similar to FraudDetectionDatasetFeatures)
    class FraudDetectionDatasetLabels:
        def __init__(self):
            self.df = ...  # Pandas DataFrame

        def to_online(self, id: str, load_if_exists: bool = False) -> tb.OnlineDataset:
            # Converts to OnlineDataset
            ...
        
        def __getitem__(self, item):
            #Allows slicing of the dataset
            ...

    #Example Usage
    labels = tb.datasets.FraudDetectionDatasetLabels()
    labels_df = tb.datasets.FraudDetectionDatasetLabels().df
    labels_100k = labels[:100000]
    ```

    *   **Description:** Provides access to the labels corresponding to the `FraudDetectionDatasetFeatures` dataset. Similar structure and methods.
    *   **Context:** Used in conjunction with `FraudDetectionDatasetFeatures`.
    *   **Documentation Links:**
        *   https://docs.turboml.com/quickstart/#inspecting-data
        *   https://docs.turboml.com/pre_deployment_ml/hyperparameter_tuning/

*   ### 1.3 **`CreditCardsDatasetFeatures()`**

    ```python
    # Implied Definition
    class CreditCardsDatasetFeatures:
        def __init__(self):
            self.df = ...  # Pandas DataFrame
        
        def to_online(self, id: str, load_if_exists: bool = False) -> tb.OnlineDataset:
            # Converts to OnlineDataset
            ...

    #Example Usage
    features = tb.datasets.CreditCardsDatasetFeatures()
    ```

    *   **Description:** Provides access to a credit card dataset's features, likely from the `river` library (mentioned in the "Native Python Models" notebook).
    *   **Context:** Used in the "Native Python Models" example.
    *   **Documentation Links:**
        *   https://docs.turboml.com/wyo_models/native_python_model/

*   ### 1.4 **`CreditCardsDatasetLabels()`**

    ```python
    # Implied Definition
    class CreditCardsDatasetLabels:
        def __init__(self):
            self.df = ...  # Pandas DataFrame

        def to_online(self, id: str, load_if_exists: bool = False) -> tb.OnlineDataset:
            # Converts to OnlineDataset
            ...

    #Example Usage
    labels = tb.datasets.CreditCardsDatasetLabels()
    ```

    *   **Description:** Provides access to the labels corresponding to the `CreditCardsDatasetFeatures` dataset.
    *   **Context:** Used in the "Native Python Models" example.
    *   **Documentation Links:**
        *   https://docs.turboml.com/wyo_models/native_python_model/
   *  ### 1.5 **`PandasHelpers.normalize_df()`**
        ```python
        # Implied Definition
        class PandasHelpers:
            def normalize_df(df: pd.DataFrame) -> pd.DataFrame:
                #Replace any nan's with 0-values for the corresponding type
                ...
        #Example Usage
        sub_transactions_df = tb.datasets.PandasHelpers.normalize_df(sub_transactions_df)
        ```
       *   **Description:** Provided to normalize the dataframe and replace any nan's with 0-values for the corresponding type.
       *   **Context:** Used in the "Stream Dataset to Deployed Models" example.
       * **Documentation Links:**
            *   https://docs.turboml.com/general_examples/stream_dataset_online/

## 2. `OnlineDataset` Class (For Streaming Data)

The `OnlineDataset` class is central to TurboML's streaming data capabilities.

*   ### 2.1 **`OnlineDataset.from_pd(...)`**

    ```python
    # From Quickstart
    class OnlineDataset:
        @staticmethod
        def from_pd(id: str, df: pd.DataFrame, key_field: str, load_if_exists: bool = False) -> "OnlineDataset":
            # Creates an OnlineDataset from a Pandas DataFrame.
            ...
            # return OnlineDataset
    
    #Example Usage
    transactions = tb.OnlineDataset.from_pd(
        id="qs_transactions",
        df=transactions_df,
        key_field="transactionID",
        load_if_exists=True,
    )
    ```

    *   **Description:** Creates an `OnlineDataset` instance from a Pandas DataFrame. This is the primary way to ingest data into TurboML for streaming processing.
    *   **Parameters:**
        *   `id`: A unique identifier for the dataset.
        *   `df`: The Pandas DataFrame.
        *   `key_field`: The name of the column that serves as the primary key.
        *   `load_if_exists`: If True, attempts to load an existing dataset with the given `id`.
    *   **Context:** Fundamental for setting up streaming data pipelines.
    *   **Documentation Links:**
        *   https://docs.turboml.com/quickstart/#data-ingestion

*   ### 2.2 **`OnlineDataset.from_local_dataset(...)`**

    ```python
    # From Native Python Models notebook
    class OnlineDataset:
        @staticmethod
        def from_local_dataset(local_dataset, dataset_name: str, load_if_exists: bool = False) -> "OnlineDataset":
            # Creates an OnlineDataset from a LocalDataset
            ...
    #Example Usage
    features = tb.OnlineDataset.from_local_dataset(
        features, "cc_features", load_if_exists=True
    )
    ```

    *   **Description:** Creates an `OnlineDataset` from a `LocalDataset` instance.
    *   **Parameters:**
        *   `local_dataset`: The `LocalDataset` instance.
        *   `dataset_name`: The name for the new `OnlineDataset`.
        *   `load_if_exists`: If True, attempts to load an existing dataset.
    *   **Context:** Used for transitioning from local experimentation to a streaming setup.
    *   **Documentation Links:**
        *   https://docs.turboml.com/wyo_models/native_python_model/

*   ### 2.3 **`get_model_inputs(...)`**

    ```python
    # Implied Definition (consistent across LocalDataset and OnlineDataset)
    class OnlineDataset: #Also present in LocalDataset
        def get_model_inputs(self, numerical_fields: list[str] = None, categorical_fields: list[str] = None,
                             textual_fields: list[str] = None, imaginal_fields: list[str] = None,
                             time_field: str = None) -> ModelInput:
            # Prepares data for model input, specifying field types.
            ...
    #Example Usage
    features = transactions.get_model_inputs(numerical_fields=numerical_fields)
    ```

    *   **Description:** Configures how the dataset's columns should be treated by a machine learning model (numerical, categorical, etc.). Returns a `ModelInput` object (likely an internal TurboML class).
    *   **Parameters:** Lists of column names for each data type.
    *   **Context:** Essential for preparing data before model training or deployment.
    *   **Documentation Links:**
        *   https://docs.turboml.com/quickstart/#run-streaming-ml-jobs

*   ### 2.4 **`get_model_labels(...)`**

    ```python
    # Implied Definition (consistent across LocalDataset and OnlineDataset)
    class OnlineDataset: #Also present in LocalDataset
        def get_model_labels(self, label_field: str) -> ModelLabel:
            # Specifies the column to be used as the target variable.
            ...
    #Example Usage
    label = labels.get_model_labels(label_field="is_fraud")
    ```

    *   **Description:** Designates the column to be used as the label (target variable) for supervised learning. Returns a `ModelLabel` object.
    *   **Parameters:**
        *   `label_field`: The name of the label column.
    *   **Context:** Required for supervised learning tasks.
    *   **Documentation Links:**
        *   https://docs.turboml.com/quickstart/#run-streaming-ml-jobs

*   ### 2.5 **`add_pd(...)`**

    ```python
    # Implied Definition
    class OnlineDataset:
        def add_pd(self, df: pd.DataFrame):
            # Uploads a Pandas DataFrame to the registered dataset.
            ...
    #Example Usage
    transactions.add_pd(input_stream)
    ```

    *   **Description:** Uploads data from a Pandas DataFrame to the online dataset.  This method internally uploads the data using the Arrow Flight Protocol over gRPC.
    *   **Parameters:**
        *   `df`: The Pandas DataFrame to upload.
    *   **Context:** Used for pushing new data into a streaming pipeline.
    *   **Documentation Links:**
        *   https://docs.turboml.com/general_examples/stream_dataset_online/

*   ### 2.6 **`sync_features()`**

    ```python
    # Implied Definition
    class OnlineDataset:
        def sync_features(self):
            # Sync the materialized streaming features to the OnlineDataset object.
            ...
    #Example Usage
    transactions.sync_features()
    ```

    *   **Description:** Synchronizes the materialized streaming features to the `OnlineDataset` object.
    *   **Context:** Used for getting the updated features.
    *   **Documentation Links:**
        *   https://docs.turboml.com/general_examples/stream_dataset_online/

*   ### 2.7 **`feature_engineering`**

    ```python
    # Implied Definition
    class OnlineDataset:
        @property
        def feature_engineering(self) -> FeatureEngineering:
            # Provides access to feature engineering capabilities.
            ...
    #Example Usage
    transactions.feature_engineering.create_sql_features(
        sql_definition='"transactionAmount" + "localHour"',
        new_feature_name="my_sql_feat",
    )
    ```

    *   **Description:** Returns a `FeatureEngineering` object, which is used to define and manage feature transformations.
    *   **Context:** Central to the feature engineering process.
    *   **Documentation Links:**
        *   https://docs.turboml.com/quickstart/#feature-engineering
*   ### 2.8 **`preview_df`**
    ```python
    # Implied Definition
    class OnlineDataset:
        @property
        def preview_df(self) -> pd.DataFrame:
            # Returns a Pandas DataFrame for previewing the dataset.
            ...
    #Example Usage
    labels_df = labels.preview_df
    ```
    *   **Description:** Returns a Pandas DataFrame for previewing the dataset.
    *   **Context:**  Used for inspecting the dataset.
    * **Documentation Links:**
        *   https://docs.turboml.com/wyo_models/pysad_example/

*   ### 2.9 **`input_df`**
    ```python
    # Implied Definition
    class OnlineDataset:
        @property
        def input_df(self) -> pd.DataFrame:
            # Returns a Pandas DataFrame for the input dataset.
            ...
    #Example Usage
    labels_test_list = labels_test.input_df["labels"].to_list()
    ```
    *   **Description:** Returns a Pandas DataFrame for the input dataset.
    *   **Context:**  Used for accessing the input dataframe.
    * **Documentation Links:**
        *   https://docs.turboml.com/non_numeric_inputs/image_input/

*   ### 2.10 **`to_ibis()`**
    ```python
    # Implied Definition
    class OnlineDataset:
        def to_ibis(self) -> ibis.Table:
            # Returns an Ibis Table for the dataset.
            ...
    #Example Usage
    table = transactions.to_ibis()
    ```
    *   **Description:** Returns an Ibis Table for the dataset.
    *   **Context:**  Used for Ibis based feature engineering.
    * **Documentation Links:**
        *   https://docs.turboml.com/feature_engineering/advanced/ibis_quickstart/

*   ### 2.11 **`protobuf_cls`**
    ```python
    # Implied Definition
    class OnlineDataset:
        @property
        def protobuf_cls(self):
            # Returns a protobuf class for the dataset.
            ...
    #Example Usage
    input_proto_gen_func = partial(
        create_protobuf_from_row_tuple,
        fields=sub_transactions_df.columns.tolist(),
        proto_cls=transactions.protobuf_cls,
        prefix=struct.pack("!xIx", transactions.registered_schema.id),
    )
    ```
    *   **Description:** Returns a protobuf class for the dataset.
    *   **Context:**  Used for gRPC API.
    * **Documentation Links:**
        *   https://docs.turboml.com/general_examples/stream_dataset_online/

*   ### 2.12 **`registered_schema`**
    ```python
    # Implied Definition
    class OnlineDataset:
        @property
        def registered_schema(self):
            # Returns a registered schema for the dataset.
            ...
    #Example Usage
    input_proto_gen_func = partial(
        create_protobuf_from_row_tuple,
        fields=sub_transactions_df.columns.tolist(),
        proto_cls=transactions.protobuf_cls,
        prefix=struct.pack("!xIx", transactions.registered_schema.id),
    )
    ```
    *   **Description:** Returns registered schema for the dataset.
    *   **Context:**  Used for gRPC API.
    * **Documentation Links:**
        *   https://docs.turboml.com/general_examples/stream_dataset_online/

## 3. `LocalDataset` Class (For Local/Batch Data)

The `LocalDataset` class is used for working with data locally, typically in batch mode.

*   ### 3.1 **`LocalDataset.from_pd(...)`**

    ```python
    # From Image Processing notebook
    class LocalDataset:
        @staticmethod
        def from_pd(df: pd.DataFrame, key_field: str) -> "LocalDataset":
            # Creates a LocalDataset from a Pandas DataFrame.
            ...
    #Example Usage
    images_train = tb.LocalDataset.from_pd(df=image_df_train, key_field="index")
    ```

    *   **Description:** Creates a `LocalDataset` instance from a Pandas DataFrame. Used for local experimentation and batch processing.
    *   **Parameters:**
        *   `df`: The Pandas DataFrame.
        *   `key_field`: The primary key column.
    *   **Context:** Useful for working with data before pushing it to the streaming platform.
    *   **Documentation Links:**
        *   https://docs.turboml.com/llms/image_embeddings/

*   ### 3.2 **`get_model_inputs(...)`** (Same as `OnlineDataset`)
*   ### 3.3 **`get_model_labels(...)`** (Same as `OnlineDataset`)

*   ### 3.4 **`to_online(...)`**

    ```python
    # Implied Definition
    class LocalDataset:
        def to_online(self, id: str, load_if_exists: bool = False) -> OnlineDataset:
            # Converts the LocalDataset to an OnlineDataset.
            ...
    #Example Usage
    transactions = tb.datasets.FraudDetectionDatasetFeatures().to_online(
        id="transactions", load_if_exists=True
    )
    ```

    *   **Description:** Converts a `LocalDataset` to an `OnlineDataset`, effectively uploading the data to the TurboML platform.
    *   **Parameters:**
        *   `id`: The unique identifier for the new `OnlineDataset`.
        *   `load_if_exists`: Whether to try loading an existing dataset.
    *   **Context:** The bridge between local development and streaming deployment.
    *   **Documentation Links:**
        *   https://docs.turboml.com/non_numeric_inputs/string_encoding/

*   ### 3.5 **`dataframe`**
    ```python
    # Implied Definition
    class LocalDataset:
        @property
        def dataframe(self) -> pd.DataFrame:
            # Returns a Pandas DataFrame for the dataset.
            ...
    #Example Usage
    roc_auc = metrics.roc_auc_score(
        test_label_data.dataframe["is_fraud"],
        predictions["score"],
    )
    ```
    *   **Description:** Returns a Pandas DataFrame for the dataset.
    *   **Context:**  Used for accessing the dataframe.
    * **Documentation Links:**
        *   https://docs.turboml.com/general_examples/local_model/

## 4. Helper Functions

These functions provide utility for interacting with datasets and TurboML's features.

*   ### 4.1 **`tb.get_features(...)`**

    ```python
    # From Quickstart
    def get_features(dataset_id: str) -> pd.DataFrame:
        # Retrieves features for a given dataset ID.
        ...
    #Example Usage
    tb.get_features(dataset_id=input_dataset_id)
    ```

    *   **Description:** Fetches a snapshot of the data from a registered dataset (likely an `OnlineDataset`). Returns a Pandas DataFrame.
    *   **Parameters:**
        *   `dataset_id`: The ID of the dataset.
    *   **Context:** Used for inspecting data and potentially for batch feature retrieval.  Important note from the docs: "This size of the dataset returned by this function can change on each invocation. Also, the dataset is not guaranteed to be in the same order."
    *   **Documentation Links:**
        *   https://docs.turboml.com/quickstart/#fetch-data

*   ### 4.2 **`tb.get_timestamp_formats()`**

    ```python
    # From Quickstart
    def get_timestamp_formats() -> list[str]:
        # Returns a list of supported timestamp formats.
        ...
    #Example Usage
    tb.get_timestamp_formats()
    ```

    *   **Description:** Returns a list of strings representing the supported timestamp formats for use with `register_timestamp`.
    *   **Context:** Used when setting up time-windowed aggregations.
    *   **Documentation Links:**
        *   https://docs.turboml.com/quickstart/#add-feature-definitions

*   ### 4.3 **`tb.retrieve_features(...)`**

    ```python
    # From Introduction
    def retrieve_features(dataset_id: str, query_df: pd.DataFrame) -> pd.DataFrame:
        # Retrieves feature values for ad-hoc queries.
        ...
    #Example Usage
    features = tb.retrieve_features("transactions", query_df)
    ```

    *   **Description:** Retrieves computed feature values for a given DataFrame. This is for ad-hoc queries, *not* for the streaming pipeline.
    *   **Parameters:**
        *   `dataset_id`: The ID of the dataset where the features are defined.
        *   `query_df`: A DataFrame containing the input data for which to retrieve features.
    *   **Context:** Useful for offline analysis or batch scoring.
    *   **Documentation Links:**
        *   https://docs.turboml.com/intro/#feature-retrieval

*   ### 4.4 **`tb.datasets.PandasHelpers.normalize_df(...)`**

    ```python
    # From Stream Dataset to Deployed Models
    class PandasHelpers:
        @staticmethod
        def normalize_df(df: pd.DataFrame) -> pd.DataFrame:
            # Normalizes a Pandas DataFrame, replacing NaN values with 0.
            ...
    #Example Usage
    sub_transactions_df = tb.datasets.PandasHelpers.normalize_df(sub_transactions_df)
    ```

    *   **Description:** A helper function to normalize a Pandas DataFrame by replacing any `NaN` values with 0, using appropriate data types.
    *   **Parameters:**
        *   `df`: The Pandas DataFrame to normalize.
    *   **Context:** Useful for data cleaning before ingestion.
    *   **Documentation Links:**
        *   https://docs.turboml.com/general_examples/stream_dataset_online/

## 5. `DataSource` Class (For Ibis Feature Engineering)

The `DataSource` class and related functions are used for advanced feature engineering with Ibis.

*   ### 5.1 **`tb.register_source(...)`**

    ```python
    # From Ibis Feature Engineering
    def register_source(source: DataSource):
        # Registers a data source configuration.
        ...
    #Example Usage
    tb.register_source(ds1)
    ```

    *   **Description:** Registers a data source configuration with TurboML, making it available for Ibis-based feature engineering.
    *   **Parameters:**
        *   `source`: A `DataSource` object defining the source details.
    *   **Context:** Used within the advanced Ibis feature engineering workflow.
    *   **Documentation Links:**
        *   https://docs.turboml.com/feature_engineering/advanced/ibis_feature_engineering/

*   ### 5.2 **`DataSource(...)`**

    ```python
    # From Ibis Feature Engineering
    class DataSource:
        def __init__(self, name: str, key_fields: list[str], delivery_mode: DataDeliveryMode,
                     file_source: FileSource = None, watermark: Watermark = None):
            # Defines a data source for feature engineering.
            ...
    #Example Usage
    ds1 = DataSource(
        name="transactions_stream",
        key_fields=["transactionID"],
        delivery_mode=DataDeliveryMode.DYNAMIC,
        file_source=FileSource(
            path="transactions",
            format=FileSource.Format.PARQUET,
            s3_config=S3Config(
                bucket="ibis-demo",
                region="us-east-1",
                access_key_id="Q3AM3UQ867SPQQA43P2F",
                secret_access_key="zuf+tfteSlswRu7BJ86wekitnifILbZam1KYY3TG",
                endpoint="https://play.min.io",
            ),
        ),
        watermark=watermark,
    )
    ```

    *   **Description:** Defines a data source configuration, including details like source type (file, Kafka, etc.), key fields, delivery mode (dynamic or static), and optional watermarking for time-based processing.
    *   **Parameters:** See the Ibis Feature Engineering notebook for details on the various nested classes (`FileSource`, `S3Config`, `Watermark`, `TimestampFormatConfig`, `DataDeliveryMode`).
    *   **Context:** Core component of the Ibis-based feature engineering setup.
    *   **Documentation Links:**
        *   https://docs.turboml.com/feature_engineering/advanced/ibis_feature_engineering/

*   ### 5.3 **`tb.IbisFeatureEngineering.get_ibis_table(...)`**

    ```python
    # From Ibis Feature Engineering
    class IbisFeatureEngineering:
        def get_ibis_table(self, source_name: str) -> ibis.Table:
            # Retrieves an Ibis Table object for a registered data source.
            ...
    #Example Usage
    transactions = fe.get_ibis_table("transactions_stream")
    ```

    *   **Description:** Retrieves an Ibis `Table` object representing a registered data source. This allows you to use the Ibis API for defining feature transformations.
    *   **Parameters:**
        *   `source_name`: The name of the registered data source.
    *   **Context:** The starting point for building Ibis expressions for feature engineering.
    *   **Documentation Links:**
        *   https://docs.turboml.com/feature_engineering/advanced/ibis_feature_engineering/
