## Overview
This page details the [TFN](https://github.com/peterson-tim-j/HydroSight/wiki/Transfer-function-noise-(TFN)-model) forcing transformation function named _climateTransform_soilMoistureModels_2layer_. It is identical to the one layer model [_climateTransform_soilModels_](https://github.com/peterson-tim-j/HydroSight/wiki/Soil-moisture-model/_edit) but it has a second deeper soil store whereby the free-drainage from the upper store drains into the deeper store and the maximum ET from the deep store equal the PET minus the shallow store ET. Like the one layer soil model, the two layer and can be used to simulate land cover change. Below are the following sections explaining aspects of the model different or additional to the one layer model:

* [Soil Moisture Equation](https://github.com/peterson-tim-j/HydroSight/wiki/Soil-moisture-model-(2-layers)#soil-moisture-equation)
* [Soil Moisture Model Parameters](https://github.com/peterson-tim-j/HydroSight/wiki/Soil-moisture-model-(2-layers)#soil-moisture-model-parameters)
* [Soil Moisture Fluxes](https://github.com/peterson-tim-j/HydroSight/wiki/Soil-moisture-model-(2-layers)#soil-moisture-fluxes)
 
## Soil Moisture Equation
The soil moisture model can be used to simulate one soil moisture profile or two parallel soil moisture profiles, which each represent different land cover types and can be used to simulate land cover change. Below is a diagram illustrating the one profile model (left) and the two parallel profile model; at the bottom of which is an equation showing how a flux from the two parallel deep stores are aggregated to a single flux.

![Soil moisture model diagram](https://user-images.githubusercontent.com/8623994/39227740-b2244d70-489d-11e8-8af2-d4207684726b.png)

The single profile soil moisture model is defined by the following ordinary differential equation (adapted from Kavetski et al. 2006): 

<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{dS_{deep}}{dt}&space;=&space;k_{sat}&space;\left(\frac{S}{SMSC}\right)^\beta&space;-&space;k_{sat,deep}&space;\left(\frac{S_{deep}}{SMSC_{deep}}\right)^{\beta_{deep}}&space;-&space;\left(PET-\left(\frac{S}{SMSC}\right)^\gamma\right)&space;\left(\frac{S_{deep}}{SMSC_{deep}}\right)^\gamma$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{dS_{deep}}{dt}&space;=&space;k_{sat}&space;\left(\frac{S}{SMSC}\right)^\beta&space;-&space;k_{sat,deep}&space;\left(\frac{S_{deep}}{SMSC_{deep}}\right)^{\beta_{deep}}&space;-&space;\left(PET-\left(\frac{S}{SMSC}\right)^\gamma\right)&space;\left(\frac{S_{deep}}{SMSC_{deep}}\right)^\gamma$" title="\frac{dS_{deep}}{dt} = k_{sat} \left(\frac{S}{SMSC}\right)^\beta - k_{sat,deep} \left(\frac{S_{deep}}{SMSC_{deep}}\right)^{\beta_{deep}} - \left(PET-\left(\frac{S}{SMSC}\right)^\gamma\right) \left(\frac{S_{deep}}{SMSC_{deep}}\right)^\gamma$" /></a>

The equation contains two state variable and requires the input of two daily meteorological time series. For the two store model both stores are simulated using the above equation. The only difference between the non-tree and tree stores is that the soil moisture capacity of the two stores can differ because the soil moisture capacity of the tree store is defined by a separate parameters, _SMSC<sub>trees</sub>_. The table below details each of the equation variables.
