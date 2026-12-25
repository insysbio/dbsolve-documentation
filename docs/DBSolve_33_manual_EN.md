---
title: DBSolve Optimum Practical Guide
layout: default
permalink: /DBSolve_33_manual_EN_draft.html
---

# DBSolve Optimum Practical Guide

Institute for Systems Biology Moscow

DBSolve Optimum r.33

2014

<a id="brief-description-of-dbsolve-optimum-graphical-user-interface"></a>

## 1 Brief description of DBSolve Optimum Graphical User Interface

<a id="main-window"></a>

### 1.1 Main window

Main window of DBSolve Optimum GUI includes key control elements: main menu bar, tabs of the main window, active “buttons” to open windows with model code and other supporting info. Both buttons to start simulations in various modes of DBSolve operation (“Run” buttons) and control elements for configuring simulations are grouped into corresponding tabs of the main window.

![DBSolve Optimum main window](img/figures/figure-004-annotated.png)

<a id="edit-and-view-window"></a>

### 1.2 Edit and View window

Tabs of the “**Edit and View**” window are designed to display the simulation as well as to display/edit stoichiometry matrix of the model. Tabs of the “**Edit and View”** window correspond to the tabs of the “**Main**” window. For example, “**ODE**” tab allows visualization of the varios time-course series that result from solving the corresponding ODE system. “**Metabolic Network**” tab displays stoichiometry matrix of the ODE system.

![Edit and View window](img/figures/figure-005-01.png)

<a id="rhs-and-initial-values-windows"></a>

### 1.3 RHS and Initial values windows

“**RHS**” (Right Hand Side) window represents a text box for displaying and editing the expressions for RHS of the ODE system and explicit functions of the model. To open “**RHS**” window, click the “**RHS**” button of the main window.

“**Initial values**” window contains a text box for displaying and editing the initial values and parameters of the model. To open “**Initial values**” window, click the “**Initial values**” button of the main window.

To facilitate the navigation through the text boxes of “**RHS**” and “**Initial values**”, click the button designed ![Navigation panel button](img/figures/manual-04.png) for switching ON/OFF the navigation panel.

The herrarchy of navigation is controlled by the markup elements (see supplementary 2).

![RHS window and navigation panel](img/figures/figure-006-01.png)

<a id="messages-window"></a>

### 1.4 Messages window

“**Messages**” window displays information on the performed simulations including initial values of the model variables and parameters, final values of the model variables (*Last points*), final values of the parameters resulted from fitting the model against specified set of experimental data and corresponding value of discrepancy (F\[0\]) between model simulations and experimental data. “**Messages**” window also displays info about errors and warnings in the model code (syntax errors, warnings, etc).

![DBSolve Optimum illustration](img/figures/manual-06.png)

<a id="comments-window"></a>

### 1.5 Comments window

This window is designed to comment the model code or simulations including model annotation, description of experimental data etc. The text here is not used for calculations.

![DBSolve Optimum illustration](img/figures/manual-07.png)

<a id="creating-a-model-in-dbsolve"></a>

## 2 Creating a model in DBSolve

<a id="model-designer-tab"></a>

### 2.1 Model designer tab

This tab is designed to create and modify a model “manually”, by specifying the number of variables and processes in the model, manually entering the stoichiometry matrix and assigning variables of the model to indicated compartments. This tab facilitates the annotation of the model for creating a valid SBML code.

![DBSolve Optimum illustration](img/figures/manual-08.png)

> Change in order of model variables (**“Change metabolites index”**) can be used to indicate the variable which is explicitly expressed in terms of other variables of the model included in a conservation law (i.e. Pool). Structure of the Pool is determined by stoichiometry matrix. DBSolve identifies all Pools of a model automatically and expresses one of the variables (dependent variable) of each Pool in terms of the others. The column of the Stoichiometry matrix corresponding to the “Dependent” variable should be positioned in the end of the matrix. To re-position the “dependent” variable column to the last place you can use “**Change metabolites index**” button.
Settings of the “**Model designer**” tab

- “**Number of active metabolites**” specifies the number of model variables.
- “**Number of active reactions**” specifies the number of model reactions/processes.

Some of the settings of the”**Set multicompartment structure**” window are used only for correct conversion of the model to SBML format and do not play any role when the model is created.

Ticking the “**Edit matrix**” field allows you to edit the stoichiometry matrix in the “**Edit and view”** window. The matrix should be edited prior to the model creation (i.e. before the “**Create mod**el” button is clicked).

- “**Change metabolites index”** button allows changing the order of columns in the stoichiometry matrix that results in re-ordering of the corresponding model variables when the model is created.
- Clicking the “**Set multicompartment structure**” button opens a window that allows assigning the model variables to corresponding model compartments**.**
- Clicking the “**Create model” button** results in the creation of the model based on the input information provided by the user (such as number of variables and reactions, coefficients of the stoichiometry matrix, number of model compartments).

<a id="creation-of-a-model-on-the-basis-of-stoichiometry-matrix"></a>

### 2.2 Creation of a model on the basis of stoichiometry matrix

The direct method to create a model in DBSolve is via determining a stoichiometry matrix. To create the model in this way you should perform the following steps:

- Open DBSolve
- Select “**New…**” in the “**File**” menu and save the file of the model assigning a name to it. As a result the following information window will appear:

![DBSolve Optimum illustration](img/figures/manual-09.png)

- Indicate the required numbers of variables and reactions in the “**Model designer”** tab, for example,
  - **Number of active metabolites** =4
  - **Number of active reactions** =4
- Tick the “**Edit matrix**” box and open “**Edit and View**” window
- Complete the stoichiometry matrix by entering relevant integer numbers. An empty cell by default corresponds to 0 (no reaction takes place).

![DBSolve Optimum illustration](img/figures/manual-10.png)

Please note that when you click “**Create model**“ all previous changes to the model will be deleted.

Identifiers for the model variables (e.g. A, B, C, D) should be listed in the first row. Identifiers for the model reaction rates (e.g. v_in, v1, v2, v_out) should be listed in the first column.

- Close “**Edit and View**” window and click “**Create model**” in “**Model designer**” tab. As a result a model is created. Reaction rates of the model are defined in accordance with the mass action law. The initial values for the model variables and parameter values are assigned some random values (positive real numbers).
- Correctness of the model creation step can be tested by running a simulation in the “**ODE**” tab (to start simulation you should click “**Run**”):

![DBSolve Optimum illustration](img/figures/manual-11.png)

![DBSolve Optimum illustration](img/figures/manual-12.png)

<a id="creation-of-a-model-based-on-the-list-of-reactions"></a>

### 2.3 Creation of a model based on the list of reactions

