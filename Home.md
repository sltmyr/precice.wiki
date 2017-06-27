# Tutorial for a coupled Fluid- Structure Interaction (FSI) simulation
## Case setup
We model a compressible fluid flowing through a channel. 
In the channel, an elastic flap is fixed to the floor.
This flap oscillates due to the fluid pressure building up on its surface.
The setup is shown schematically here:

*** Add Image here ***

Although this test case is two-dimensional, we use a three-dimensional simulation with a constant width in y-direction.
The fluid flow is simulated by solving the compressible Navier- Stokes equations for laminar viscous flow.
A constant velocity profile is assumed on the input on the left of the channel and on the walls no-slip conditions are prescribed.
More on the definition of the case and its parameters can be found in 
[Rusch2016](https://www5.in.tum.de/pub/Rusch2016_BA.pdf).

## Used Solvers
flap deformation: **CalculiX**, a free three-dimensional finite element solver

[CalculiX website](http://www.calculix.de/)


fluid flow: **SU2**, an open source  CFD solver developed at Stanford

[SU2 website](http://su2.stanford.edu/)

## Step 1: Build

* preCICE
* SU2
* SU2 adapter
* CalculiX
* CalculiX adapter

***ADD LINKS***

## Step 2: Setup 

* [fluid simulation with SU2](https://github.com/sltmyr/precice/wiki/SU2-setup)
* [FEM simulation with CalculiX](https://github.com/sltmyr/precice/wiki/CalculiX-setup)
* [coupled simulation with preCICE](https://github.com/sltmyr/precice/wiki/preCICE-Setup)

***ADD LINKS***

## Step 3: Simulation

*** LINK TO SIMULATION PAGE***

## Step 4: Visualization

*** LINK TO VISUALIZATION PAGE***



