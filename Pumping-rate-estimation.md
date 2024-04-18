## Overview

The forcing transformation function _pumpingRate_SAestimation_ allows the downscaling of infrequent (>daily) groundwater pumping data to daily, weekly or monthly rates. This extension to _HydroSight_ was funded by the [Department of Environment, Land, Water and Planning](https://delwp.vic.gov.au/). The function is to be used with the [https://github.com/peterson-tim-j/HydroSight/wiki/Transfer-function-noise-(TFN)-model](Transfer function noise (TFN) model).

The downscaling is required when pumping is metered, say, only annually and when there are unmetered periods. The downscaling is undertaken by simulating the pump as being either on or off for each user-set downscaling time step. When the period is metered then the number of days pumping is used to estimate the mean daily pumping rate. The median of all metered periods is then applied to non-metered periods. This approach requires no assumption of the behaviour of groundwater users or their response to climatic conditions.

Importantly, in assessing if a time-series of pump state produces a TFN model in agreement with the observed head, the number of combinations of pump state over, say, a decade far exceeds the largest number possible on a 64 bit machine. The implications are that the calibration cannot assess all combinations and that if an identical model is re-calibrated an alternate optima may be identified, which may have a slightly different time series of pump state and model parameters. 

To increase the reproducibility of the calibration, detailed trials were undertaken to quantify the reproducibility of the solution for a range of SP-UCI calibration settings. The trials suggest that the following SP-UCI calibration settings should produce a reasonably reproducible solution without requiring exceedingly long calibration time:
* _Minimum number of total complexes (NGS)_ and the _Maximum number of total complexes (NGS)_ set to 16. This will result in a total of 16 complexes always being used indifferent of the numer of model parameters or number of pumping wells.
* _Percentage change in the objective function allows in kstop loops before convergency (pcento)_ set to 1e-4. 

Additionally, the following modifications can be made to the model structure to reduce calibration time:
* Reduce number of years within the forcing data file. That is, reduce the number of years before the first water level observation and substantial groundwater extraction.
* Reduce the number of pumping wells used in the model. Trials for the [Warrion Groundwater Management Area](https://goo.gl/maps/3hiTYb89dfp) suggest that a radius of influence of 2km is sufficient; but obviously this is site dependent and should be assessed for each site.

## Input data

The different metering scenarios are defined from the [TFN input forcing data file](https://github.com/peterson-tim-j/HydroSight/wiki/Data-Requirements#forcing-data). Any pumping period that was infrequently metered is defined by -999 values in the forcing data file followed by the total extraction volume over the preceding period of -999s. A period with no metering is defined by a period of -999 values ending with a zero pumping rate.

Also, it is important that there are >=1 period is metered so that the calibration can constrain the draw-down parameters (eg T and S). 

When building this model component, there are also the following options: 
* _Downscaling time-step_: Defines the highest frequency time step over which infrequent metering will be downscaled. The options are:
   * 0: no downscaling. Over each period of -999s the pump will be modelled as either on or off over the whole period.
   * 1: Monthly downscaling will be undertaken for each period of -999s. If the period is shorter than a month then the pump will be modelled as either on or off over the entire period. If a period of -999s is longer than a month then the modelling will examine turning the pump on or off for each of the months.
   * 2: Weekly downscaling will be undertaken for each period of -999s.
   * 3: Daily downscaling will be undertaken for each period of -999s. Peterson and Western (2019) shows that, for annual metering, downscaling to daily is unreliable. This option should only be used when the usage metering is more frequent than annual, e.g.  monthly.
* _Minimum number of bore meter readings_: Defines the minimum number of meter readings over the entire record of pumping for the -999 periods to be downscaled. If a pump does not meet this criteria, then it is omitted from the modelling. Default is 2.
* _Minimum days to downscale_: Defines the minimum duration of any unmetered -999 period for it to be downscaled. That is, if a period of -999 ends without a meter reading for the preceding period and the duration is less than this criteria, then the pumping over the period is set to zero and the period is not downscaled. If the period of -999s ends with a metered volume, the it is downscaled. Default is 7 days.

## Graphical interface usage tips
The GUI includes tools to assist with the efficient selection of production bores for downscaling. To access the tools, place the cursor within the _Input data_ cell for the _pumpingRate_SAestimation_ function row within the model options in the [Model Construction](https://github.com/peterson-tim-j/HydroSight/wiki/Model-Construction) tab. Doing so should show a list of all non-date columns within the input forcing file. Right-clicking within the bottom table and selecting _Wizard..._ to open the window shown below. It can be used to select a maximum number of pumping bores within a user defined search radius. Once you are happy with the selected bores, right click again and select _Push "Required data" to component_ to assign the bores to a prior defined weighting function component.

![Downscaling bore selection wizard](https://user-images.githubusercontent.com/8623994/46934668-4b386080-d0a4-11e8-96a9-cf852451146b.png)

## Algorithm procedure
The diagram below summarises the calibration algorithm for the downscaling and estimation of infrequently metered pumping. Importantly, the approach is only to be used with the SP-UCI calibration scheme. The algorithm has not been incorporated into the other calibration schemes.
![Calibration downscaling algorithm](https://user-images.githubusercontent.com/8623994/46926761-d8b48a00-d07d-11e8-9585-fbbd2aaffb21.png)