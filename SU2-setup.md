# Setup of the fluid simulation with SU2

To run a simulation with SU2, we need configuration files `su2_config_Flap_startSolution.cfg` and `su2_config_Flap_FSISolution.cfg ` as well as one of the meshes `3DFlapGeoCoarse.su2` or `3DFlapGeoFine.su2`. 

In this tutorial we use the coarser mesh from `3DFlapGeoCoarse.su2` and limit our discussion to the part of the configuration file that is used for coupling SU2 with preCICE. Detailed discussion of general configuration files and several simple examples can be found in the [SU2 repository](https://github.com/su2code/SU2/tree/master/TestCases).

Before starting the coupled simulation, we run a single physics -- not coupled yet -- fluid simulation to get a good initial velocity field.
The corresponding configuration file `su2_config_Flap_startSolution.cfg` describes the solver settings for our example. In particular, we specify the type of our problem (compressible laminar Navier-Stokes equations), boundary conditions, output options, numerical properties of the CFD method and input mesh file `3DFlapGeoCoarse.su2`.
The uncoupled simulation is then started via 

`./SU2_CFD su2_config_Flap_startSolution.cfg`.

If the [installation step](https://github.com/sltmyr/precice/wiki/Home) was successful, we get several output files `restart_flow__.dat`, which contain the complete velocity field at various time moments. We can use `restart_flow_00498.dat`, which contains the velocities field at the end of our initial simulation, to start the coupled simulation.

For the coupled simulation, the configuration is set in `su2_config_Flap_FSISolution.cfg`.
At the beginning of this file, we have to define the following preCICE configuration settings:
```
% ------------- PRECICE PROBLEM DEFINITION ------------%
%
% Using preCICE for FSI simulation (YES, NO) - default: NO
PRECICE_USAGE= YES
%
PRECICE_VERBOSITYLEVEL_HIGH= NO
%
% Name of the preCICE configuration file 
%(and path, if it is not located in the same directory as the SU2 
% configuration file) - default: precice.xml
PRECICE_CONFIG_FILENAME= ../precice-config.xml
%
PRECICE_LOADRAMPING= NO
%
PRECICE_LOADRAMPING_DURATION= 100
%
PRECICE_WETSURFACE_MARKER_NAME= wetSurface
%
PRECICE_NUMBER_OF_WETSURFACES= 1
```

These settings specify the location of the preCICE configuration file, output options for the coupled simulation as well as the interface, where the data between fluid and solid solvers is exchanged. 
All other settings are used for the SU2 problem setup and are similar to the uncoupled simulation.