This way of creating a model is simpler than that described in section 2.2 since it does not require any manual editing of a stoichiometry matrix. This is especially useful when a large-scale model is to be created. To create a model in this way you should first create a file containing the model stoichiometry in RCT (list of reactions) format. The RCT format is described in [Supplementary](#supplementary-2.-model-format). The RCT file can be created in a text editor (e.g. Notepad) and saved as a file with extension: TXT or RCT.

To import the list of reactions from RCT file you should perform the following steps:

- Open DBSolve
- Select “ **Import RCT…**” in the “**File**” menu and then chose RCT file you have previously created
- Choose a name of the model file and save the model in “**Save as**” window in SLV format. As a result the following information windows appear:

![DBSolve Optimum illustration](img/figures/manual-09.png)

![DBSolve Optimum illustration](img/figures/manual-13.png)

- Click “**Create model**” in “**Model designer**” tab.
- As a result a model is created. Reaction rates of the model are defined in accordance with the mass action law. The initial values for the model variables and parameter values are assigned some random values (positive real numbers).

<a id="creating-multi-compartmental-model"></a>

### 2.4 Creating multi-compartmental model

To create a multi-compartment model you should define the number of compartments, their identifiers and assign each of the variables to their corresponding compartments, and then click “**Create model**” button**.** All these actions can be performed in the “**Set multicompartment structure**” window which can be opened by clicking the button under the same name located in “**Model designer**” tab.

**“Compartments” tab of “Set multicompartment structure” window**

![DBSolve Optimum illustration](img/figures/manual-14.png)

“**Compartments**” tab represents a table with its rows corresponding to different compartments. Each row includes information to define a compartment. By default, model has only one compartment (Default). To add a row in the table (and a new compartment in the model, correspondingly) you should click “**Add element**” button. To remove the selected row from the table you should click the “**Remove**” button.

Description of the columns in “**Compartments**” table:

- **“id**” is compartment identifier. The compartment appears in the model (“**RHS**” window) with the name specified in this column.
- **“#**” is order number of the compartment
- **“outside**” specifies identifier of a compartment which is external to the current compartment. Values in this column are used for compatibility with SBML only.
- **“constant**” specifies whether volume of the current compartment is a constant or it can be changed with time. Values in the column are used for compatibility with SBML only.
- **“size”** is the compartment volume.
- **“spatialDimensions”** is spatial dimension of the compartment. By default, it is equal to 3 and corresponds to 3-dimensional volume. Values in the column are used for compatibility with SBML only.

**“Species” tab of “Set multicompartment structure” window**

![DBSolve Optimum illustration](img/figures/manual-15.png)

This tab allows user to assign each variable to one of the model compartments.

Columns of “**Species**” tab:

- *“***id**” contains identifiers of the model variables
- “**compartment**” is the identifier of the compartment which the variable is assigned to
- “**initialAmount**” is the initial value of the model variable expressed as the amount of substance. Values in the column are used for compatibility with SBML only.
- ”**initialConcentration**” is the initial value of the model variable expressed in concentration specified in the “**Initial values**” window.
- ”**boundaryCondition**” specifies whether the variable is independent or it is determined by ODE system. Values in the column are used for compatibility with SBML only.
- ”**constant**” specifies whether volume of the current compartment is a constant or it can be changed with time. Values in the column are used for compatibility with SBML only.
- ”**As rule**” specifies if the variable is defined by a Rule. Values in the column are used for compatibility with SBML only.

<a id="import-and-export-of-models-in-sbml-format"></a>

### 2.5 Import and export of models in SBML format

To import a model in SBML format you should click “**Import SMBL…** “ in the “**File**” menu.

To export DBSolve model to a file in SBML format (levels L2V1 and L2V4) corresponding options of the “**File**” menu are available. If there are mistakes in Import/export you will see them in the “**Messages**” window.

<a id="ode-solver-tab"></a>

## 3 ODE solver tab

This tab is designed to configure and perform simulations corresponding to time dependent solution of the [ODE system](#brief-description-of-dbsolve-optimum-graphical-user-interface). It also allows visualization of the simulation results in the graphical form and saving them as a file.

<a id="settings-of-ode-solver-tab"></a>

### 3.1 Settings of “ODE solver” tab

![DBSolve Optimum illustration](img/figures/manual-16.png)

**Settings**

Setting the value of “**ODE system dimension**” less than that determined automatically in process of model creation can be useful if you would like to change the way of calculation selected variable of the model: the variable is calculated as explicit function instead of its calculation via ODE system solution.

This section describes setting that control numerical solution of ODE system

- “**ODE system dimension**” is dimension of ODE system, i.e. number of equations of the ODE system used in simulation. The value is set up automatically when a model is created and need to be changed by the user in exceptional cases only

Decrease in the value of “**Accuracy”** leads to increase in calculation time.

- “**Accuracy**” is the maximum error in calculation of the values of model variables. Decreasing the default value (set up automatically as 1e-3) only makes sense if one of the variables of the model has a value lower than 1e-3 over a wide range of time.
- “**Time limit**” is maximal value of time (independent variable **t** or **X\[0\]** in DBSolve) for specified simulation.

Decrease in the value of “**Initial step” may** lead to increase in calculation time.

- “**Initial step**” is the initial time step determined in the algorithm for numerical solution of the ODE system. Since the algorithm (see [Supplementary](#algorithm-for-ode-system-numerical-solution)) uses the adaptive time step decreasing the “**Initial step**” does not usually improve the accuracy of calculation.

**Events**

This section is used to model discrete changes in the ODE system

- Ticking “**Use events**” allows taking into account the discrete [Events](#brief-description-of-dbsolve-optimum-graphical-user-interface) (described in “**Set events**” window) in simulations.
- Click “**Set Events**” button opens “**Set Events**” window which describes all the events in details.

**Plot 2D**

This section includes settings controlling graphic representation of ODE system solution. To display calculated solution as a graph(s) you should open “[**Edit and view**](#edit-and-view-window)” window.

- “**Variable – X**” specifies identifier of the variable or function (usually it is the identifier of the independent variables **t**) which value changes along the X axis.
- “**Variable – Y**” specifies identifier of the variable or function which value changes along the Y axis.
- “**Title – X**” specifies a title for the X axis
- “**Title – Y**” specifies a title for the Y axis

- Pushing **“Run**” button leads to start of simulation, plotting the graphs and recording of simulation results into file (if the option was specified in “**Options**” tab).

**Sensitivity analysis with respect to**

This section of “**ODE**” tab allows configuration of local sensitivity analysis for a variable/function with respect to selected parameter of the model (see [Supplementary](#local-control-coefficients)). To plot a curve displaying the dependence of the sensitivity coefficient on time you can use settings specified in sections “**Settings**” and “**Plot 2D**” of the “**ODE**” tab.

- “**Parameter**” represents a field for identifier of the model parameter which should be used for the local sensitivity analysis.

- “**Number of divisions**” is the number of time points (with equal distance between them) in indicated time interval which is used for calculation of the sensitivity coefficient.

- “**Parameter deviation**” is the value of the parameter change used for calculating the local sensitivity coefficient in each specified time point.
- Ticking the field “**ON logarithmic sensitivity” allows** calculation of logarithmic sensitivity coefficient
- Clicking “**Run**” button starts the calculation of the sensitivity coefficient. Calculation results are displayed as a graph.

<a id="example-of-numerical-solution-of-ode-system-and-plotting-the-results"></a>

### 3.2 Example of numerical solution of ODE system and plotting the results

Let us consider a model encoded in the file Example1.slv and described in [Supplementary](#supplementary-1.-examples-of-models-considered-in-the-practical-guide).

- Open the file **Example1.slv**
- Open the “**ODE solver**” tab
- Specify independent variable ***t*** in the field “**Variable – X**”
- Specify variable ***B*** in the field “**Variable – Y**“
- Specify value *10* in the field ”**Time Limit**”
- Click the “**Run**” button
- Open “[**Edit and View**](#edit-and-view-window)” window

![DBSolve Optimum illustration](img/figures/manual-17.png)

This graph can be saved as a file (use button ![Save graph button](img/figures/manual-18.png) in “**Edit and View**” window).

When you restart ODE calculations or other simulations in DBSolve (based on Explicit solver, Implicit solver), output file is overwritten. If you would like to save results of several simulations as a TXT file, you should change the file name in **“Options → Report”** tab.

<a id="_Toc403148014"></a>

### 3.3 Output of ODE solution to file

DBSolve allows saving the results of numerical solution of ODE system as a text file. In order to do this you should specify following settings in the “**Options** ➜ **Report**” tab:

- Fields of table “**Variables for output**” should specify identifiers of the variables/functions which values you would like to record in the text file as separate columns when solving the ODE system.
- Tick the “**Plot**” fields opposite the fields with the variables/function you would like to record in the text file.
- Tick the “**File output**“ and specify a name for the output file in the “**File name**” field. This output file is created in the same folder where the model file is located.

Choosing these settings allows recording the ODE calculations in the indicated *TXT* file after each start of the simulations (clicking “**Run”** button).

![DBSolve Optimum illustration](img/figures/manual-19.png)

<a id="example-of-local-sensitivity-analysis-of-model-variables"></a>

### 3.4 Example of local sensitivity analysis of model variables

- Open the file Example1.slv
- Open the “**ODE solver**” tab and specify following settings in “**Sensitivity analysis with respect to**” section:
  - Parameter: *k1*
  - Parameter deviations: *0.001*
  - Number of divisions: *100*
- Specify *B* in the field “**Y- Variable**” of “**Plot 2D**” section.

![DBSolve Optimum illustration](img/figures/manual-20.png)

- Click the “**Run**” button in the section ”**Sensitivity analysis with respect to**”
- Open the “**Edit and View**” window

Resulted graph represents time dependence of the local sensitivity coefficient of variable *B* with respect to changes in parameter *k1*.

![DBSolve Optimum illustration](img/figures/manual-21.png)

<a id="usage-of-events-in-ode-solution"></a>

### 3.5 Usage of events in ODE solution

Periodic or single perturbation of the ODE system during (numerical) experiment can be described in terms of Events. For example, single or multiple administration of a substance can be modeled in such a way. Combination of several events allows implementation of quite complex programs of external perturbation in the system under consideration.

![DBSolve Optimum illustration](img/figures/manual-22.png)

- Button “**Add event**“ serves to add a new row in the “**Events**“ table
- Button “**Delete event**“ allows deleting current row from the “**Events**” table
- “**Id**” specifies the identifier for the parameter/variable subject to change
- “**Multiply**“specifies the value by which the current value of the variable/parameter is multiplied.
- “**Add**“ specifies the value which is added to the current value of variable/parameter after multiplication by the value specified in the field “**Multiply**”.
- “**Starting time**” specifies the moment of time (the value of independent variable *t*) when the event starts. For periodic event the field specifies time for starting the first event in the series.
- “**Period**” specifies repetition period of the periodic event. If the event is only to be applied once, you need to set the field value to *0*.
- “**ON**” specifies whether the event is switched ON (**ON**=*1*) or OFF (**ON**=*0*).

The new value of the parameter or variable resulted from the event can be calculated in accordance with the following formula:

**\<id\>**(after event) **= \<id\>**( before event) **\* Multiply + Add**

This discrete change in the parameter value occurs either once at the time equal to “**Starting time**” or periodically starting from the time equal to “**Starting time**” with period specified in the “**Period**” field.

<a id="example-of-ode-solution-with-periodic-event"></a>

### 3.6 Example of ODE solution with periodic event

Take the model from the file **Example1.slv** and implement the following event within it: *1* concentration unit of substance *B* is added to the system described by the model with period of *5* time units.

- Open the file **Example1.slv**
- Open the “**ODE solver**” tab
- Tick the field “**Use events**” in the “**Events**” section

Generally, event can be set up for any variable or parameter of ODE system. Fields “**Multiply”**, “**Add”** can include both numerical values and identifiers of parameters initialized in the model code.

Click “**Set Events”**

- Create one event for variable **B**:

- **Id:** *B*
- **Multiply:** *1*
- **Add:** *1*
- **Starting time:** *2*
- **Period:** *5*
- **ON:** *1*

- In the fields “**X – Variable**” and “**Y – Variable**” of the section “**Plot 2D**” in “**ODE solver**“ enter identifiers “t*” and ”*B*”*, correspondingly.
- Click “**Run**”
- Open “**Edit and View**” window

The time-course graph for variable B is presented in the following figure:

![DBSolve Optimum illustration](img/figures/manual-23.png)

<a id="_Toc403148018"></a>

## 4 Explicit solver tab

This tab provides functionality for calculating the values of explicit functions that can be defined in the “**RHS**” window, and for visualization of the corresponding simulation results. To execute the simulation, the range of parameter (independent variable for variation) in expression of the explicit function should be specified. Rate laws, any explicit functions determined in terms of model variables and parameters, as well as right hand sides of the ODE system can be considered as explicit functions and, therefore, can be simulated using the “**Explicit solver**” tab.

> Simulations performed in framework of “**Explicit solver**“ does not include numeric solution of ODE system.

<a id="settings-of-explicit-solver"></a>

### 4.1 Settings of Explicit solver

![DBSolve Optimum illustration](img/figures/manual-24.png)

Left boundary of the interval of change of parameter for variation is determined as maximum of two values: value specified in “**Min value”** field of “**Explicit solver**” tab and value of the parameter indicated in “**Initial values**” window. You should correct the value of the parameter in “**Initial values**” window if it is necessary.

**Settings**

> This section describes settings controlling numerical simulation of explicit function.

- “**Variable to change**” field specifies identifier of parameter for variation
- “**Min value**“ field specifies the left boundary of the parameter variation interval (make sure the current parameter value is within the interval)

“**Initial step**“ value can be negative. In this case scanning occurs from right to left boundary of selected interval.

“**Max value**“ field specifies the right boundary of the parameter variation interval

- “**Initial step**” field specifies the step size within the selected parameter variation interval

**Plot 2D**

> This section includes settings controlling file output and graphical representation of an explicit function simulation. To display calculated solution as a graph(s) you should open “[**Edit and view**](#edit-and-view-window)” window.

- “**Variable – X**” field specifies the identifier of the variable which value changes along the X axis.
- “**Variable – Y**” field specifies the identifier of the function which value changes along the Y axis.
- “**Title – X**” field specifies a title for the X axis
- “**Title – Y**” field specifies a title for the Y axis

<a id="example-of-explicit-function-simulation-and-plotting-the-results"></a>

### 4.2 Example of explicit function simulation and plotting the results

Let us consider the model encoded in file Example2.slv and described in [Supplementary](#supplementary-1.-examples-of-models-considered-in-the-practical-guide).

- Open the **Example2.slv** file
- Open the “**Explicit solver**” tab and specify the following values in corresponding fields:
  - **Variable – X** – *S*
  - **Variable – Y** – *v1*
  - **Variable to change** – *S*
  - **Min value** – *0*
  - **Max value** - *3*
  - **Initial step** – *0.01*

![DBSolve Optimum illustration](img/figures/manual-25.png)

- Click “**Run**” button
- Open “[**Edit and View**](#edit-and-view-window)” window. Simulated dependence of function *v1* on parameter *S* is presented in the following figure

![DBSolve Optimum illustration](img/figures/manual-26.png)

<a id="example-of-simulation-of-explicit-function-and-output-of-the-results-to-the-file"></a>

### 4.3 Example of simulation of explicit function and output of the results to the file

- Open the file **Example2.slv** (see **Supplementary**)
- Open the “**Explicit solver**” tab and specify the following values in corresponding fields:
  - **Variable – X** – *S*
  - **Variable – Y** – *v1*
  - **Variable to change** – *S*
  - **Min value** – *0*
  - **Max value** - *3*
  - **Initial step** – *0.01*
- Open “**Options**“ tab and specify the following settings:
  - Specify identifiers *S* and *v1* in two upper fields of “**Variables for output**” table
  - Tick the corresponding fields in the “**Plot**” column
  - Tick the “**File output**” field and enter *output2.txt* in the “**File name**“ field
- Open “**Explicit solver”** tab and click “**Run**”.

> As a result of the simulation, file *output2.txt* is created in the folder where the model is located. The output file *output2.txt* includes pairs of parameter S values and corresponding values of the explicit function *v1*:

**File output2.txt**

```text
S v1
1.001000e-02 3.670147e-05
2.001000e-02 3.367224e-04
3.001000e-02 1.231668e-03
4.001000e-02 3.091015e-03
5.001000e-02 6.309629e-03
6.001000e-02 1.130109e-02
...
```

<a id="_Toc403148022"></a>

## 5 Implicit solver tab

This tab is intended for to studying the ODE system at steady state. It allows you to simulate the dependence of a model variable/function on a parameter value at steady state. It also allows calculating local sensitivity coefficients at steady state.

> In order to start simulations in the framework of “**Implicit solver**“ tab, initial values of the model variables should coincide with the steady state values calculated for the current value of parameter which identifier is specified in the “**Parameter for continuation**” field and value in **“Min value”**.

<a id="settings-of-implicit-solver-tab"></a>

### 5.1 Settings of Implicit solver tab

![DBSolve Optimum illustration](img/figures/manual-27.png)

**Settings**

  - “**Parameter for continuation**” field specifies the identifier of the parameter which is subject to variation.
  - “**Min value**” field specifies the left boundary of the parameter variation interval.
  - “**Max value** “ field specifies the right boundary of the parameter variation interval.
  - “**Algebraic system dimension**” field specifies dimension of the algebraic system to be solved. The value in the field is determined automatically when the model is created and usually should not be changed.
  - “**Accuracy**” field specifies the accuracy of steady state calculation.

  - “**Initial step**” field specifies the step size for changing the parameter value within selected interval.

**Plot 2D**

  - “**Variable – X**” field specifies identifier of the variable which value changes along X axis.

Left and right boundaries of interval of parameter for variation are specified in section “**Settings”** in such a way to include the value of the parameter indicated in “**Initial values**” window.

“**Variable – Y**” field specifies identifier of the variable/function which steady state value is calculated. The value of the variable/function changes along Y axis.

- “**Title – X**” field specifies a title of X axis
- “**Title – Y**” field specifies a title of Y axis

**Sensitivity analysis with respect to**

Formulas underlying calculation of local sensitivity coefficients are presented in [Supplementary](#local-control-coefficients).

- “**Parameter**” represents a field for identifier of the model parameter which is used for local sensitivity analysis.
- “**Number of divisions**” is the number of divisions within the indicated interval of parameter values which are used for calculating the sensitivity coefficient.

- **“Parameter deviation”** is the value of parameter increment $$\mathrm{\Delta}p$$ used to calculate local sensitivity coefficient at each specified parameter value.
- Ticking the field “**ON logarithmic sensitivity”** allow calculation of logarithmic sensitivity coefficient

<a id="example-of-simulation-of-dependence-of-a-variable-on-parameter-value-at-steady-state"></a>

### 5.2 Example of simulation of dependence of a variable on parameter value at steady state

- Open file **Example1.slv** (see [Supplementary](#supplementary-1.-examples-of-models-considered-in-the-practical-guide))
- Open the “**ODE solver**” tab and click ![Run button](img/figures/manual-29.png)
- Open “[**Edit and View**](#edit-and-view-window)” window and make sure that variable *A* reaches the steady state (check the values of F\[i\] in the “Last RHS” section in “Messages” window – they should be close to 0).

![DBSolve Optimum illustration](img/figures/manual-30.png)

- Open “**Messages”** window clicking the “**Messages”** button in the “**Main**” window
- In the “**Messages**” window find the lines with the values of model variables (A, B, C, D) corresponding to the right boundary value of the time interval specified in the “**ODE solver**” tab. These values of the variables represent a point which is close enough to the steady state of the ODE system. These values are shown in the section entitled “Last Points”. Then, select and copy the values:

    ```text
    A=6.279356e-01;
    C=1.605208e+00;
    B=1.263051e+00;
    D=0.000000e+00;
    ```

- Open “**Initial values**“ window and paste the copied lines to the end of the “**Initial concentrations”** section

```text
//! Data comments
//! Compound administration
//! Compound action on target
//! Auxiliary parameters
//! Compartment volumes
Default=1.000000e+00;
//! Initial concentrations
A=1.898501e+00;
C=1.490793e+00;
B=1.300637e+00;
D=1.234049e+00;
//Last points
A=6.279356e-01;
C=1.605208e+00;
B=1.263051e+00;
D=0.000000e+00;
//! Kinetic parameters
k1=1.944853e+00;//V_in
k2=1.931480e+00;//V1
k3=1.738867e+00;//V2
k4=1.541431e+00;//V_out
//! Buffered concentrations
//! Parameters for fitting
//! Pools initial
Pool[1]=D+C;
tt=0;
```

![DBSolve Optimum illustration](img/figures/manual-31.png)

- To save all changes, click “Save” in “**Initial values**” window
- Open “**Implicit solver”** tab and specify the following settings:
  - **Variable – X** – *k1*
  - **Variable – Y** - *A*
  - **Parameter for continuation** – *k1*
  - **Min value** – *1*
  - **Max value** - *4*
  - **Algebraic system dimension –** *3*
  - **Accuracy –** *0.1*
  - **Initial step** – *0.01*
- Click ![Run button](img/figures/manual-29.png)
- Open **“Edit and View”** window.

As a result you obtain graphical representation of the steady state dependence of variable *A* on parameter *k1*:

![DBSolve Optimum illustration](img/figures/manual-32.png)

<a id="_Toc403148025"></a>

## 6 Bifurcation tab

This tab is designed to identify the parameters values that correspond to bifurcations in the ODE system.

> To start a valid bifurcation analysis make sure that the ODE system is at steady state.

<a id="settings-of-bifurcation-tab"></a>

### 6.1 Settings of Bifurcation tab

![DBSolve Optimum illustration](img/figures/manual-33.png)

- **Bifurcation analysis settings**
  - “**ODE system dimension”** specifies dimension of the system for finding the bifurcation points. The value of the field is determined automatically when the model is created and usually should not be changed.
  - “**Index of variable”** specifies number “i” of variable ”X\[i\]”, which accumulates calculation results. The value of the field is determined automatically when the model is created and usually should not be changed.
  - “**Min value**” specifies the left boundary of the parameter variation interval.
  - “**Max value** “ specifies the right boundary of parameter variation interval.
  - “**Method tolerance**” specifies the accuracy of bifurcation calculation
  - “**Initial step**” specifies the step size for changing the parameter within parameter variation interval.
- **Parameter for continuation**

This section describes parameters and intervals for their variations. These intervals include values of the parameters that correspond to the bifurcation points of ODE system.

- **“Parameter ID”** is the parameter identifier
- “**Min**” specifies the left boundary of the parameter variation interval.
- “**Max**” specifies the right boundary of the parameter variation interval.

- The drop-down list allows selecting the type of bifurcation analysis (curve):
  - **Equilibrium Curve**
  - **Fold Curve**
  - **Hopf Curve**
  - **Flip Curve**
  - **Double eigenvalues (focus-node) Curve**

**Plot 2D**

  - **“Variable – X”** specifies identifier of the variable which value changes along the X axis.
  - **“Variable – Y”** specifies identifier of the function which value changes along the Y axis.
  - **“Title – X”** specifies a title for the X axis
  - **“Title – Y”** specifies a title for the Y axis

<a id="example-of-usage-of-the-bifurcation-tab"></a>

### 6.2 Example of usage of the Bifurcation tab

- Open the file **Example3.slv** (see [Supplementary](#example3.slv)).
- Open the “**ODE solver**” tab
- Specify the value of “**Time limit**” equal to *1000*
- Click the “**Run**” button
- Open “**Messages”** window and copy the steady state values of the variables (section “**Last points**”)
- Open “**Initial values**“ window and paste the steady state values to the end of the window. Click the “**Save**” to save the changes.
- Open “**Bifurcation**” tab
- Specify the following values of the parameters:
  - **ODE system dimension** –*6*
  - **Index of variable** – *6*
  - **Min value** – *0*
  - **Max value** – *95*
  - **Method tolerance** – *1E-07*
  - **Initial step** – *0.01*
  - **Parameter for continuation 1**
    - **Parameter ID** – *i_icl*
    - **Min** - *0*
    - **Max** – *100*
  - **Parameter for continuation 2**
    - **Parameter ID** – *i_ms*
    - **Min** - *0*
    - **Max** – *100*
  - Choose “*Fold Curve”* from the drop-down list of bifurcation analysis types:
  - **Variable – X** – *i_icl*
  - **Variable – Y** – *i_ms*

![DBSolve Optimum illustration](img/figures/manual-34.png)

- Click “**Run**” button
- Open “**Edit and View**” window**.**
- **The figure below displays the** **calculated bifurcation curve of the “Fold Curve”** **type.** Black squares located on the bifurcation curve indicate cross sections of the bifurcation curve of **“**Fold Curve” type with those of other types.

![DBSolve Optimum illustration](img/figures/manual-35.png)

<a id="fitter-tab"></a>

## 7 Fitter tab

In order to use a set of data from “**Experimental data**” tab to fit model parameters, you should specify *1* in the “**Include”** field of selected dataset. If you specify *0* in the field the dataset is not included in the fitting.

This tab is designed to tune, control and execute algorithms of automatic identification of the model parameters on the basis of comparison of model simulations with corresponding experimental data specified in “**Experimental data**” tab. Parameters selected by user are varied to minimize the discrepancy (objective function value or *F\[0\]*) between model simulations and corresponding experimental data.

DBSolve uses Hooke-Jeeves algorithm (see [Supplementary](#optimization-algorithm-of-hooke-jeeves)) to fit the model against experimental data. Parameters which values should be identified via fitting of the model are specified in the “**Set fitted parameter**” window.

“**Fitter”** tab includes 3 sub-tabs: “**Fitter → Main**”, “**Fitter → Advanced options**” and “**Fitter → Parameter scan**”. All these sub-tabs are described in details below. First and second sub-tabs include settings for the fitting procedure. Sub-tab “**Parameter scan**“ allows executing “pre-specified” sequence of simulations/fittings which results are recorded in a text file. Choice of the variables/functions of the model which values is recorded into the text file can be specified in the “**Options → Report**” tab.

Additionally, sub-tab “**Parameter scan**“ allows initiation of the **bootstrapping** procedure. Algorithm of the procedure is described in [Supplementary](#bootstrapping-algorithm).

![DBSolve Optimum illustration](img/figures/manual-36.png)

<a id="settings-of-sub-tab-fitter-main"></a>

### 7.1 Settings of sub-tab Fitter → Main

- **Parameters**
  - **“Number of fitted parameter”** is the number of the fitted parameters. The number is determined automatically on the basis of the “**Set fitted parameters**” table or can be changed directly.
  - **“Max number of fitted parameter”** is the number of rows in the “**Set fitted parameters**” table
  - Clicking the button “**Set fitted parameters”** results in opening of the “**Set fitted parameter**” window, that contains a table for indicating and tuning the parameter subjects to fitting procedure.
  - Clicking ”**Fit conditions…**“ results in opening of the “**Fit conditions**” window. The window allows specification of conditions on parameters, variables and functions which should be kept true in the process of fitting.

**Plot 2D**

  - **“Variable – X”** specifies identifier of the variable which value changes along the X axis.
  - **“Variable – Y”** specifies identifier of the function which value changes along the Y axis.
  - **“Title – X”** specifies a title for the X axis
  - **“Title – Y”** specifies a title for the Y axis
- **Tools**
  - Button “**Calc F\[0\]”** allows you to calculate and visualize in ”**info panel**” of the “**Main**” tab the value of discrepancy when values of the parameters are equal to their current values (e.g. identified in the “**Initial value**”).
  - Button “**F\[0\] sensitivity interval for“** (and corresponding field nearby) is used to roughly estimate the boundaries of confidential intervals for fitted parameters (“one parameter per time” method). Critical value of the discrepancy required to calculate the confidential interval is determined as the minimal level of discrepancy (corresponding to the best values of parameters identified in fitting) multiplied by the number specified in “**F\[0\] sensitivity interval for“** field.
  - Clicking the “**Hessian”** button results in calculation of the Hessian for the fitted parameters. Results are displayed in the “**Messages**” window.

Fitting is terminated when any one of the criteria is met. To switch OFF a particular criterion you should specify “*-1”* in corresponding field.

**Fitting termination criteria**

Below we describe criteria for fitting termination

- **“Minimum step”:** fitting is terminated if step sizes for all the fitted parameters becomes less than the value specified in the “**Minimum step**” field
- **“Minimum F\[0\] change”:** fitting is terminated if changes in the discrepancy value from the steps in any one of possible directions (in parameter space) is lower than the value specified in “**Minimum F\[0\] change**” field
- **“Maximum F\[0\] calls”:** fitting is terminated when the number of calculations of discrepancy exceeds the value specified in the “**Minimum F\[0\] calls**” field
- **“Minimum F\[0\] sensitivity”:** fitting is terminated if changes in discrepancy value after all possible directions of parameter change had been rested remains lower than the value specified in “**Minimum F\[0\] sensitivity**” field

- Clicking “**Fit**” starts the fitting process

<a id="settings-of-sub--tab-fitter-advanced-options"></a>

### 7.2 Settings of sub- tab Fitter → Advanced options

![DBSolve Optimum illustration](img/figures/manual-37.png)

This tab allows user to specify the type of objective function to calculate the deviations between simulated curves adn experimental data.

- **Objective function**
  - Ticking “**Absolute”** results in choosing the absolute type of the objective function (see **Supplementary** for types of discrepancy functions), otherwise the relative type of objective function is selected.
  - Ticking “**Square”** results in choosing the square type of the objective function, otherwise you select modular type of objective function is selected.
- **Autosave**
  - Ticking “**Enable**” switches ON the process of periodic recording (and saving) of the fitting results to a text file. The file will be located in temporary directory of the current session (see **“Preferences”**).
  - **“Autosave period (min)”** field specifies the time period for automatic saving of the fitting results.
- **HJ options**

Settings of Hooke-Jeeves algorithm

- **“Extending factor”** is the relative factor of parameter change used to calculate the size of “test” step.
- **“Reducing factor”** is the relative factor of parameter change used to decrease the parameter value
- Ticking “**Find best local**” field results in exhaustive search of all variants of deviations for local calculation of discrepancy: Hooke-Jeeves algorithm calculates the discrepancy locally making steps in all possible directions of parameter space. If you switch OFF the option, local search is terminated when the first successful direction is identified.
- Ticking “**ON diagonal step**“ switches ON the possibility of diagonal displacement for the “test” step. If you switch OFF the option the “test” step is made along the most successful direction.
- Ticking “**Output best only”** switches ON the mode for outputting to the file and subsequent graphical representation of “successful” steps only (steps that result in the decrease in discrepancy). In this mode all other intermediate steps are not displayed.

<a id="set-fitted-parameters-window"></a>

### 7.3 Set fitted parameters window

![DBSolve Optimum illustration](img/figures/manual-38.png)

If you change set of fitted parameters you should click “**Permutation**” and then “**OK**” buttons to save changes introduced.

Clicking “**ОK** closes of the window saving all the changes.

- Specifying a number in the field “**Relative steps**” and clicking “**Set initial step**” results in automatic calculation of the initial step for all the parameters listed in the table. The initial step is calculated based on the value indicated in the **“Initial step”** field.

Initial step of parameter change can only be decreased in process of fitting. So, do not specify too small value of the initial step.

Clicking “**Permutation**“ button calculates the number of fitted parameters (indicated by “1” in the corresponding field of “**ON**” column) and automatically sorts the lines of the table in accordance with the values in the “**ON**” column. Lines with “1” in the field of “**ON**” column are transposed to the upper part of the table.

> Description of the fields in “**Parameters**” table:

- **“Parameter”** is the identifier of the fitted parameter
- **“Value”** is the initial value of the parameter which is determined in the “**Initial Values**” window.
- **“Minimum”** is the left boundary of the interval of possible values of the parameter.
- **“Maximum”** is the right boundary of the interval of possible values of the parameter.
- **“Initial step”** is the initial step of parameter change.
- **“ON”** is the indicator that controls inclusion/exclusion of the parameter in the set of fitted parameters (“1” means that the parameter is included, “0” is not included).
- **“Log”** is the indicator of fitting the parameter in logarithmic space (“1” means that the parameter is fitted in logarithmic space, “0” is in linear space).

<a id="example-of-fitting-of-model-parameters"></a>

### 7.4 Example of fitting of model parameters

- Open file **Example4.slv** (see **Supplementary**)
- Open “**Experimental data”** tab and plot the data set for variable *C1*. This data set includes *3* experimentally measured curves (sets of experimentally measured points). More detailed instruction on how to plot experimental data versus model simulations can be found in the “**Experimental data tab**” section.

![DBSolve Optimum illustration](img/figures/manual-39.png)

- Open the “**Fitter → Main**” tab
- Click “**Set fitted parameter**”

![DBSolve Optimum illustration](img/figures/manual-40.png)

- Check that 4 parameters (kcat, Vd, Km, kabs) are included in the set of fitted parameters, i.e. “1” is specified in the corresponding fields of “ON”. If you have changed the set of fitted parameters, you should click “**Permutation”** and then “**OK”** buttons to save the changes
- Click “**Set initial steps**“ and check that initial steps for all fitted parameters are not equal to zero.
- Click “**ОК**“ button to save new settings
- Click “**Calc F\[0\]**” button. As a result the current discrepancy value is displayed in the “**info panel**” of the “**Main**” window :

![DBSolve Optimum illustration](img/figures/manual-41.png)

- Click “**Fit**“ to start fitting. When fitting is completed, the information window is displayed that indicates the criterion used for fitting termination. “**Info panel**” of “**Main**” window displays the number of fitter iterations, elapsed time and final value of the discrepancy F\[0\].

![DBSolve Optimum illustration](img/figures/manual-42.png)

- Click “**ОК”** button in the information window and open “**Messages**” window**.**
- Find final values of the fitted parameters at the end of “**Messages**“ window and copy them to clipboard . Then, open the “**Initial values**” window and paste the values of the fitted parameters at the end of the window.
- Click **“Save”** in the **“Initial values”** window.
- Open **“Experimental data”** tab and plot the data for variable *С1*:

![DBSolve Optimum illustration](img/figures/manual-43.png)

This figure demonstrates that after the fitting procedure the model simulated curves describe experimental data much better than before fitting (compare with the previous graph). The same conclusion can be done based on the comparison of F\[0\] values before and after the fitting: *0.399* vs *0.020*.

<a id="settings-of-fitter-parameter-scan-tab"></a>

### 7.5 Settings of Fitter → Parameter scan tab

![DBSolve Optimum illustration](img/figures/manual-44.png)

- Section “**Input”** allows choosing between different ways of generating parameter values for simulations
  - **“Exact”** is consecutive uniform scanning of parameter intervals specified in “**Scan parameters**” table. The step of parameter scanning is indicated in “**Scan parameters**” table.
  - **“Random”** is generation of the sets of parameter values on the basis of the uniform random distribution of parameters parameter intervals specified in “**Scan parameters**” table.
  - **“CSV”** allows import of a set of parameter values from a file in CSV format.
- Section “**Method”** allows specifying the type of simulations to be executed for each set of parameter values

In framework of “**Fitter”** method output file includes both functions/variables specified in “**Options → Report**” tab and values of fitted parameters.

**“RSS”** calculates the discrepancy between model-generated curves and experimental data each set of parameter values.

- **“ODE”** is ODE based simulation (generation of table of values for all model variables as functions of time) for each set of parameter values. Ticking “**Last point only”** results in the output of the last point only for each simulation, otherwise, the output includes the values of all variables at all moments of time.
- **“Explicit”** is calculation of explicit functions of the model for each set of parameter values. ODE system is not solved in this case.
- Choosing **“Fitter**” method results in fitting of the model for each of set of parameter values. Searching for the fitting procedure are specified in “**Fitter → Main”** and “**Fitter → Advanced options**” tabs. Ticking “**Best points only”** results in the output of the final fitting results only, otherwise, the output includes values of fitted parameters for all steps of fitting.

- **Parameters**
  - Clicking “**Scan parameters…**“ opens “**Parameters for scan**” table with settings for scanned parameters .
  - “**Number of scanned parameters”** specifies the number of parameters subject to scanning. The value is determined based on the settings indicated in the ”**Parameters for scan”** table.
- **Bootstrapping**
  - “**Bootstrapping count”** specifies the number of samples and fittings in the bootstrapping procedure
  - Ticking “**Best points only**“ results in the output of the final fitting results only, otherwise, the output includes values of fitted parameters for all steps of fitting.
  - Clicking “**Run bootstrapping**“ button starts the bootstrapping procedure.

<a id="table-parameters-for-scan"></a>

### 7.6 Table Parameters for scan

![DBSolve Optimum illustration](img/figures/manual-45.png)

If you change set of fitted parameters you should click “**Permutation**” and then “**OK**” buttons to save changes introduced.

Clicking “**ОK**” closes and saves the table

- Clicking **“Permutation”** button saves the setting for inclusion/exclusion (values in “**ON**” column) of parameters in the set of scanned parameters.

When you choose “**CSV**” method for scanning, “**Parameters for scan”** table is not used.

Fields of “**Parameters”** table:

- **“Parameter”** is the identifier of the scanned parameter
- **“Minimum”** is the left boundary of the interval of possible parameter values
- **“Maximum”** is right boundary of interval of possible parameter values
- **“Divisions”** (for “**Exact**” input option only**)** is the number of the evenly positioned partition points in the parameter interval. Both internal and boundary points are included in the set.
- The values specified in fields “**Iterations”** (for “**Random**” input option only) have the following meaning. Product of the values indicated for scanned parameters corresponds to the total number of sampled parameter sets. Individual values in the “**Iterations**” fields have no particular meaning. Only their product is taken into account.
- **“ON”** is the indicator of inclusion of the parameter in the set of scanned parameters (“1” means that the parameter is included, “0” is not included).

<a id="example-of-parameter-scan-application"></a>

### 7.7 Example of Parameter scan application

- Download the model **Example4.slv**
- Open “**Fitter → Parameter scan**” tab

![DBSolve Optimum illustration](img/figures/manual-46.png)

- Specify the following settings: **Input** = Exact, **Method** = ODE.
- Tick the “**Last point only**” field
- Click “**Scan parameters…**“ and choose parameter “*Dose*” for scan:

![DBSolve Optimum illustration](img/figures/manual-47.png)

- Click “**ОК**“ and open the “**Options → Report**” tab.
- Tick the fields indicating *С0* and *С1* variables for output:

![DBSolve Optimum illustration](img/figures/manual-48.png)

- Open the “**Fitter → Parameter scan**” tab and click **“Run**“
- Indicate a file name and a folder for output file when requested
- Clicking the “**Save**“ button results in generating the following of output file:

    ```text
    Dose C0 C1
    0.000000e+00 0.000000e+00 0.000000e+00
    5.000000e-02 1.420037e-06 3.591895e-03
    1.000000e-01 3.076726e-06 7.196033e-03
    1.500000e-01 4.250624e-06 1.081382e-02
    2.000000e-01 5.263552e-06 1.444184e-02
    2.500000e-01 6.413538e-06 1.808390e-02
    3.000000e-01 7.756052e-06 2.173655e-02
    3.500000e-01 8.919044e-06 2.540313e-02
    4.000000e-01 1.025137e-05 2.908142e-02
    4.500000e-01 1.152731e-05 3.277112e-02
    5.000000e-01 1.288677e-05 3.647347e-02
    5.500000e-01 1.413347e-05 4.018796e-02
    6.000000e-01 1.552148e-05 4.391375e-02
    6.500000e-01 1.668540e-05 4.765323e-02
    7.000000e-01 1.785699e-05 5.140413e-02
    7.500000e-01 1.892747e-05 5.516696e-02
    8.000000e-01 2.039185e-05 5.894194e-02
    8.500000e-01 2.158738e-05 6.272889e-02
    9.000000e-01 2.278921e-05 6.652788e-02
    9.500000e-01 2.409043e-05 7.033884e-02
    1.000000e+00 2.535990e-05 7.416200e-02
    ```

As shown above only the last points (corresponding to time equal to the value indicated in the field “**Time limit**” of the “**ODE solver**” tab) for variables *C0* and *C1* calculated for different *Dose* values were recorded in the output file.

<a id="example-of-bootstrapping"></a>

### 7.8 Example of Bootstrapping

- Download the file **Example4.txt**
- Open the ”**Fitter → Parameter scan**” tab
- Specify the following parameter values in the section “**Bootstrapping**” :
  - **Bootstrapping count**: *20*
  - **Best points only*:*** *ON.*
- Open the “**Experimental data**“ tab and make sure that all 3 sets of experimental data for variable *C1* are included in fitting
- Open “**Options”** tab and include all fitted parameters in the output file
- Click the “**Run bootstrapping**” button
- Specify the name for the output file
- As a result the output file is generated. Each line in the output file represents the results of fitting and includes the value of objective function and corresponding values of the fitted parameters:

    ```text
    kcat Vd Km kabs F[0] scanIteration fitIteration
    7.651563e-01 4.879375e+00 5.182787e+00 1.677494e+00 1.685422e-02 1 20
    7.375000e-01 5.275000e+00 5.251912e+00 1.987169e+00 2.264765e-02 2 4
    8.573438e-01 4.912344e+00 5.321037e+00 1.909751e+00 1.039617e-02 3 37
    7.282812e-01 5.242031e+00 5.321037e+00 2.012976e+00 1.457302e-02 4 8
    7.467188e-01 5.209062e+00 5.528412e+00 3.251676e+00 1.028519e-02 5 14
    7.467188e-01 5.176094e+00 4.871725e+00 2.051685e+00 7.281964e-03 6 12
    ```

<a id="experimental-data-tab"></a>

## 8 Experimental data tab

![DBSolve Optimum illustration](img/figures/manual-49.png)

“**Experimental data**“ tab includes the tools for operating the sets of experimental data. Indeed, the experimental data can be downloaded, edited and saved as DAT file (internal DBSolve format of files with experimental data). You can also plot experimental data (dots) together with the model generated curves corresponding to these experimental data. Maximal number of experimental sets you can download in the “**Experimental data**“ tab (and, correspondently, save within a single DAT file) equals to 52.

<a id="settings-of-experimental-data-tab"></a>

### 8.1 Settings of Experimental data tab

- Clicking “**Open data**“ button allows user to choose and download DAT file.
- Clicking the “**Save data**“ button saves the changes made in the DAT file.
- Clicking “**Plot**“ button allows plotting single or multiple data sets along with their corresponding model generated curves.
- Ticking “**Error bar**“ field displays the error bars for experimental points.
- Ticking the ”**Extrapolate over**“ field results in plotting the model generated curve from the abscissa value indicated as the starting point for simulation in the “**ODE solver**”, “**Explicit solver**” or “**Implicit solver**” tab, otherwise the graph of the model generated curve starts from the abscissa value of the first experimental point of the corresponding dataset.
- Ticking the ”**Extrapolate under**“ field results in plotting the model generated curve till the abscissa value indicated as the limit points for simulation in “**ODE solver**”, “**Explicit solver**” or “**Implicit solver**” tab, otherwise the model generated curve ends at the abscissa value of the last experimental point of the corresponding dataset.
- Number indicated in “**Quality,%**“ field specifies the smoothness of the model generated curve (this option is for “**Explicit solver**” method only). The bigger number indicated in the field corresponds to the smoother curve-generated.

<a id="description-of-experimental-data-table"></a>

### 8.2 Description of Experimental data table

The table can include up to 52 sets of experimental data. Each set is represented by 6 columns of the table entitled as “**X#N**”, “**Y#N**”, “**Weight#N**”, “**+/-#N**”, “**Vars#N**”, “**Values#N**”. Below, each of the columns is described:

- Starting from the fourth row, the “**X#N**” column includes the abscissa values for the experimental points. First three fields of this column include information necessary for correct interpretation of the dataset by DBSolve:
  - **“Method”** field specifies the appropriate DBSolve solver (ODE, Explicit, Implicit) which should be used to simulate, reproduce and fit the experimental data.
  - **“Include”** field specifies whether the dataset is included or not in the objective function calculation (fitting). If *“1”* or *“2”* is indicated in the field then the dataset is included in fitting. If “*0*” is indicated then the dataset is not included in fitting.
  - **“Variable”** field specifies the identifier of the variable or parameter.

Using different identifiers/values indicated in columns “**Vars#N**“ and “**Values#N**” you can include in DAT file several datasets measured in the framework of the same experimental design but at different conditions, i.e. different values of parameters and initial values of model variables.

Starting from the fourth row, the “**Y#N**” column includes the ordinate values for the experimental points. Third field of this column specifies the identifier of the model variable/function corresponding to the dataset

- Starting from the fourth row, the “**Weight#N**” column includes the ordinate the values for the weights for experimental points. These values indicate the significance of the corresponding experimental point in fitting. By default the weight value is equal to 1.
- Starting from the fourth row, the “**+/-#N**” column can include the values of uncertainty for each of the experimental points. These values are not used in fitting.
- Starting from the fourth row, the “**Vars#N**” column can include identifiers of the model parameters and variables which values are specific for this particular dataset and may be different from those indicated in “**Initial values**” window.
- Starting from the fourth row, the “**Values#N**” column can include values of the parameters/variables specific for this particular dataset (identifiers of these parameters are specified in the corresponding fields of the “**Vars#N**” column).

In order to assign the set of experimental data to a particular function/variable of the model, the identifier specified in the **“Variables”** field of the column **“Y#N”** should match the identifier of the selected function/variable.

<a id="plotting-graphs-of-experimental-data"></a>

### 8.3 Plotting graphs of experimental data

To plot a graph of experimental data you should click “**Plot**” button which opens the ”**Enter Column number to plot**” window. This window allows you to specify or select one (“**Single plot**” tab) or several (“**Multi Plot**” tab) experimental datasets for plotting:

![DBSolve Optimum illustration](img/figures/manual-50.png)

![DBSolve Optimum illustration](img/figures/manual-51.png)

In both cases clicking “**OK**” button results in plotting the indicated sets of experimental data and their corresponding model generated curves:

![DBSolve Optimum illustration](img/figures/manual-52.png)

<a id="options-tab"></a>

## 9 Options tab

<a id="multiplot-sub-tab"></a>

### 9.1 Multiplot sub-tab

This tab allows users to specify parameter values for generating several consecutive simulations. To simulate a family of curves, you should tick the “**Plot family of curves**” field, set the parameter which value should vary from curve to curve and click the “**Run**” button in one of the following tabs: “**ODE solver**”, “**Explicit solver**” or “**Implicit** **solver**”. As a result you will obtain a family of curves.

![DBSolve Optimum illustration](img/figures/manual-53.png)

Settings of “**Multiplot**” tab:

- Ticking ”**Plot family of curves**” switches ON the possibility to simulate several curves
- “**Variable**” specifies identifier of the parameter for variation
- The “**Value**” field specifies the initial value of the parameter for variation. Clicking “**Evaluate**” button results in automatic identification of the value of the parameter as specified in **“Initial values”** window.
- **“Sign**” field specifies arithmetic operation (+,-,\*,/) which should be applied to calculate a set of consecutive values of the varied parameter.
- **“Step**” specifies step size for operations “+”,”-“ or factor for multiplication/division for “\*”,”/” operation.
- “**Times**” field specifies how many times the operation defended in the “Sign” field should be applied to the initial value of the parameter.
- Ticking “**ON curve experimental data in evaluation**” and specifying the number of the experimental dataset in the field nearby results in plotting the indicated set of experimental data along with simulated curves.
- Ticking “**Keep previous curves**“ allows you to keep the previously generated graphs in the plot when the next simulation is performed.

<a id="report-sub-tab"></a>

### 9.2 Report sub-tab

This tab allows you to control the output of simulations to a text file and specify a number of other auxiliary settings. If you indicate the variable identifiers in the “**Variables for output**” table and tick corresponding “**Plot**” fields, this will result in plotting of the variables. For simulations executed in the framework of “**Parameter scan**” technique (see description above) all variables specified in the “**Variables for output**” table are included in the output file specified in **“Parameter scan”** tab.

![DBSolve Optimum illustration](img/figures/manual-54.png)

Settings of “**Report**” tab:

If the file with the same name already exists in the folder it will be overwritten with the file generated as output of simulations. To save the results of previous simulations you should rename the output file or move it to other folder.

“**Export data to file**” section

- “**Variables for output**” table specifies the names of the objects which values calculated in the simulation process should be recorded in the output file.
- Ticking corresponding “**Plot**” fields results in graphical output of simulation results for the selected variables/functions.
- Ticking “**File output**” switches ON the output of the specified variables/functions to a text file (except for “**Parameter scan**” methods).
- “**File name**” field allows you to specify a name for the output file (except for “Parameter scan” methods). The file is created in the folder where the model file is located.

- “**Settings**” section
  - Ticking the **“Switch off “non negative check”** field results in switching OFF the non-negative check for all model variables.
  - Ticking the “**Messages**“ field switches ON the output of information messages in the “**Messages**” window.
  - Ticking “**Change initial point after Run**” field results in changing the initial point.
  - Ticking “**Calculate control coefficients**” field allows calculation of the control coefficients in the process of simulation

> Clicking “**Show variables**” button creates the table where current values of all variables are displayed:
>
![DBSolve Optimum illustration](img/figures/manual-55.png)

<a id="settings-of-dbsolve-tools-preferences"></a>

## 10 Settings of DBSolve: Tools → Preferences

“**Preferences**“ window can be opened in the “**Main**” menu via choosing “**Tools → Preferences**”. Below you can find description of the settings located in the “**Preferences**“ window.

- “**Temp directory”** field specifies the name for the folder where all temporary DBSolve files are located.
- “**Max dimensions for network**” field specifies the maximal possible number of the processes included in the model.
- “**Max dimension for solvers**” field specifies the maximal possible number of the model variables.
- ”**Default font**” field specifies the type and size of the default font.
- ”**Fixed width font**” field specifies the type and size of the current font.

![DBSolve Optimum illustration](img/figures/manual-56.png)

<a id="supplementary-1.-examples-of-models-considered-in-the-practical-guide"></a>

## Supplementary 1. Examples of models considered in the practical guide

<a id="example1.slv"></a>

### Example1.slv

The model encoded in the file describes an open system of chemical reactions located in one compartment. Model includes 4 processes and 4 variables (A, B, C, D) which correspond to concentrations of the substances. Rate equations of the processes V<sub>1</sub>, V<sub>2</sub> and V<sub>out</sub> obey mass action law. V<sub>in</sub> is constant input rate of the substance *A* into the system.

**Scheme of the model**

![Scheme of the model](img/figures/example1-reaction-scheme.png)

**RCT**

```text
V_in: =A;// in case of influx the left part of the equation is empty
V1: A+C=B+D;
V2: D=C;
V_out: B=;// in case of efflux the right part of the equation is empty
```

**RHS**

```text
//! Pools
D=-C+Pool[1];// for D
//! Volume of compartments
//! Compound administration
//! Rate laws
//!!V_in
V_in=k1;
//!!V1
V1=k2*A*C;
//!!V2
V2=k3*D;
//!!V_out
V_out=k4*B;
//! Differential equations
//for A
F[1]=V_in-V1;
//for C
F[2]=-V1+V2;
//for B
F[3]=V1-V_out;
//for D
F[4]=V1-V2;
//! Explicit functions
```

**Initial Values**

```text
//! Data comments
//! Compound administration
//! Compound action on target
//! Auxiliary parameters
//! Compartment volumes
Default=1.000000e+00;
//! Initial concentrations
A=1.898501e+00;
C=1.490793e+00;
B=1.300637e+00;
D=1.234049e+00;
//! Kinetic parameters
k1=1.944853e+00;//V_in
k2=1.931480e+00;//V1
k3=1.738867e+00;//V2
k4=1.541431e+00;//V_out
//! Buffered concentrations
//! Parameters for fitting
//! Pools initial
Pool[1]=D+C;
```

![DBSolve Optimum illustration](img/figures/manual-57.png)

<a id="example2.slv"></a>

### Example2.slv

The model encoded in the file describes a single reaction system which rate law corresponds to the Hill equation.

**RHS**

```text
//! Pools
P=-S+Pool[1];// for P
//! Volume of compartments
//! Compound administration
//! Rate laws
//!!v1
v1=Vmax*S^h/(Km^h+S^h);
//! Differential equations
//for S
F[1]=-v1;
//for P
F[2]=v1;
//! Explicit functions
```

**Initial Values**

```text
//! Data comments
//! Compound administration
//! Compound action on target
//! Auxiliary parameters
//! Compartment volumes
//! Initial concentrations
S=0.01;
P=0;
//! Kinetic parameters
Vmax=10;//v1
Km=0.5;
h=3.2;
//! Buffered concentrations
//! Parameters for fitting
//! Pools initial
Pool[1]=P+S;
```

<a id="example3.slv"></a>

### Example3.slv

The model encoded in the file describes glyoxilate bypass of the Krebs cycle of Micobacterium Tuberculosis. Glyoxilate pathway (glyoxylate bypass) includes the processes catalyzed be the following enzymes: isocitrate lyase (ICL) and malate synthase (MS). This model has bifurcation points and, consequently, is designed to exemplify simulations in the framework of “**Bifurcation**” tab.

**Scheme of the model:**

![Scheme of the model](img/figures/manual-58.png)

**RHS**

```text
//! Pools
CoA=-AcCoA+Pool[1];// for CoA+AcCoA
//! Rate laws
//i_isl=P[1];
//i_ms=P[2];
V[1]=Vm_1*(OA*AcCoA-ICit*CoA/Keq_1)/(Km_OA_1+OA+(Km_OA_1/Km_ICit_1)*ICit);
V[2]=(1-i_icl/100)*Vm_2*(ICit-Suc*GlOx/Keq_2)/(Km_ICit_2+ICit)/(1+Suc/Ki_Suc_2)/(1+Mal/Ki_Mal_2);
V[3]=(1-i_ms/100)*Vm_3*(GlOx*AcCoA-Mal*CoA/Keq_3)/(Km_GlOx_3+GlOx+(Km_GlOx_3/Km_Mal_3)*Mal);
V[4]=Vm_4*(Mal*NAD-OA*NADH/Keq_4)/(Km_Mal_4+Mal+(Km_Mal_4/Km_OA_4)*OA);
V[5]=Vm_5*ICit*NADP/(Km_ICit_5+ICit)/(1+GlOx/Ki_GlOx_5)/(1+OA/Ki_OA_5);
V[6]=k6*CoA;
V[7]=Vm_7*(Suc-Mal/Keq_7)/(Km_Suc_7+Suc+(Km_Suc_7/Km_Mal_7)*Mal);
V[8]=k8*Suc;
//! Differential equations
//for ICit
F[1]=V[1]-V[2]-V[5];
//for GlOx
F[2]=V[2]-V[3];
//for Mal
F[3]=V[3]-V[4]+V[7];
//for OA
F[4]=-V[1]+V[4];
//for Suc
F[5]=V[2]-V[7]-V[8];
//for AcCoA
F[6]=-V[1]-V[3]+V[6];
//for CoA
F[7]=V[1]+V[3]-V[6];
//! Explicit functions
```

**Initial values**

```text
//! Data comments
//! Compound administration
//! Compound action on target
//! Auxiliary parameters
//! Compartment volumes
//! Initial concentrations
ICit=1;
GlOx=1;
Mal=1;
OA=1;
Suc=1;
AcCoA=2;
CoA=1;
//! Kinetic parameters
//*********************************
i_icl=55.5;//0;
i_ms=80;//0;
//*********************************
Vm_1=50;// fp
Keq_1=10;//fp
Km_OA_1=0.04;// ec
Km_ICit_1=1;//fp
//********************************
Vm_2=30;
Keq_2=10;
Km_ICit_2=0.145;
Ki_Suc_2=5;
Ki_Mal_2=5;
//********************************
Vm_3=50;//fp
Keq_3=10;//fp
Km_GlOx_3=0.02;
Km_Mal_3=1;//fp
//********************************
Vm_4=50;//fp
Keq_4=10;//fp
Km_Mal_4=0.3;//ec
Km_OA_4=0.06;//ec
//********************************
Vm_5=14;//70
Km_ICit_5=0.07;
Ki_GlOx_5=0.5;//fp
Ki_OA_5=0.5;//fp
//**********************************
k6=10;//10;//fp
//*********************************
Vm_7=20;//fp
Keq_7=1;//fp
Km_Suc_7=0.2;//fp
Km_Mal_7=0.1;//fp
//***********************************
k8=5;//5;//fp
//! Buffered concentrations
NAD=2;
NADH=1;
NADP=2;
//! Parameters for fitting
i_icl=49;
i_ms=70;
//
i_ms=0;
i_icl=30.7;
ICit=1.044872e+00;
GlOx=9.845177e-01;
Mal=1.039410e+00;
OA=1.300135e+00;
Suc=1.503710e+00;
AcCoA=4.442447e-01;
CoA=2.240200e+00;
//! Pools initial
//Pool[1]=3;//CoA+AcCoA
Pool[1]=CoA+AcCoA;
```

<a id="example4.slv"></a>

### Example4.slv

The model encoded in the file describes a one-compartment pharmacokinetic model with oral administration of a drug. Elimination of the drug from the central compartment is described in accordance with Michaelis-Menten equation. The model includes a periodic event that consists in the addition of *DoseF* value to the variable *C0* every 24 hours.

Compartments of the model are set in the following manner:

![DBSolve Optimum illustration](img/figures/manual-59.png)

![DBSolve Optimum illustration](img/figures/manual-60.png)

The event describing periodic changes in the variable *С0* is defined in the following way:

![DBSolve Optimum illustration](img/figures/manual-61.png)

**RHS**

```text
//! Rate Laws
DoseF=Dose*F;
//!!vabs
vabs=Default*(kabs*C0);
//!!vel
vel=Vd*(kcat*C1/(Km+C1));
//! Differential Equations
//for C0
F[1]=(-vabs)/Default;
//for C1
F[2]=(vabs-vel)/Vd;
//! Explicit Functions
// Explicit Functions text
```

**Initial Values**

```text
//! Data comments
//! Compartments volumes
Default=1; // {--}
Vd=9; //{L}
F=0.72;
//! Initial concentration
Dose=5; // {umole}
T=24;
C0=0; // {umole}
C1=0; // {uM}
//! Kinetic parameters
kabs=4; // {hr-1}
kcat=0.8; // {uM/hr}
Km=5; // {uM}
```

<a id="supplementary-2.-model-format"></a>

## Supplementary 2. Model format

<a id="format-of-rct-file"></a>

### Format of RCT file

RCT file is used to create a model based on the list of chemical reaction. It is especially useful for designing the models with large stiochiometry matrix or for creating sub-versions of the existing models via modifying/adding some stoichiometric data (for example, introducing new variables or new reactions). RCT file describes the stoichiometry of the system in the following format.

Each line of the RCT file specifies one reaction in the following way:

V: N1\*A+N2\*B+… = N3\*C+N4\*D+…,

This is a stoichiometric equation for the reaction “*V”*, where “*V*” is the identifier of the reaction rate; A,B and C,D are identifiers for the reaction substrates and products, correspondingly. N1,…,N4 are stoichiometric coefficients (integer numbers). If the reaction describes the input of a substance the left part of stoichiometric equation is empty. If reaction describes dissapearance/degradation of a substance, the right part of the stoichiometric equation is empty.

For example, RCT file of the model encoded by [Example1.slv](#example1.slv) is presented below:

```text
V_in: =A;// if influx viewed, the left part of the equation is empty
V1: A+C=B+D;
V2: D=C;
V_out: B=;// if outflux viewed, the right part of the equation is empty
```

In this model there are 4 variables (A,B,C,D) and 4 reactions (V_in, V1,V2,V_out). The second and the third lines of the RCT file describe the reactions with both substrates and products in place. The first line describes an input reaction (the left part of the corresponding equation is left empty) and the fourth line describes a degradation reaction (the right part of the corresponding equation is empty).

<a id="syntax-markup-of-rhs-and-initial-values"></a>

### Syntax markup of RHS and Initial values

To facilitate encoding and editing the models the DBSolve has syntax markup which is not taken into account in simulations. This syntax markup provides comfortable navigation through the model code in terms of the hierarchical structure which is reflected in the navigation panel as references to the corresponding sections of the code. When model is created the standard navigation structure is created automatically.

When simulation starts, the code of “**Initial value**” window is primarily processed and then the code of “**RHS**” window is processed. This means that values of parameters specified in “**Initial value**” window can be overwritten with those indicated in “**RHS**” window.

**Key syntax elements**

- Identifier of variable, parameter, reaction rate or function can include letters, numbers and «\_» symbol.
- One-line comment is started from «//» symbol. Any piece of code can be commented by inserting it between «/\*» and «\*/» symbols.
- Any executable line of the model code must be ended by «;» symbol.
- Hierarchical structure of the model code can be defined as follows:

    ```text
    //! “Title1” is the title of the first level
    //!! Title2 is the title of the second level
    //!!! Title3 is the title of the third level
    …
    ```

**Automatically created elements of “RHS” syntax markup**

- “**Pools**” is the section describing the structure of mass conservation laws (Pools)
- “**Volume of compartments**” is the section describing the expressions for compartment volumes
- “**Rate laws**” is the section describing the rate laws expressions
- “**Differential equations**” is the section describing right hand sides of differential equations in terms of the rate laws
- “**Explicit functions**” is the section describing the expressions for explicit functions

![DBSolve Optimum illustration](img/figures/manual-62.png)

**Automatically created elements of “Initial value” syntax markup**

- “**Data comments**” is the section for comments to experimental data
- “**Compound action on target**” is the section for initializing the parameters responsible for binding of drug/inhibitors to target
- “**Auxiliary parameters**” is the section for initializing any auxiliary parameters
- “**Compartment volumes**” is the section for initializing the compartment volumes
- “**Initial concentrations**” is the section for initializing the initial values of variables
- “**Kinetic parameters**” is the section for initializing the parameters within reaction rate laws
- “**Buffered concentrations**” is the section for initializing the concentrations of the substances which are not the variables of the model
- “**Parameters for fitting**” is the section for indicating current values for fitted parameters
- “**Pools initial**” is the section for initializing the Pool values

![DBSolve Optimum illustration](img/figures/manual-63.png)

<a id="supplementary-3.-algorithms-and-equations-used-in-dbsolve-optimum"></a>

## Supplementary 3. Algorithms and equations used in DBSolve Optimum

<a id="algorithm-for-ode-system-numerical-solution"></a>

### Algorithm for ODE system numerical solution

To solve ODE system numerically the DBSolve Optimum uses LSODE (Livermore Solver for Ordinary Differential Equations) algorithm with adaptive step of integration [\[2\]](#supplementary-4.-other-information).

<a id="local-control-coefficients"></a>

### Local control coefficients

**Simple form of control coefficient**

Control coefficient of function *Y* with respect to parameter *p* is defined as

$$
Sensitivity = \frac{\partial Y}{\partial p}
$$

where *Y* is a variable or function of variables (specified in “**Variable – X”** field), p is parameter (specified in “**Parameter”** field). To calculate the derivative DBSolve uses the following approach:

$$
Sensitivity \approx \frac{\mathrm{\Delta}Y}{\mathrm{\Delta}p}
$$

where $$\mathrm{\Delta}p$$ is a small perturbation of the parameter *p* (calculated as the value of **“Parameter deviation**” field multiplied by the value in **“Parameter”** field), $$\mathrm{\Delta}Y$$ is the difference between variable/function value calculated at *p* and $$p + \mathrm{\Delta}p$$.

**Logarithmic control coefficient**

$$
Sensitivity = \frac{\partial\ln(Y)}{\partial\ln(p)} = \frac{\frac{\partial Y}{Y}}{\frac{\partial p}{p}},
$$

where *Y* is a variable or function of variables (specified in “**Variable – X”** field), p is parameter (specified in “**Parameter”** field). To calculate the derivative DBSolve uses the following approach:

$$
Sensitivity \approx \frac{\frac{\mathrm{\Delta}Y}{Y}}{\frac{\mathrm{\Delta}p}{p}},
$$

where $$\mathrm{\Delta}p$$ is a small perturbation of the parameter *p* (calculated as the value of **“Parameter deviation**” field multiplied by the value in **“Parameter”** field), $$\mathrm{\Delta}Y$$ is the difference between variable/function values calculated at *p* and $$p + \mathrm{\Delta}p$$.

<a id="optimization-algorithm-of-hooke-jeeves"></a>

### Optimization algorithm of Hooke-Jeeves

An modified version of optimization algorithm of Hooke-Jeeves \[3\] is implemented in DBSolve. The differences (limitations or extensions) of the modified version of Hooke-Jeeves algorithm in comparison to the original one are summarized below:

- Modified algorithm includes possibility to use constraints on parameter values. These constraints are specified in “**Fitter → Main → Set fitted parameters → Minimum\Maximum”**. In the parameter space outside the range indicated in the columns the search of the optimal parameter values is not conducted.
- Modified algorithm provides possibility to conduct search for optimal parameter values in logarithmic space. The logarithmic search is specified by option “**Fitter → Main → Set fitted parameters → Log”**. If the option is switched ON then the search is conducted only for positive values of the parameter regardless of the values indicated in the “**Minimum**” field.
- The original criterion for fitting termination based on the number of steps (executed by the algorithm) with decreasing step size was replaced with another termination criterion based on the minimal step value (“**Minimum step”**).
- An additional new criterion of fitting termination was implemented. This criterion, based on the minimal sensitivity of the objective function the fitted parameter (“**Minimum F\[0\] sensitivity”**), allows user to complete the fitting procedure even if the fitted parameter set includes a number of insensitive parameters.
- Modified algorithm includes possibility to use consecutive one-directional local search of parameters instead of all directional search. This mode of the modified algorithm can be enabled in ”**Fitter → Advanced options → Find best local”.** When the mode is switched OFF the algorithm stops the local search once it finds the point (in parameter space) with a lower objective function value than that in the central point.
- Modified algorithm includes possibility to move along a diagonal if the local search identifies several points (in parameter space) with the lower objective function value than that in the central point. This mode of the algorithm can be switched ON by ticking “**Fitter → Advanced options → On diagonal step”**.

> Below we indicate the choice of settings that allow user to implement fitting procedure in accordance with the original Hooke-Jeeves algorithm:

- Extremely wide intervals for possible values of fitted parameters should be specified in the fields “**Fitter → Main → Set fitted parameters → Minimum\Maximum”**, for example *(-1e12; 1e12)*.
- “*0*” values for all fitted parameters should be indicated in the fields “**Fitter → Main → Set fitted parameters → Log”.**
- Value “*-1*” in the field “**Minimum F\[0\] sensitivity**“ should be specified
- Tick the field “**Fitter → Advanced options → Find best local“**
- Keep the field “**Fitter → Advanced options → On diagonal step**” empty .

<a id="description-of-possible-types-of-objective-function"></a>

### Description of possible types of Objective Function

For fitting the experimental data with different types of measurement errors the DBSolve Optimum allows user to choose the type of the objective function (F\[0\]). F\[0\] consists of partial discrepancies calculated individually for each set of experimental data. The set of experimental data is represented either by a set of points measured in a single experiment or by an experimentally measured curve.

**Partial discrepancy of j-th set of experimental data**

Partial discrepancy is calculated on the basis of the following values: $${\hat{y}}_{ij}$$ (experimentally measured values of variable/function “*y*“ specified in j-th column of the table in “**Experimental Data**” tab), $$y_{ij}$$ (calculated values of variable/function “*y*“ corresponding to those specified in j-th column of the table of “**Experimental Data**” tab), $$weight_{ij}$$ (weight of each experimentally measured point included in j-th column of the table of “**Experimental Data**” tab). Here, “*i”* is the index of the point in j-th experimental set, “*j”* is the index of the experimental set.

DBSolve Optimum offers a choice of 4 different types of expressions for calculating partial discrepancy. Each particular type of the discrepancy can be chosen on the basis of settings in **Fitter → Advanced options → Objective function** section in the way indicated below:

1.  Absolute = *ON*, Square = *ON*. → $$OFV_{j} = \sum_{i}^{}{\left( {\hat{y}}_{ij} - y_{ij} \right)^{2} \bullet weight_{ij}}$$
2.  Absolute = *OFF*, Square = *ON*. → $$OFV_{j} = \sum_{i}^{}{\left( \frac{ {\hat{y}}_{ij} - y_{ij}}{ {\hat{y}}_{ij}} \right)^{2} \bullet weight_{ij}}$$
3.  Absolute = *ON*, Square = *OFF*. → $$OFV_{j} = \sum_{i}^{}{\left\lvert {\hat{y}}_{ij} - y_{ij} \right\rvert \bullet weight_{ij}}$$
4.  Absolute = *OFF*, Square = *OFF*. → $$OFV_{j} = \sum_{i}^{}{\left\lvert \frac{ {\hat{y}}_{ij} - y_{ij}}{ {\hat{y}}_{ij}} \right\rvert \bullet weight_{ij}}$$

To calculate the value of partial discrepancy for the j-th experimental set (OFV<sub>j</sub>) it is necessary to sum up the deviations of calculated values from experimentally measured ones for all points of the j-th set.

**OF calculation**

Expression for calculating the Objective Function Value (OFV) is formulated based on partial discrepancies OFV<sub>j</sub>, sum of the weights of points and the value $$Include_{j}$$ specified in the field **Experimental data → Include** for each set of experimental data.

Depending on the value specified in “$$Include_{j}$$“ field partial discrepancy for each (j-th) set of experimental data is transformed into following expression:

1.  If $$Include_{j} = 0\ OR\ \sum_{}^{}{weight_{ij}} = 0$$ → $$OFV_{j}' = 0$$.
2.  If $$Include_{j} = 1$$ → $$OFV_{j}' = OFV_{j}$$.
3.  If $$Include_{j} = 2$$ AND $$\sum_{}^{}{weight_{ij}} \neq 0$$ AND $$OFV_{j} \neq 0$$ → $$OFV_{j}' = \sum_{}^{}{weight_{ij}} \bullet \ln\left( OFV_{j} \right)$$.
4.  If $$Include_{j} = 2$$ AND $$\sum_{}^{}{weight_{ij}} \neq 0$$ AND $$OFV_{j} = 0$$ → $$OFV_{j}' = - 1e200$$ (penalty value for overfitting).

OFV is calculated as the sum of all transformed partial discrepancies:
$$
OFV = \sum_{j}^{}{OFV_{j}'}
$$

<a id="bootstrapping-algorithm"></a>

### Bootstrapping algorithm

Algorithm of nonparametric bootstrapping is implemented. Brief description of the algorithm is presented below:

- On the basis of the set of experimental data available for fitting procedure (in “**Experimental data**” tab) the set of experimental points is randomly generated. This randomly generated data set includes the same number of experimental points as the original dataset. To generate the random set of experimental points “sampling with replacement” method is applied, i.e. it is possible to choose one point several times. Selection of points for each dataset is performed independently.
- Model is fitted against the randomly generated dataset. The fitted parameters for fitting are specified in “**Fitter“** tab.
- The objective function value and the values of fitted parameters are saved and then displayed in the output file
- All previous steps are repeated the number of times indicated in the field “**Bootstrapping count”.**

As a result of using the algorithm you can obtain a set of objective function values and corresponding parameter sets. Bootstrapping results can be used for estimation of the confidential intervals for model parameters and confidential bands of model output functions.

<a id="supplementary-4.-other-information"></a>

## Supplementary 4. Other information

<a id="glossary"></a>

### Glossary

**ODE system** is system of ordinary differential equations.

**Stoichiometry matrix** is a matrix of stoichiometry coefficients. This matrix is used to create a model. The matrix can be completed manually or generated on the basis of RCT file.

**RHS** is the right-hand side of ODE system. In the framework of DBSolve the expressions for right hand sides are specified in the “**RHS**” window.

**Initial values** section is initial values of model variables. In DBSolve the values of model variables are specified in the “**Initial values**” window.

**Event** is instantaneous or periodic change in the value of variable or parameter at specified moments of time.

**Simulation** is the process of calculation of model variables/functions resulted from changes in the values of independent variable (usually time) or parameter.

**Identifier** is a unique name of the variable, parameter or function of a model. Upper and lower case letters of Latin alphabet (case insensitive!), numbers and symbol “\_” can be used in identifiers.

**Model variable** is a quantity which value is determined by the solution of the ODE system. Variable is specified by its identifier (name). Initial value of the variable should be specified in the “**Initial values**” window.

**Parameter** is a constant quantity which does not change with time (except for the changes identified by events). Parameter value should be indicated in the “**Initial values**” window.

**Function of a model** is determined by an explicit expression in the “**RHS**” window. This expression can include variables, parameters, mathematical functions and other functions of the model.

**RSS** is the residual sum of squares between calculated and experimental values. RSS is used in the expression for objective function.

**Fitting** is the process of identification of model parameters against specified set of experimental data based on minimization of an objective function.

**Parameter scan** is the execution of multiple simulations on the basis of specified sets of model parameter values. Results of the simulations are presented in an output file.

**Nonparametric bootstrapping** is a method of estimating the statistics of probability distributions based on the multiple generation of pseudo-samples from the original dataset using the Monte-Carlo procedure.

**Bifurcation** is a qualitative change in the structure of phase space of ODE system resulted from changes in some parameter.

**Fold bifurcation** is the bifurcation the consists in merging of two steady states (stable and unstable) of an ODE system into a single one followed by its disappearance.

**Hopf bifurcation** is the bifurcation when a stable steady state of the ODE system loses its stability and a stable “limit cycle” appears nearby.

**Flip (period-doubling) bifurcation** is the bifurcation when the period of a “limit cycle” is doubled.

<a id="authors-of-the-practical-guide"></a>

### Authors of the practical guide

- Aleksey Alekseev
- Evgeny Metelkin
- Oleg Demin
- Galina Lebedeva

<a id="literature-cited"></a>

### Literature cited

1.  *Gizzatkulov, NM. et al.* DBSolve Optimum: a software package for kinetic modeling which allows dynamic visualization of simulation results. BMC Systems Biology 2010, 4:109 <http://www.biomedcentral.com/1752-0509/4/109>
2.  *Hindmarsh, A. C.*, “ODEPACK, A Systematized Collection of ODE Solvers," in Scientific Computing, R. S. Stepleman et al. (eds.), North-Holland, Amsterdam, 1983 (vol. 1 of IMACS Transactions on Scientific Computation), pp. 55-64
    <http://computation.llnl.gov/casc/nsde/pubs/u88007.pdf>

3.  Hooke, R., Jeeves, T.A. "Direct search" solution of numerical and statistical problems. *Journal of the Association for Computing Machinery (ACM)* , 1961, **8** (2): 212–229
    <http://dx.doi.org/10.1145%2F321062.321069>

<script defer src="https://cdn.jsdelivr.net/npm/mathjax@3.2.2/es5/tex-chtml.js"></script>
