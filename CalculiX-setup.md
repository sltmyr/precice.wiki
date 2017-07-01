# Setup of FEM simulation with CalculiX
***smth about the setup of CalculiX***
After installing and configuring CalculiX as described in .... we can run the coupled simulation with it. 
For this purpose, meshes and configuration files must be placed in the working directory. In the following we describe the meshes and configuration files used for our example.

Mesh files include `all.msh`, `fix1.nam`, `fix2.nam`, `fix3.nam` and `interface.nam`. The real mesh that includes coordinates of nodes and definitions of elements is described in `all.msh`. Files `fix_.nam` are used to simplify definition of boundary conditions and contain indices of boundary nodes. Finally, `interface.nam` lists the indices of all points that lie on the surface of the solid that is exposed to the fluid flow. At these nodes we the data is exchanged between both solvers in order to run a coupled simulation.

The configuration files are describe in in detail. Here we show and summarize their content.

The first configuration file, `config.yml`, is used as preCICE adapter for CalculiX:
```
participants:

    Calculix:
        interfaces:
        - nodes-mesh: Calculix_Mesh
          patch: interface
          read-data: [Forces0]
          write-data: [DisplacementDeltas0]

precice-config-file: ../precice-config.xml
```
For the example we need only one participating instance of CalculiX, as there is only solid object. We define a single exchange interface with the name "Calcilix_Mesh" and nodes provided in the set "interface" (the set is defined in the corresponding file `interface.nam`). Finally, for the example of fluid-structure interaction CalculiX reads forces as input (read-data specification) and outputs the resulting displacements (write-data). Note that the names of participant, nodes-mesh, read- and write-data must match the names in `precice-config.xml` file, the path to which is provided in the last line. `precice-config.xml` is described in ....

The second file, `flap.inp`, is used to configure the CalculiX solver:
```
*INCLUDE, INPUT=all.msh
*INCLUDE, INPUT=fix1.nam
*INCLUDE, INPUT=fix2.nam
*INCLUDE, INPUT=fix3.nam
*INCLUDE, INPUT=interface.nam
*MATERIAL, Name=EL
*ELASTIC
 100000000, 0.3
*DENSITY
 10000.0
*SOLID SECTION, Elset=Eall, Material=EL
*STEP, NLGEOM, INC=1000000
*DYNAMIC
0.01, 5.0
*BOUNDARY
 Nfix1, 3, 3, 0
 Nfix2, 1, 1, 0
 Nfix2, 3, 3, 0
 Nfix3, 1, 3, 0
*CLOAD
 Ninterface, 1, 0.0
*NODE FILE
 U
*EL FILE
 S, E
*END STEP
``` 
The content of this file barely differs from the configuration files that are used in CalculiX for FEM simulations without coupling. Note that, as describe in ..., we can only couple the non-linear solver from CalculiX (keyword "NLGEOM") and have to provide artificial load of zero magnitude at the interface nodes ("CLOAD") to initialize the data structure used by CalculiX.
