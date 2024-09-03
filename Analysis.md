# Analysis
The `Analysis` component gives access to the model CSI API Analyze Interface. The following are classes and functions available in the Analysis component.

## PyCSI Analysis component
The Analysis component gives access to the model CSI API Analyze Interface

`class analysis.Analysis(parent)`

Analysis interface of the Model object.

**Parameters:**

**parent** (Model) – Instance of a PyCSI Model class.# 

`delete_results(load_cases: list[str] | None = None)`

Deletes the results for the specified load cases.

**Parameters:**
* **load_cases** – List of load cases which results will be deleted.

* **provided** (If not) –

* **cases** (results will be deleted for all load) –

* **None.** (defined in the model. Defaults to) –

`run_analysis()→ None`

Runs the analysis for the model object

`set_load_cases_to_run(run: bool, load_cases: list[str] | None = None)`

Set the specified load cases to be run.

**Parameters:**
* **run** – If True, set the specified load cases to be Run, otherwise set

* **Run.** (to Not) –

* **load_cases** – List of load cases to be set. If not provided run flag

* **to** (will be set for all load cases defined in the model. Defaults) –

* **None.** –