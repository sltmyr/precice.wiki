# Tutorial for a coupled fluid- structure interaction (FSI) simulation
## Case setup
In the following tutorial we model a compressible fluid flowing through a channel. 
In the channel, an elastic flap is fixed to the floor.
This flap oscillates due to the fluid pressure building up on its surface.
The setup is shown schematically here:

[[images/geometry.png]]

Although this test case is two-dimensional, we use a three-dimensional simulation with a constant width in y-direction.
The fluid flow is simulated by solving the compressible Navier- Stokes equations for laminar viscous flow.
A constant velocity profile is assumed on the input on the left of the channel and on the walls no-slip conditions are prescribed.
More on the definition of the case and its parameters can be found in 
[Rusch2016](https://www5.in.tum.de/pub/Rusch2016_BA.pdf).

## Used Solvers
Flap deformation: **CalculiX**, a free three-dimensional finite element solver

[CalculiX website](http://www.calculix.de/)


Fluid flow: **SU2**, an open source  CFD solver developed at Stanford

[SU2 website](http://su2.stanford.edu/)

## Step 1: Install required software

* [preCICE](https://github.com/precice/precice/wiki/Building)
* [SU2](https://github.com/su2code/SU2/wiki/Installation)
* [SU2 adapter](https://github.com/precice/su2-adapter)
* [CalculiX](http://www.dhondt.de/)
* [CalculiX adapter](https://github.com/precice/calculix-adapter)

## Step 2: Setup solvers 

* [Fluid simulation with SU2](https://github.com/sltmyr/precice/wiki/SU2-setup)
* [FEM simulation with CalculiX](https://github.com/sltmyr/precice/wiki/CalculiX-setup)
* [Coupled simulation with preCICE](https://github.com/sltmyr/precice/wiki/preCICE-Setup)

## Step 3: Simulate

[Coupled simulation](https://github.com/sltmyr/precice/wiki/Simulation)

## Step 4: Visualize
[Visualizing the results](https://github.com/sltmyr/precice/wiki/Visualization)



