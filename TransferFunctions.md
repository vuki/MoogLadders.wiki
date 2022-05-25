# Transfer functions

Filter parameters:
* cutoff frequency: 500 Hz, 1 kHz, 5 kHz, 10 kHz, 15 kHz
* resonance: 0.9 (90%)
* sampling frequency: 96 kHz

All plots are created by passing an unit amplitude impulse
through the filter, computing FFT of length 4096
from the filter output and plotting the absolute value
(the magnitude response). The filter is double sampled,
operating at 96 kHz sample rate. The target sample rate is 48 kHz.

Expected results:
* resonance peaks at the design cutoff frequencies
* high resonance peaks (resonance close to 1)
* the same peak level for all cutoff values
* equal Q for all peaks (constant peak width on the logarithmic scale)

## DangeloModel

![Transfer function plot](images/tf/DAngeloMoog.png)

## HuovilainenModel

![Transfer function plot](images/tf/HuovilainenMoog.png)

## ImprovedModel

![Transfer function plot](images/tf/ImprovedMoog.png)

## KrajeskiModel

![Transfer function plot](images/tf/KrajeskiMoog.png)

## MicrotrackerModel

![Transfer function plot](images/tf/MicrotrackerMoog.png)

## MusicDSPModel

![Transfer function plot](images/tf/MusicDSPMoog.png)

## OberheimVariationModel

![Transfer function plot](images/tf/OberheimVariationMoog.png)

## RKSimulationModel

![Transfer function plot](images/tf/RKSimulationMoog.png)

## SimplifiedModel

![Transfer function plot](images/tf/SimplifiedMoog.png)

## StilsonModel

![Transfer function plot](images/tf/StilsonMoog.png)

## ValimakiModel

![Transfer function plot](images/tf/ValimakiMoog.png)

