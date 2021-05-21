## What is _HydroSight_
HydroSight is a highly flexible statistical toolbox for getting more quantitative value from groundwater level monitoring data. It allows a wide range of data-driven time-series analysis to be efficiently undertaken at 100's of bores and comes with a powerful user interface. 

## What can I do with _HydroSight_
_HydroSight_ contains a highly flexible groundwater hydrograph time-series modeling framework can be used for the following analysis:
* decomposition of a groundwater hydrograph into individual drivers, such as climate and pumping or climate ([Shapoori et al., 2015a](http://dx.doi.org/10.1007/s10040-015-1269-7)) and landuse change ([Peterson and Western, 2014](http://dx.doi.org/10.1002/2013WR014800)).
* estimation of aquifer hydraulic properties from the hydrograph ([Shapoori et al., 2015c](http://dx.doi.org/10.1002/hyp.10583)) by building and calibrating a model that includes groundwater pumping.
* estimation of recharge over time ([Peterson & Fulton, 2019](https://doi.org/10.1111/gwat.12946)) by building a model, ideally using the V2 soil models and a calibrated _gamma_ parameter to ensure reliable modelled ET, and calibrating the model and then examining the recharge within the [forcing data tab](https://github.com/peterson-tim-j/HydroSight/wiki/Model-Calibration#assess-the-model-fluxes).
* statistical identification of the major groundwater processes ([Shapoori et al., 2015b](http://dx.doi.org/10.1007/s10040-014-1223-0)) by building and calibrating different possible drivers (e.g. pumping and climate vs only climate) and identifying the model with the lowest [Akaike information criterion](https://en.wikipedia.org/wiki/Akaike_information_criterion), as shown within the [model calibration](https://github.com/peterson-tim-j/HydroSight/wiki/Model-Calibration) outputs table.
* interpolation of the observed hydrograph ([Peterson et al., 2018](https://doi.org/10.1029/2017WR021838)) by building and calibration a model, and then running a [model simulation](https://github.com/peterson-tim-j/HydroSight/wiki/Model-simulation) with the _Simulation Time Step_ set to, say, daily and the _Krig Simulation Residuals?_ ticked to ensure the interpolated hydrograph honours the observed data..
* extrapolation of the observed hydrograph back in time by building and calibration a model, and then running a [model simulation](https://github.com/peterson-tim-j/HydroSight/wiki/Model-simulation) with the _simulation start date_ set to before the first groundwater level observation but, ideally, some years after the start date of the forcing data.
* simulation of groundwater head under different climate or, say, pumping scenarios by building and calibration a model and then running a [model simulation](https://github.com/peterson-tim-j/HydroSight/wiki/Model-simulation) using an alternate _Forcing Data File_.
* numerical identification of hydrograph monitoring errors and outliers ([Peterson et al., 2018](https://doi.org/10.1007/s10040-017-1660-7)) by running the [Date Preparation](https://github.com/peterson-tim-j/HydroSight/wiki/Date-preparation) tool.

## Why was _HydroSight_ developed?
Decades of groundwater level data is available in many regions of the world. It is primarily used only for graphical analysis of, say, trends and only very occasionally is the data used for calibration of numerical models. _HydroSight_ was developed to provide a quantitative option between these two alternatives. Additionally, it was developed to allow the identification of sub-surface processes from the data - that is, allowing us learn from the data about the hydrological cycle.

## How Can I use _HydroSight_
_HydroSight_ can be used in two ways:
* **Programmatically**: using a  collection Matlab of object-oriented classes that provides enormous flexibility to built time-series models and develop new models and components. This option requires the user to have a copy of MatLab.
* **Graphical User Interface**: stand alone application that provides a highly flexible framework for the efficient construction, modelling and simulation of an unlimited number of models within a simple graphical environment. This option does not require the user to have a copy of MatLab.

This wiki focuses on the various modelling approaches and the GUI. It does not focus on the programmatic use, but which is documented within the header to most classes, methods and functions.

## How can I install _HydroSight_

_HydroSight_ can be run as a stand alone Windows executable program or from within Matlab. For installation details see [https://github.com/peterson-tim-j/HydroSight/wiki/Installation](https://github.com/peterson-tim-j/HydroSight/wiki/Installation)

## Quick Navigation

| [Home](https://github.com/peterson-tim-j/HydroSight/wiki) | [Graphical Interface](https://github.com/peterson-tim-j/HydroSight/wiki/Graphical-interface) | [Model Details](https://github.com/peterson-tim-j/HydroSight/wiki/Time-series-models) | [Tutorials](https://github.com/peterson-tim-j/HydroSight/wiki/Tutorials) |[Support & Collaboration](https://github.com/peterson-tim-j/HydroSight/wiki/Support) |
|-------------------|----------------|------------|------------|--------------------------|
|![](https://user-images.githubusercontent.com/8623994/38226698-4cb93010-373e-11e8-802d-463380c26913.png) |![](https://user-images.githubusercontent.com/8623994/38227008-76399730-373f-11e8-808b-7e3ece798375.png)|![](https://user-images.githubusercontent.com/8623994/38226867-f77234a2-373e-11e8-8def-170ba481bd0a.png)|![](https://user-images.githubusercontent.com/8623994/38227513-e48b5bd6-3741-11e8-8372-10922063977a.png)|![](https://user-images.githubusercontent.com/8623994/38227116-04eaa4ec-3740-11e8-8b6d-1f07c306c520.png)|
|Introduction to _HydroSight_| An overview of the _HydroSight_ graphical interface | Technical details of the various model types and their components | Tutorials of example applications| About the open-source project, the user community and how to contribute|