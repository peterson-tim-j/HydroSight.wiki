## Overview

This page details the [TFN](https://github.com/peterson-tim-j/HydroSight/wiki/Transfer-function-noise-(TFN)-model) forcing transformation functions named _climateTransform_soilMoistureModels_v2_ and _climateTransform_soilMoistureModels_2layer_v2_. Both are an extension of the original [1-layer](https://github.com/peterson-tim-j/HydroSight/wiki/Soil-moisture-model) and [2-layer](https://github.com/peterson-tim-j/HydroSight/wiki/Soil-moisture-model-(2-layers)) models. All of the features of the original models are preserved in these version 2 models. However, the version 2 models also include a constraint on the average modelled soil evapotranspiration. 

## Background

In the field rainfall is partitioned into the three major fluxes of evapotranspiration, runoff and recharge.  In water-limited climates (temperate and arid), and over the long-term, the vast majority of rainfall is partitioned to evapotranspiration (i.e. about >85%), with the majority of the remaining rainfall going to runoff (about 10%). This leave only about 5% of rainfall going to recharge. 

_HydroSight_ simulates such partitioning of rainfall. However, if the soil moisture dynamics are insufficiently constrained by the calibration of the model to the observed head, then rainfall can be implausibly partitioned. Most commonly this results in the evapotranspiration being too low, leaving an implausible fraction of rainfall going to recharge. The version 2 soil models addresses this problem of implausibly high recharge by constraining the simulated average soil evapotranspiration to a plausible range.

## Plausible Average Soil Evapotranspiration

The estimation of a plausible long-term average soil evapotranspiration (ET) required adoption of a relevant hydrological _law_. Few exist, but the Budyko curve (below) is a well established finding that explains the change in rainfall partitioning to runoff and ET. The curve was derived by examining the long-term average rainfall and runoff partitioning of hundreds of catchments in a wide range of climate types (and assuming no long-term change in storage and no recharge).

 

