# `OnlineLabels` Class Overview

- **Purpose:**  
  - Encapsulates label data for TurboML, including a Pandas DataFrame, a primary key column, and a label column.
  - Validates data using Pydantic to ensure consistency and integrity.
  - Designed for online (streaming/continuous) labeling within the TurboML platform.

- **Class Hierarchy:**  
  - Inherits from `LocalLabels`, which likely provides base label-handling functionality.
  - Inherits from `pydantic.main.BaseModel`, leveraging Pydantic's data validation, type conversion, serialization, and immutability.

---

### Initialization

```python
def __init__(self, /, *, dataframe: pandas.core.frame.DataFrame, key_field: str, label_field: str, dataset_id: str) -> None:
```

- **Parameters:**
  - `dataframe`: A Pandas DataFrame containing the label data. Must include columns for both `key_field` and `label_field`.
  - `key_field`: The DataFrame column name that serves as a unique identifier (validated as a valid Python identifier).
  - `label_field`: The DataFrame column name containing the label values (validated as a valid Python identifier).
  - `dataset_id`: A unique alphanumeric identifier (including `-` and `_`) for the associated dataset.
- **Usage Note:** All parameters must be passed as keyword arguments.

---

### Pydantic Integration

- **Validation:** Automatically checks that:
  - `dataframe` is a valid Pandas DataFrame.
  - `key_field`, `label_field`, and `dataset_id` meet the required string constraints.
- **Type Conversion:** Converts input data to the specified types when possible.
- **Error Handling:** Raises a `ValidationError` if any validations fail.
- **Serialization:** Supports converting instances to dictionaries (`model_dump()`) and JSON (`model_dump_json()`).

---

### Inherited Methods

- **From `LocalLabels`:**
  - `validate_and_select_label_field(self)`: Ensures the `label_field` exists in the DataFrame and meets additional criteria.
  
- **From `pydantic.main.BaseModel`:**
  - `model_copy(update: Mapping[str, Any] | None = None, deep: bool = False) -> Self`
  - `model_dump() -> dict[str, Any]`
  - `model_dump_json() -> str`
  - `model_validate(obj: Any, ...) -> Self`
  - `model_validate_json(json_data: str | bytes | bytearray, ...) -> Self`
  - `model_fields_set`: A property listing fields explicitly set during instantiation.

---

### Model Configuration

- **Configuration Setting:**  
  ```python
  model_config = {'arbitrary_types_allowed': True}
  ```  
  This allows Pydantic to accept arbitrary types (like Pandas DataFrames) as field values.

---

### Usage Example

```python
import pandas as pd
import turboml as tb

# Create a DataFrame with label data
data = {
    'transactionID': [1, 2, 3],
    'is_fraud': [0, 1, 0]
}
labels_df = pd.DataFrame(data)

# Create an OnlineLabels object via OnlineDataset.from_pd (handles dataset upload and validation)
labels = tb.OnlineDataset.from_pd(
    id="my_labels",
    df=labels_df,
    key_field="transactionID",
    load_if_exists=True,
)

# Retrieve the model-compatible label object
label = labels.get_model_labels(label_field="is_fraud")

# Access validated attributes
print(label.dataframe)
print(label.key_field)
print(label.label_field)
print(label.dataset_id)

# Serialize to a dictionary
labels_dict = label.model_dump()
print(labels_dict)

# To create an instance from a dictionary (validation occurs)
# labels2 = OnlineLabels.model_validate(labels_dict)  # Direct instantiation is not typical
```

---

### Key Notes

1. **Integration with TurboML:**  
   - The `OnlineLabels` class defines the structure and validation for label data. However, interaction with TurboML (uploading data, dataset creation) is handled by `OnlineDataset`.
   - Use `OnlineDataset.from_pd` to upload and manage your data. Retrieve labels with `get_model_labels` for model deployment.

2. **Direct Instantiation:**  
   - Do not instantiate `OnlineLabels` directly using `__init__` or `model_validate`; rely on `OnlineDataset` to manage this process.

This documentation succinctly covers the purpose, structure, validation, and usage of the `OnlineLabels` class within the TurboML framework.