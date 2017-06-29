# Running the simulation

After the [setup](https://github.com/sltmyr/precice/wiki/preCICE-Setup) is complete, we are ready to run the coupled simulation.
We need to start two terminals, one for each solver that we use -- in our case SU2 and CalculiX.
CalculiX is started by the following command:

```
./ccx_preCICE -i flap -precice-participant CalculiX
```

For starting SU2 we need to type:
```
./SU2_CFD su2_config_Flap_FSISolution.cfg
```

The order in which the simulations are started is not important.
The solver we start first will run until it needs to communicate with the other one and wait until it receives the required data.