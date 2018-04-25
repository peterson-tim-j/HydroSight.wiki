## Overview
This page details the [TFN](https://github.com/peterson-tim-j/HydroSight/wiki/Transfer-function-noise-(TFN)-model) forcing transformation function named _climateTransform_soilMoistureModels_2layer_. It is identical to the one layer model [_climateTransform_soilModels_](https://github.com/peterson-tim-j/HydroSight/wiki/Soil-moisture-model) but it has a second deeper soil store whereby the free-drainage from the upper store drains into the deeper store and the maximum ET from the deep store equal the PET minus the shallow store ET. Like the one layer soil model, the two layer and can be used to simulate land cover change. Below are the following sections explaining aspects of the model different or additional to the one layer model:

* [Soil Moisture Equation](https://github.com/peterson-tim-j/HydroSight/wiki/Soil-moisture-model-(2-layers)#soil-moisture-equation)
* [Soil Moisture Model Parameters](https://github.com/peterson-tim-j/HydroSight/wiki/Soil-moisture-model-(2-layers)#soil-moisture-model-parameters)
* [Soil Moisture Fluxes](https://github.com/peterson-tim-j/HydroSight/wiki/Soil-moisture-model-(2-layers)#soil-moisture-fluxes)
 
## Soil Moisture Equation
The soil moisture model can be used to simulate one soil moisture profile or two parallel soil moisture profiles, which each represent different land cover types and can be used to simulate land cover change. Below is a diagram illustrating the one profile model (left) and the two parallel profile model; at the bottom of which is an equation showing how a flux from the two parallel deep stores are aggregated to a single flux.

![Soil moisture model diagram](https://user-images.githubusercontent.com/8623994/39227740-b2244d70-489d-11e8-8af2-d4207684726b.png)

The single profile soil moisture model is defined by the following two ordinary differential equations (extention of Kavetski et al. 2006). The first equation is for the upper store and the second for the deeper store: 

<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{dS}{dt}&space;=&space;P_{inf}&space;\left(1&space;-&space;\frac{S}{SMSC}\right)^\alpha&space;-&space;k_{sat}&space;\left(\frac{S}{SMSC}\right)^\beta&space;-&space;PET&space;\left(\frac{S}{SMSC}\right)^\gamma$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{dS}{dt}&space;=&space;P_{inf}&space;\left(1&space;-&space;\frac{S}{SMSC}\right)^\alpha&space;-&space;k_{sat}&space;\left(\frac{S}{SMSC}\right)^\beta&space;-&space;PET&space;\left(\frac{S}{SMSC}\right)^\gamma$" title="\frac{dS}{dt} = P_{inf} \left(1 - \frac{S}{SMSC}\right)^\alpha - k_{sat} \left(\frac{S}{SMSC}\right)^\beta - PET \left(\frac{S}{SMSC}\right)^\gamma$" /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{dS_{deep}}{dt}&space;=&space;k_{sat}&space;\left(\frac{S}{SMSC}\right)^\beta&space;-&space;k_{sat,deep}&space;\left(\frac{S_{deep}}{SMSC_{deep}}\right)^{\beta_{deep}}&space;-&space;\left(PET-\left(\frac{S}{SMSC}\right)^\gamma\right)&space;\left(\frac{S_{deep}}{SMSC_{deep}}\right)^\gamma$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{dS_{deep}}{dt}&space;=&space;k_{sat}&space;\left(\frac{S}{SMSC}\right)^\beta&space;-&space;k_{sat,deep}&space;\left(\frac{S_{deep}}{SMSC_{deep}}\right)^{\beta_{deep}}&space;-&space;\left(PET-\left(\frac{S}{SMSC}\right)^\gamma\right)&space;\left(\frac{S_{deep}}{SMSC_{deep}}\right)^\gamma$" title="\frac{dS_{deep}}{dt} = k_{sat} \left(\frac{S}{SMSC}\right)^\beta - k_{sat,deep} \left(\frac{S_{deep}}{SMSC_{deep}}\right)^{\beta_{deep}} - \left(PET-\left(\frac{S}{SMSC}\right)^\gamma\right) \left(\frac{S_{deep}}{SMSC_{deep}}\right)^\gamma$" /></a>

The two layer model has a number of assumptions adopted:
* evaporation can occur from the shallow and deep stores, but the evaporative potential from the deep store is reduced to account for evaporation from the shallow store.
* The power term for the evaporation, _γ_, is assumed to be identical in each layer.
* soil water can only drain from the shallow to the deep layer. The shallow layer cannot uptake water from the deep layer.

The equations contains two state variable and requires the input of two daily meteorological time series. For the two profile model, both profiles are simulated using the above equation. The only difference between the non-tree and tree profiles is that the soil moisture capacity of the shallow and deep stores can differ because the soil moisture capacity of the tree store is defined by separate parameters, _SMSC<sub>trees</sub>_ and _SMSC<sub>trees,deep</sub>_. The table below details each of the equation variables that are addition to that of the one store model [_climateTransform_soilModels_](https://github.com/peterson-tim-j/HydroSight/wiki/Soil-moisture-model#soil-moisture-equation).

| Equation Variable | Description |
|------------------|----------------------|
|_S<sub>deep</sub>_|The deep layer soil moisture at time _t_ [L]. The units are those of the input precipitation. In solving the differential equation, the initial value equals _SMSC<sub>deep</sub>_ * _S<sub>deep,initialfrac</sub>_. The solver also applies the constraint 0<=_S<sub>deep</sub>_<=_SMSC<sub>deep</sub>_, which when _S<sub>deep</sub>_=_SMSC<sub>deep</sub>_, precipitation produces [saturated excess runoff](https://en.wikipedia.org/wiki/Surface_runoff).|
