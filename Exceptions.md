The following `exceptions` are used to indicate errors and warnings raised while connecting or requesting data to the CSI API.

## PyCSI custom exceptions classes

`exception exceptions.APIBadRequest(message: str, error_code: int)`

API Request Error

This exception is raised when the request to the CSI API does not return any data.

**Parameters:**
* **message** (message -- Error) –
* **request** (error_code -- The integer error code from the CSI API) –

**Raises:**
**Exception APIBadRequest –**

`exception exceptions.APIConnectionError(message: str)`

API Connection Error.

This exception is raised when an error occurs while connecting to a model.

**Parameters:**
* **message** (message -- Error) –

**Raises:**
* **Exception** APIConnectionError –