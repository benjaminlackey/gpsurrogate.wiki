# Waveform parameters that do something weird to the EOB code

Taking a 1d slice through parameter space with varying spin_1. (f_low=40Hz, Mtotal=2Msun).
The specific parameter s1=0.448 is very different from nearby waveforms.

![](https://github.com/benjaminlackey/gpsurrogate/blob/master/notes/1dampslice.png)
![](https://github.com/benjaminlackey/gpsurrogate/blob/master/notes/1dampslice_t0.png)

This waveform does not have a maximum amplitude or taper to zero amplitude.
The parameters are [q, s1, s2, lambda1, lambda2] = [9.47506562e-01, 1.66929134e-01, 2.42519685e-01, 2.36312598e+02, 2.64568110e+03] (f_low=40Hz, Mtotal=2Msun).

![](https://github.com/benjaminlackey/gpsurrogate/blob/master/notes/waveform113.png)




# Waveform generation failures

The list of parameters quoted below is of the form
```
[i, M, comm.Get_rank(), q, chi1, chi2, lambda1, lambda2, f_min, iota, fs, distance]
```
Some of these parameters (`i`, `comm.Get_rank()`) can be ignored.

```
XLAL Error - XLALSimIMRSpinAlignedEOBWaveformAll (LALSimIMRSpinAlignedEOB.c:1351): Internal function call failed
XLAL Error - XLALSimInspiralChooseTDWaveform (LALSimInspiral.c:886): Internal function call failed
***********************************************************************
*** TEOB_process_array_TD failed for parameters: [55, 2.0, 7, 1.073239436619718, -0.38110236220472443, -0.31811023622047246, 1748.0732283464567, 2055.1496062992128, 40.0, 0.0, 16384.0, 1000000.0]
*** Error Internal function call failed
***********************************************************************
```