The `Group `component gives access to the model CSI API Group Interface

## PyCSI Groups component

`classgroups.Groups(parent)`

Group component of the Model Class.

**Parameters:**
* **parent (Model)** – Instance of a PyCSI Model class.

add\_object\_from\_label(_label: [str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.12)")_, _story: [str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.12)")_, _group\_name: [str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.12)")_, _\*\*kwargs_)


**Parameters:**

*   **label** – Object’s label.
    
*   **story** – Object’s story.
    
*   **group\_name** – Name of the group to be modified.
    

**Keyword Arguments:**

*   **\*\*kwargs** – See .add\_object\_from\_name() for remaining keyword
    
*   **arguments.** –

add\_object\_from\_name(_unique\_name: [str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.12)")_, _object\_type: [str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.12)")_, _group\_name: [str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.12)")_, _replace\_group: [bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.12)") \= False_, _remove: [bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.12)") \= False_)

Adds objects to a group specifying its unique name and object type.

**Parameters:**

*   **unique\_name** – Object unique name in string format.
    
*   **object\_type** – Object type in string format.
    
*   **are** (_Accepted values_) –
    
*   **frame** (_\-_) –
    
*   **area** (_\-_) –
    
*   **joint** (_\-_) –
    
*   **link** (_\-_) –
    
*   **group\_name** – Name of the group to be modified.
    

**Keyword Arguments:**

*   **replace\_group** – If True, the specified objects will replace the group.
    
*   **False.** (_Defaults to_) –
    
*   **remove** – If True, objects will be removed from specified group.
    
*   **False.** –

add\_objects\_from\_clipboard\_labels(_group\_name: [str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.12)")_, _\*\*kwargs_)[](#groups.Groups.add_objects_from_clipboard_labels "Permalink to this definition")

> **Note**
> This function requires the user to copy into the clipboard a two-column dataset containing the following:
> *   label: Object label in string format.
> *   story: Object story in string format.
    

**Parameters:**

* **group\_name** – Name of the group to be modified.

**Keyword Arguments:**

*   **\*\*kwargs** – See .add\_object\_from\_name() for remaining keyword
    
*   **arguments.** –

add\_objects\_from\_clipboard\_names(_group\_name: [str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.12)")_, _wait\_for\_user: [bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.12)") \= False_, _\*\*kwargs_)

Add objects to a group specifying its unique name and object type.

> **Note**
> This function requires the user to copy into the clipboard a two-column dataset containing the following:
> *   unique\_name: Object unique name in string format
> *   object\_type: Object type in string format. See add\_object\_from\_name()
> for valid object types.

* Parameters:

*   **group\_name** – Name of the group to be modified.
    
*   **wait\_for\_user** – If True, the program will pause before executing
    
*   **the** (_the function to allow the user to copy into the clipboard_) –
    
*   **False.** (_dataset. Defaults to_) –
    

* Keyword Arguments:

*   **\*\*kwargs** – See .add\_object\_from\_name() for remaining keyword
    
*   **arguments.** –    