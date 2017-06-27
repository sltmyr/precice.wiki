# Setup of fluid simulation with SU2

For running a simulation with SU2, all we need are configuration and mesh files in our working directory.
Simple examples can be found in the [SU2 repository](https://github.com/su2code/SU2/tree/master/TestCases).

Before running the coupled simulation, we first run a single (not coupled) fluid simulation to get a good initial velocity field.
We use the configuration file  `su2_config_Flap_startSolution.cfg` which then calls the mesh file `3DFlapGeoCoarse.su2`.
The (not coupled) simulation is then started via 

`./SU2_CFD su2_config_Flap_startSolution.cfg`.

If the [build step](https://github.com/sltmyr/precice/wiki/FSI-tutorial) was successful, we get an output file called` restart_flow_00498.dat`.
This contains the velocity field at the end of our initial simulation and is used to start the coupled simulation.
