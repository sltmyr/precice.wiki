# Setup of FEM simulation with CalculiX
***smth about the setup of CalculiX***
After installing and configuring CalculiX as described in .... we can run the coupled simulation with it. 
For this purpose, meshes and configuration files must be placed in the working directory. In the following we describe the meshes and configuration files used for our example.

Mesh files include 'all.msh', 'fix1.nam', 'fix2.nam', 'fix3.nam' and 'interface.nam'. The real mesh that includes coordinates of nodes and definitions of elements is placed in is contained  
 solver we need meshes and two configuration files in our working directory. The first configuration file 'config.yml' is used to for for coupling with precise and solver following files are required: confi

For running a simulation with SU2, all we need are configuration and mesh files in our working directory.
Simple examples can be found in the [SU2 repository](https://github.com/su2code/SU2/tree/master/TestCases).

Before running the coupled simulation, we first run a single physics -- not coupled -- fluid simulation to get a good initial velocity field.
The configuration file  `su2_config_Flap_startSolution.cfg` describes the solver settings and tells the solver to use the mesh file `3DFlapGeoCoarse.su2`.
The not coupled simulation is then started via 

`./SU2_CFD su2_config_Flap_startSolution.cfg`.

If the [installation step](https://github.com/sltmyr/precice/wiki/Home) was successful, we get several output files, one of which is ` restart_flow_00498.dat`.
This contains the velocity field at the end of our initial simulation and is used to start the coupled simulation.

For the coupled simulation, the configuration is set in `su2_config_Flap_FSISolution.cfg `.
In the beginning of this file, we need to define the following preCICE configuration settings:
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

All other settings are used for the SU2 problem setup and are similar to the not coupled simulation.
