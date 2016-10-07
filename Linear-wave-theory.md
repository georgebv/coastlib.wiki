# Introduction
This module allows you to create and object of class **linear wave**, perform operations with it by propagating the wave to a new specified depth, propagating the wave until it breaks due to depth, calculate dynamic properties at a specified location in the water column at specified time and/or position.

# Creating linear wave class object
The following example shows how to create a wave with **T=8 sec**, **H=5m**, **angle=45deg**, and **depth=20**:

`from coastlib.models.linear_wave_theory import LinearWave as lw`

`wave = lw(8, 5, 45, 20)`

Note that by default **angle=0** and **depth='deep'**, unless you specify them explicitly.

After creating the wave object you can extract some valuable wave properties:
* wave length by typing `wave.L`
* period `wave.period`
* depth `wave.depth` 
* significant spectral wave height `wave.Hm0`
* phase speed `wave.c`
* wave approach angle `wave.angle`
* wave energy `wave.E`
* wave number `wave.k`
* group velocity `wave.cg`
* angular frequency `wave.w`
* wave amplitude `wave.a`

# Linear wave class methods

## Propagating wave to a new depth 
The following command propagates wave to a new depth **ndepth** and updates all parameters listed above and
dynamic properties listed below if current *z* does not exceed *ndepth*:

`wave.propagate(ndepth)`

## Breaking wave
The following command propagates wave until it breaks due to **depth=1.28Hm0**:

`wave.wavebreak()`

## Dynamic properties
The following command calculates dynamic wave properties at specified depth **z**=-10 (should be negative, with origin at still water level), time **t**=T/4 (wave peak) (from 0 to period T), and phase **x**=0 (from 0 to length L):

`wave.dynprop(-10, wave.period/4)`

Note that by default **x=0** which makes dynamic properties functions of time (convenient for graphic representation). The following dynamic parameters can be retrieved after executing the command:
dynamic pressure *pd* (Pa),
* horizontal particle acceleration `wave.ua`
* horizontal particle velocity `wave.u`
* vertical particle acceleration `wave.va`
* vertical particle velocity `wave.v`
* wave profile (free surface elevation) `wave.S`

## Export to pandas dataframe
Returns a pandas dataframe with the wave data summary.

`wave.as_dataframe()`