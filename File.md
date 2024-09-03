The `File` component gives access to the model CSI API Analyze Interface. The following are classes and functions available in the `File` component.

## PyCSI File component
The File component gives access to the model CSI API File Interface

`classfile.File(parent)`

File component class of the model object.

**Parameters:**

**model_object (Model)** – Instance of a PyCSI Model class.

`new_model()`

Initialize a new model on the active api object

`open_file(file:Path | str) → None`

Opens an existing model file.

**Parameters:**

**file_name** – The path of the model file to be opened.

`save(file_name: str| None = None, path:Path | str | None = None → None)`
Saves the model with the specified path and file name.

**Parameters:**
* **file_name** – New name to save the model. If not provided, the model

* **saved** (is saved using the current name. If the file has not been) –

* **raised.** (previously and file_name is omitted an error will be) –

* **None.** (to) –

* **path** – The full path to where the model will be saved. If not

* **provided** –

* **Defaults** (the model is saved in the current location.) –

* **None.** –