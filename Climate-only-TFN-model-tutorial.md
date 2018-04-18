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
   * The head file data column _BoreID_ allows multiple bores to be within a single file. This file has two bores listed.
   * The head data can be of an irregular monitoring frequency.
   * The water level observations must be an elevation, not depth.




* **observed head **: The [head data file]()



## Building the Model

## Calibrating the Model

## Assessing the Model Calibration

## Model Simulations
