## Overview
This tutorial presents the steps for build a time-series model of a groundwater hydrograph using a [transfer function noise model](https://github.com/peterson-tim-j/HydroSight/wiki/Transfer-function-noise-(TFN)-model) time-series models where the groundwater level elevation is only influenced by rainfall and evaporation. The tutorial uses data from an example model built into the _HydroSight_ [GUI](https://github.com/peterson-tim-j/HydroSight/wiki/Graphical-interface), specifically [Bourke Flat](https://goo.gl/maps/URsQA5iv5rL2). Follow this tutorial to build your own model using this data, or alternatively use the _HydroSight_ GUI example titled _TFN Model - Landuse change_ to inspect the complete model.

The major steps are:
1. preparing the input data;
2. building the TFN model;
3. calibrating the built model;
4. using the calibration results to assess the reliability of the model;
5. using the model to perform simulations.

In the following each of these steps is detailed.

## The input Data

The [TFN](https://github.com/peterson-tim-j/HydroSight/wiki/Transfer-function-noise-(TFN)-model) models require the following three input (.csv)[https://en.wikipedia.org/wiki/Comma-separated_values] files. See [Data Requirements](https://github.com/peterson-tim-j/HydroSight/wiki/Data-Requirements) for general format requirements. The tasks for this step are:

1. Download the zipped example data from [here](https://github.com/peterson-tim-j/HydroSight/files/1923129/climate_only_tutorial.zip).
2. Create a project folder on your computer.
3. Unzip the example data into your project folder.
4. Open each of the three (.csv)[https://en.wikipedia.org/wiki/Comma-separated_values] files within a spreadsheet and observe the following aspects of the _HydroSight_ data requirements:
   * The head file (obsHead.csv) data column _BoreID_ allows multiple bores to be within a single file. This file has two bores listed.
   * The head data can be of an irregular monitoring frequency.
   * The water level observations must be an elevation, not depth.
   * The water level observations start in 1983.
   * The forcing data file (forcing.csv) left three columns are _Year_, _Month_ and _Day_. The columns are essential and must be in this order and named as such. 
   * The forcing data file right three columns are _Rain_mm_, _FAO56_PET_mm_ and _Landuse_change_frac_. Theses columns can have any name and are the forcing data available for input to the time-series model.
   * The forcing data file has the following requirements: a daily time step, no time-step gaps and the first data point many years before the first water level observation, which in this tutorial is 1983.
   * The coordinates data file (coordinates.csv) must have the following three columns: _SiteID_, _Easting_ and _Northing_. The rows must list the location of all observation bores within the head .csv file and all columns within the forcing data .csv file and the _SiteID_ inputs must be identical to that within the respective files.
  * The coordinates file easting and northing is, currently, only used when modelling pumping drawdown. For climate only models the coordinates can be any number.
 








## Building the Model

## Calibrating the Model

## Assessing the Model Calibration

## Model Simulations
