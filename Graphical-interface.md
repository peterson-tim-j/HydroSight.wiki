## Overview
The graphical user interface (GUI) for HydroSight provides an efficient means to build a wide range of groundwater time-series models without knowledge of Matlab programming or a copy of Matlab. It comprises of two independent modules:
* Data Preparation: a data analysis and outlier detection module for detecting and removing erroneous water level observations prior to time-series modelling.
* Time-series Modelling: a time-series modelling module for simulating hydrographs and, for example, decomposition of the hydrographs to drivers.

## The Graphical Interface
The GUI consists of the following tabs. Depending upon what you want to do, only some of the tabs may be required: 

* [Project Description](https://github.com/peterson-tim-j/HydroSight/wiki/Project-description): optional step to record the project title and description.
* [Data Preparation](https://github.com/peterson-tim-j/HydroSight/wiki/Date-preparation):  a data analysis and outlier detection module for detecting and removing erroneous water level observation. This analysis can be undertaken independent of the following tabs.
* [Time-series Model Construction](https://github.com/peterson-tim-j/HydroSight/wiki/Model-construction): the time-series module for inputting data and defining the model structure.
* [Time-series Model Calibration](https://github.com/peterson-tim-j/HydroSight/wiki/Model-Calibration): the time-series module for calibrating the constructed models.
* [Time-series Model Simulation](https://github.com/peterson-tim-j/HydroSight/wiki/Model-simulation): the time-series module to use a calibrated model for scenario investigations or hydrograph interpolation or extrapolation.

## In-built Help
The GUI also has built in help. Aspects of this help are summarised below and shown within the following figure. 
* tool-tips are provided within most sections of the GUI. 
* transfer function noise models (TFN) sub-functions show a summary pane describing the function (see bottom-right of screenshot).
* example TFN models can be loaded from the GUI menu.