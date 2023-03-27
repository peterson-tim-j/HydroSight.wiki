## Overview

This page details the [TFN](https://github.com/peterson-tim-j/HydroSight/wiki/Transfer-function-noise-(TFN)-model) forcing transformation function named _climateTransform_soilMoistureModels_. It is a generalised vertically lumped 1-D   soil moisture model. It is used to transform daily climate data for use in the transfer noise function groundwater time-series model, and can be used to simulate land cover change. Below are the following sections explaining the model:

* [Soil Moisture Equation](https://github.com/peterson-tim-j/HydroSight/wiki/Soil-moisture-model#soil-moisture-equation)
* [Soil Moisture Model Parameters](https://github.com/peterson-tim-j/HydroSight/wiki/Soil-moisture-model#soil-moisture-model-parameters)
* [Soil Moisture Fluxes](https://github.com/peterson-tim-j/HydroSight/wiki/Soil-moisture-model#soil-moisture-fluxes)
* [Simulating Land Cover Types](https://github.com/peterson-tim-j/HydroSight/wiki/Soil-moisture-model#simulating-land-cover-types)
 
Importantly, the soil moisture equation is a very simple water balance model. While it has been found to be effective in simulating groundwater level dynamics in Australia, it should not be relied upon to simulate runoff. Furthermore, the model does not currently account for irrigation - but which could be simulated by adding the irrigation depth to the precipitation input data..

## Soil Moisture Model Equations
The soil moisture model consists of equations for a single storage vadose zone, two parallel vadose zones (for simulating vegetation land cover change) and a snow melt model.

### Soil moisture storage
The soil moisture model can be used to simulate one soil moisture store or two parallel soil stores; which each represent different land cover types and can be used to simulate land cover change. Below is a diagram illustrating the one store model (left) and the two parallel store model; at the bottom of which is an equation showing how a flux from the two parallel stores is aggregated to a single flux.

![Soil moisture model diagram](https://user-images.githubusercontent.com/8623994/39183229-b06e1682-4802-11e8-932a-4ab3d608c7e0.png)

The single store soil moisture model is defined by the following ordinary differential equation (adapted from Kavetski et al. 2006): 

<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{dS}{dt}&space;=&space;P_{inf}&space;\left(1&space;-&space;\frac{S}{SMSC}\right)^\alpha&space;-&space;k_{sat}&space;\left(\frac{S}{SMSC}\right)^\beta&space;-&space;PET&space;\left(\frac{S}{SMSC}\right)^\gamma" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{dS}{dt}&space;=&space;P_{inf}&space;\left(1&space;-&space;\frac{S}{SMSC}\right)^\alpha&space;-&space;k_{sat}&space;\left(\frac{S}{SMSC}\right)^\beta&space;-&space;PET&space;\left(\frac{S}{SMSC}\right)^\gamma" title="\frac{dS}{dt} = P_{inf} \left(1 - \frac{S}{SMSC}\right)^\alpha - k_{sat} \left(\frac{S}{SMSC}\right)^\beta - PET \left(\frac{S}{SMSC}\right)^\gamma" /></a>

The equation contains one state variable and requires the input of two daily meteorological time series. For the two store model both stores are simulated using the above equation. The only difference between the non-tree and tree stores is that the soil moisture capacity of the two stores can differ because the soil moisture capacity of the tree store is defined by a separate parameters, _SMSC<sub>trees</sub>_. 

The figure below illustrates how the soil moisture ODE fluxes change with the relevant model parameters. Each plot is explained below:
* top-left plot shows how the infiltration capacity varies with soil moisture, whereby when the soil is dry all of the precipitation infiltrates. Conversely, when the soil is saturated, none of the precipitation infiltrates and it all runs off. When α is greater than one the infiltration declines rapidly with soil moisture. This relationship can be reproduced using the [Forcing Data tab](https://github.com/peterson-tim-j/HydroSight/wiki/Model-Calibration#assess-the-model-fluxes) and creating a scatter plot of _infiltration_fracCapacity_ against _SMS_pcnt_.  
* top-right plot shows how the infiltration capacity varies with soil moisture and the ε parameter (i.e. the fraction of the soil moisture capacity below which all precip. infiltrates). When ε equals 0.5, all precipitation infiltrates until the soil is 50% full, after which runoff commences. This relationship can be reproduced as per the top-left plot.
* bottom-left plot shows how recharge from out of the bottom of the soil layer varies with soil moisture (expressed as a fraction of the vertical conductivity, _K<sub>sat</sub>_). When β equals 8, recharge only begins once the soil moisture is at ~60% capacity. This results in episodic recharge events, rather than a more continuous recharge rate. This relationship can be reproduced using the [Forcing Data tab](https://github.com/peterson-tim-j/HydroSight/wiki/Model-Calibration#assess-the-model-fluxes) and creating a scatter plot of _drainage_ against _SMS_pcnt_.  
* bottom-right plot shows how soil evapotranspiration changes with soil moisture . When γ equals one the ET increases linearly with soil moisture. When γ is less than one the ET persists at a more constant and higher level, which is conceptualised as the vegetation trying to maintain a constant rate of water usage. This relationship can be reproduced using the [Forcing Data tab](https://github.com/peterson-tim-j/HydroSight/wiki/Model-Calibration#assess-the-model-fluxes) and creating a scatter plot of _evap soil_ divided by _PET_ against _SMS_pcnt_.  

![Soil model fluxes](https://user-images.githubusercontent.com/8623994/227758515-f4e4cf8a-9026-4e7b-aa29-d5597e3cbc25.svg)

### Snow melt
As of HydroSight version 1.4.1.4, a snow melt model was added to the soil model. The snow accumulation, ω, is defined as a function of the daily temperature, T; a threshold temperature for melting, _T<sub>melt</sub>_ and a degree-day-melt rate, D:

<img src="https://latex.codecogs.com/svg.image?\frac{\mathrm{d&space;\omega&space;}&space;}{\mathrm{d}&space;t}&space;=&space;\begin{cases}&space;&space;&space;&space;P,&&space;\text{if&space;}&space;T\leq&space;T_{melt}\\&space;&space;&space;&space;D&space;\left(T&space;-&space;T_{melt}&space;\right),&&space;\text{otherwise}\end{cases}" title="https://latex.codecogs.com/svg.image?\frac{\mathrm{d \omega } }{\mathrm{d} t} = \begin{cases} P,& \text{if } T\leq T_{melt}\\ D \left(T - T_{melt} \right),& \text{otherwise}\end{cases}" />

Using this snow accumulation equation, the liquid water _P<sub>liquid</sub>_ is equal to the melted snow plus the precipitation (when T > _T<sub>melt</sub>_):

<img src="https://latex.codecogs.com/svg.image?P_{liquid}&space;=&space;\begin{cases}&space;&space;&space;&space;0,&&space;\text{if&space;}&space;T\leq&space;T_{melt}\\&space;&space;&space;&space;D&space;\left(T&space;-&space;T_{melt}&space;\right)&space;&plus;&space;P,&&space;\text{otherwise}\end{cases}" title="https://latex.codecogs.com/svg.image?P_{liquid} = \begin{cases} 0,& \text{if } T\leq T_{melt}\\ D \left(T - T_{melt} \right) + P,& \text{otherwise}\end{cases}" />

## Model Variables
The table below details each of the equation variables for the above ODE..

| Equation Variable | Description |
|------------------|----------------------|
|_S_            |The soil moisture at time _t_ [L]. The units are those of the input precipitation. In solving the differential equation, the initial value equals _SMSC_* _S<sub>initialfrac</sub>_. The solver also applies the constraint 0<=_S_<=_SMSC_, which when _S_=_SMSC, precipitation produces [saturated excess runoff](https://en.wikipedia.org/wiki/Surface_runoff).|
|_t_            |Time [T]. The differential equation is solved in continuous time, but solutions are reported at the end of each day.|
|_P<sub>inf</sub>_|The precipitation available for infiltration [L/T]. That is, the minimum of the daily precipitation rate and the maximum infiltration rate, _k<sub>inf</sub>_. When _P_>_k<sub>inf</sub>_, [infiltration excess runoff](https://en.wikipedia.org/wiki/Surface_runoff) occurs.|
|_P_|The daily precipitation rate [L/T]. This should be the precipitation at a location thought to be driving the aquifer recharge.|
|_PET_|The daily areal potential evapotranspiration rate [L/T]. This should be the PET at a location thought to be influencing the recharge.|

## Model Input Timeseries Data
The soil moisture models requires a minimum two input timeseries forcing data. If the soil model is used to [simulate landcover change](https://github.com/peterson-tim-j/HydroSight/wiki/Soil-moisture-model#simulating-land-cover-types), then a third input timeseries is required. If snow accumulation and melt is included, then the daily mean temperature is also required.

All inputs should extend from years prior to the first groundwater level observation to at least the most recent water level observation (see [Data Requirements](https://github.com/peterson-tim-j/HydroSight/wiki/Data-Requirements) for details). Below is a summary of the data types.

| Input Timeseries Name | Description | Required?|
|------------------|----------------------|---|
|_precip_| Daily precipitation, ideally in units of mm/day.|Yes|
|_et_| Daily areal potential evapotranspiration, ideally in units of mm/day|Yes|
|_T_| Daily mean temperature, ideally in units of degree celsius|No|
|_TreeFraction_|A normalised valued (i.e. between zero and one) where zero denotes that the land type being simulated does not exists and one denotes that the land type being simulated is fully established. This input is only required if [simulate landcover change](https://github.com/peterson-tim-j/HydroSight/wiki/Soil-moisture-model#simulating-land-cover-types)|No|

## Model Parameters
The soil moisture can have a variable number of parameters to calibrate, with the minimum being only the parameter _SMSC_ must be calibrated. The other parameters can be fixed (i.e. not calibrated) or calibrated. This allows considerable flexibility in the complexity of the soil model. For example, fixing α to 0 simulates all precipitation < _k<sub>inf</sub>_ as being infiltrated. Alternatively, fixing α to 1 simulates infiltration as a function of catchment wetness so that as the catchment wets up, infiltration declines. This flexibility allows the user to explore hypothesis for the vadose zone mechanisms driving the observed groundwater level dynamics.

The soil moisture model also has parameters which do not appear in the above differential equation but do control the calculation of the fluxes from the model (denote by * in the table below). For example, the free-drainage may occur by soil matrix flow and preferential flow of runoff re-routed to recharge. 

The length units of all parameters are equal to that of the input precipitation and the time units are days. The parameter ranges have been developed for units of _mm_.

The table below details each parameter able to be controlled by the user, its physical range, the physical range when transformed to a scale amenable to efficient calibration (note, the transform was log10 and the transform range is only shown below for only those parameters that were transformed), transformed initial value and if it calibrated by default within the [_HydroSight_ GUI](https://github.com/peterson-tim-j/HydroSight/wiki/Graphical-interface).

| Param.| Description | Range <br/>(Transformed)| Default<br/> Value | Default <br/>Calibrated?| 
|------------------|-------------|----------------|-------------------|------|
|_SMSC_|The maximum soil moisture capacity [L] | 10<=_SMSC_<=1000 <br/>(1<=_SMSC_<=3)|2| Yes|
|_SMSC<sub>trees</sub>_|The maximum soil moisture capacity for the parallel soil model used to simulate trees [L] | 10<=_SMSC<sub>trees</sub>_<=2000 <br/>(1<=_SMSC_<= 3.3010)|2| No|
|_f<sub>tree area</sub>_<sup>*</sup>|The fraction of the parallel soil model used to simulate trees that contributes to the catchment total flux. This fraction can be conceptualised as the fraction of the catchment that has trees, with one minus the fraction can be conceptualised as the fraction not having trees. [L] | 0<=_f<sub>tree area</sub>_<=1|0.5| No|
|_S<sub>initialfrac</sub>_|The initial soil moisture [-], expressed as a fraction of _SMSC_.|_S<sub>initialfrac</sub>_<=1|0.5|No|
|_k<sub>inf</sub>_|The maximum daily infiltration rate [L/T].|10<_k<sub>inf</sub>_<=Inf|Inf| No|
|_k<sub>sat</sub>_|The maximum vertical soil conductivity [L/T] (i.e as saturation) | 10<=_k<sub>sat</sub>_<=10,000 <br/>(1<=_k<sub>sat</sub>_<=4)|1| Yes|
|f<sub>bypass</sub><sup>*</sup>| Fraction of runoff that goes to bypass drainage.|0<=f<sub>bypass</sub><=1|0|No|
|f<sub>interflow</sub><sup>*</sup>| Fraction of free drainage going to interflow.|0<=f<sub>interflow</sub><=1|0|No|
|α|Power term controlling the fraction of precipitation available for infiltration, which is conceptualised as the catchment wetness. A value of zero causes all precipitation to be available for infiltration. |0<=α<=Inf|0|No|
|β|Power term controlling the drainage response of the soil to moisture. A large transformed value (eg 2) simulates drainage to have a threshold-like response where drainage only occurs when the soil is _wet_.|1<=β<=Inf <br/>0<=β<=Inf|0.5|Yes|
|γ|Power term controlling the fraction of PET available for soil evapotranspiration. A transformed value of zero produces a linear relationship between PET and model soil ET.|0.01<=γ<=100<br/>-2<=γ<=2|0|No|
|ε|Fraction of SMSC, below which all precip. infiltrates. Requires α>0. Improves runoff estimation by allowing all precip. to infiltrate whenthe soil moisture is below ε*SMSC|0<=ε<=1|0|No|
|D| Snow melt degree-day melt factor (unit of mm/degree/day). Require input temperature data. |0<=D<=2|Inf|No|
|T<sub>melt</sub>| Threshold temperature for snow melt (degree Cy). Requires input temperature data.|-5<=T<sub>melt</sub><=5|Inf|No|

## Soil Moisture Fluxes

The following table soil state variable and fluxes can be used in the time-series modelling and each is listed within the [_HydroSight_ GUI](https://github.com/peterson-tim-j/HydroSight/wiki/Graphical-interface). Those fluxes that are generally appropriate to use with the weighting functions are also denoted below, though all of the fluxes below could be used and all are available during graphical examination of the model forcing data.

If the parallel soil model is used, then each of the following is also available for just the non-tree soil store (denoted by _nontree_ extension) and the tree soil store (denoted by _tree_ extension). For the former, the store or flux is multiplied by (1-_f<sub>interflow</sub>_) * _TreeFraction_. For the latter, the store or flux is multiplied by f<sub>interflow</sub>_ * _TreeFraction_ 

|Soil Model Flux<br/>Data|Description|Used with<br/>weighting Function?|
|------------------------|-----------|-----------|
|_drainage_|Soil free drainage ranging from 0 to k_sat at the end of the day.|Yes|
|_drainage bypass flow_|Free drainage plus a parameter set fraction of runoff.|Yes|
|_evap soil_|Estimated soil ET at the end of the day.|No|
|_infiltration_|Daily total infiltration.|No|
|_evap gw potential_|Groundwater evaporative potential (PET - soil ET).|Yes|
|_interflow_|Unsaturated interlow estimated as _f<sub>interflow</sub>_ * _drainage_. By default this flux is zero.|No|
|_runoff_|Total daily runoff estimated as _precipitation_ - _infiltration_ + _interflow_.|No|
|_SMS_|Soil moisture storage at the end of each day.|No|
|_SMS_pcnt_|Soil moisture fraction (_SMS_/_SMSC_) at the end of each day.|No|
|_effectivePrecip_| Precipitation limited by the maximum infiltration rate, _k<sub>inf</sub>_.|No|
|_infiltration_| Soil infiltration.|No|
|_infiltration_fracCapacity_|Maximum infiltration capacity given α and ε.|No|
|_snow_|Snow accumulated at the end of the day (as mm rainfall).|No|
|_melt_|Melted snow at the end of the day (as mm rainfall).|No|
|_liquidWater_|Rainfall plus melted snow at the end of the day.|Yes|
|mass_balance_error| Soil model mass balance error derived from numerical integration of sub-daily soil fluxes.|No|

## Simulating Land Cover Types
As outlined above, the parallel soil moisture model can be used to simulate the impacts from different vegetation; for example, trees and pastures. This is achieved by simulating a soil store for up to two land types and then weighting required flux from each soil model by an input time series of the fraction of the second land type. 

A challenge with the input time series of land cover is, however, that while the fraction of, say, land data clearing over time may be known the fraction of the catchment area cleared that influences a bore hydrograph is unknown. To address this, the modelling also include a parameter _f<sub>tree area</sub>_ for the fraction of the second land cover (notationally trees) that is influencing the observed water level.