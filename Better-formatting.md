# File

> The `File` component gives access to the model CSI API Analyze Interface The following are classes and functions available in the `File` component.

## PyCSI File component 

The File component gives access to the model CSI API File Interface

Parameters: 
* **file_name** – New name to save the model. If not provided, the model
* **saved** (is saved using the current name. If the file has not been) –
* **raised.** (previously and file_name is omitted an error will be) –
* **None.** (to) –
* **path** – The full path to where the model will be saved. If not
* provided –
* **Defaults** (the model is saved in the current location.) –
* **None.** –

```
{
# Python packages imports
import os
import sys

try:
    # PyCSI import
    import pyCSI

except ImportError:
    ###################################################################
    # The following lines are only necessary for these tutorials
    from pathlib import Path
    pyCSI_dir = str(Path(os.getcwd()).parents[2])
    os.chdir(pyCSI_dir)
    import pyCSI
    ###################################################################

}
```