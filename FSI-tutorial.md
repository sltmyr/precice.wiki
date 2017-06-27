# Tutorial for a coupled Fluid- Structure Interaction (FSI) simulation
## Setup
We model a compressible fluid flowing through a channel. 
In the channel, an elastic flap is fixed to the floor.
This flap oscillates due to the fluid pressure building up on its surface.
The setup is shown schematically here:

*** Add Image here ***

Although this test case is two-dimensional, we use a three-dimensional simulation with a constant width in y-direction.
The fluid flow is simulated by solving the compressible Navier- Stokes equations for laminar viscous flow.
A constant velocity profile is assumed on the input on the left of the channel and on the walls no-slip conditions are prescribed.
More on the definition of the case and its parameters can be found in 
[Rusch2016](https://www5.in.tum.de/pub/Rusch2016_BA.pdf)

## Used Solvers
Solid: Calculix, a FEM solver

Fluid: SU2, a fluid solver developed at Stanford

links...
