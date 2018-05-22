## Overview
Weighting functions define how input how forcing data shifts the groundwater head up or down at a given time point. The forcing data can be an input time-series (e.g. rainfall or pumping rate) or a time-series derived from a [forcing transformation funtion](https://github.com/peterson-tim-j/HydroSight/wiki/Forcing-transformation-functions). **Importantly**, the selected weighting function should match the type of forcing. For example input pumping data should be weighted by a function simulate draw-down mechanisms such at _responseFunction_FerrisKnowles_. 

Additionally, once a weighting function is defined within a _HydroSight_ model then it can be used as an input to a another class of weighting function called _derived weighting functions_. This allow, for example, a _Pearsons_ weighting function used to weight precipitation to be input to a derived weighting function that rescales 
the _Pearsons_ weights and applies it to a different forcing time-series. The advantage of this is that a second forcing can be simulated with only one additional model parameter and that the second forcing would have the same lag time as the precipitation.

## Weighting Functions

The following weighting functions for each forcing data time series:

|Function Name| Purpose | No. Parameters| Options | Comments |Reference|
|-------------|---------|---------------|---------|----------|---------|
|_Bruggeman_|Streamflow influence on head|X|(none)|This function is still to be tested and must be used with caution.|von Asmuth et al. (2008)|
|_FerrisKnowles_ |Pumping drawdown for a confined aquifer.|2|Recharge and non-flow boundary conditions can be set.|The equation is an instantaneous version for the Theis drawdown equation.|Transmissivity and storativity as estimated from the calibrated parameters| (Shapoori et al. 2015a, 2015b)|
|_FerrisKnowlesJacobs_|Pumping drawdown for a unconfined aquifer.|3|As for _FerrisKnowles_.| An unconfined aquifer is simulated using the Jacob's correction. To be effective drawdown should be a moderate fraction of the saturated thickness.|(Shapoori et al. 2015b)|
 * _responseFunction_Hantush_ : used for simulating drawdown from pumping assuming a leaky aquifer response (Shapoori et al. 2015a).
 * _responseFunction_Pearsons_ : used for simulating climatic influences that increase the head, for example recharge  (Peterson and Western 2014).
 * _responseFunction_PearsonsNegative_ : as for _responseFunction_Pearsons_ but with a  sign change to simulate climatic influences that lower the head, for example ET (Peterson and Western 2014).

## Derived Weighting Functions
The above weighting functions can also be used as inputs to the following derived weighting functions. This allow, for example, the impact from ET to be simulated not as an additional weighting function but by simply re-scaling the Pearson's weighting function used for recharge, and hence eliminating two model parameters from the model.

 * _derivedweighting_UnconstrainedRescaled_ : rescales an input weighting function whereby the recsaling can be positive or negative. This function can be used to simulate the impacts of, say, revegetation by rescaling _responseFunction_Pearsons_ used to simulate recharge.
 * _derivedweighting_PearsonsNegativeRescaled_ : similar to _derivedweighting_UnconstrainedRescaled_ but only to be used to rescale _responseFunction_Pearsons_. The function uses a normalised Pearson's function and then applies a scaling parameter. This may reduce the parameter covariance between the input weighting function and the
 rescaling and hence contribute to reliable calibration.
 * _derivedweighting_PearsonsPositiveRescaled_ : as for _responseFunction_Pearsons_ but using a negative rescaling.
