## Overview

This page outlines the forcing transformation function _pumpingRate_SAestimation_. The function is used to (1) downscale infrequently metered pumping volumes to a user specified time-step and (2) to estimate the pumped volume over periods that are not metered. The downscaling  and estimation is undertaken without any assumptions of groundwater user behaviour. More details will be provided soon, but in the meantime below is a summary of the algorithm:

1. Initialise the pump to always being on.
2. Set the down scaling time step to annual. Over each timestep the daily usage is assumed constant.
3. Calculate the average daily pumping volume for each metered period using metered usage and the number of days within the time step that the pump is on.
4. Calculate the median daily usage rate from the metered period.
5. Apply the median usage to each unmetered period where the pump is on.
6. Using the _SP-UCI_ calibration scheme, receive a parameter value between -1 and 1.  If the value is not zero, then identify the time period at which to adjust the pump state by treating the absolute parameter value as denoting the end of the forcing data record and zero the start. If the parameter is <0 then the pump over the time-step is turned off. If greater than one it is turned on.
8. Re-calculate the average usage per time step and the median usage (steps 3 and 4).
7. Continue step 6 until the calibration converges. If the timestep is greater than the user set target time step, then repeat reduce the time step (sequence of timesteps is: whole period of -999s, monthly, weekly, daily) using the best identified time-series of pump state as an input. Else, return the calibrated solution.