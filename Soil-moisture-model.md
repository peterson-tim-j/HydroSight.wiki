## Overview

This page details the [TFN](https://github.com/peterson-tim-j/HydroSight/wiki/Transfer-function-noise-(TFN)-model) forcing transformation function named _climateTransform_soilMoistureModels_. It is a generalised vertically lumped 1-D   soil moisture model. It is used to transform daily climate data for use in the transfer noise function groundwater time-series model. 

## Equation Details

The soil moisture model is defined by the following ordinary differential equation (Kavetski et al. 2006) and the following soil fluxes/data can be used in the time-series modelling. See Peterson and  Western (2014) for details and recommendations on the form of the soil  model to adopt.

 ![Soil model equation](https://user-images.githubusercontent.com/8623994/39079305-ea2dc1c4-455a-11e8-9cc2-bdff3003b228.png)

| Equation Symbol | Description | Default Value | Default Calibrated?|
|------------------|----------------------|----------------|-------------------|
|_S_            |                      |                |                   |
|_t_            |                      |                |                   |
|_P<sup>inf<\sub>_|                      |                |                   |
|_P_|                      |                |                   |
|_PET_|                      |                |                   |
|_S<sup>initial<\sub>_|                      |                |                   |
|_k<sup>inf<\sub>_|                      |                |                   |
|_SMSC_            |                      |                |                   |
|α            |                      |                |                   |
|β            |                      |                |                  |
|γ            |                      |                |                  |




 <html>
 <table border=1>
 <tr><td>Soil Model Flux/Data</td><td>Description</td></tr>
 <tr><td>Drainage</td><td>soil free drainage ranging (0 to k_sat) at the end of the day.</td></tr>
 <tr><td>Drainage bypass flow</td><td>Free drainage plus a parameter set fraction of runoff.</td></tr>
 <tr><td>Drainage normalised </td><td>Normalised free drainage (0 to 1) at the end of the day.</td></tr>
 <tr><td>Soil evaporation</td><td>Estimated soil ET at the end of the day.</td></tr>
 <tr><td>Infiltration</td><td>Daily total infiltration rate.</td></tr>
 <tr><td>Groundwater evaporative potential</td><td>Groundwater evaporative potential (PET - soil ET).</td></tr>
 <tr><td>Runoff</td><td>Total daily runoff.</td></tr>
 <tr><td>SMS</td><td>soil moisture storage at the end of each day.</td></tr>
 </table>
 </html>


 The soil moisture model can also be used to simulate the impacts from
 different vegetation; for example, trees and pastures. This is achieved
 by simulating a soil store for upto two land types and then weighting
 required flux from each soil model by an input time series of the
 fraction of the second land type. A challange with the input time series 
 of land cover is, however, that while the fraction of, say, land
 data clearing over time may be known the fraction of the catchment area
 cleared that influences a bore hydrograph is unknown. To address this,
 the modelling also include a parameter 'treeArea_frac' for the fraction
 of the second land cover (notially trees) that is influencing the bore.
   