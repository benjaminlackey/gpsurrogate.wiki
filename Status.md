## TEOB code

Andrea on status of code:

  * Andrea will check with Zach about optimizations; not all are trivially applicable
  * Tidal EOB model is now ready in LAL, at least for the BNS case with waveform tapering at the end. 
  * Uses SEOBNRv4 for the underlying point particle model and passing the tidal parameters through a LALDict.
  * Code needs testing.
  * Checkout the branch called TEOBBNS.

The new approximant is called `TEOB`. Besides masses and spins, for each NS it needs the following inputs 
(to be passed through a LALDict):
  * compactness
  * lambda/m^5 = 2/3 k_2/compactness^5 [as is the case for existing tidal approximants in LALSimulation]
  * f-mode dimensionless freq (ell=2)

and optionally:
  * dimensionless Love number k_3
  * f-mode dimensionless freq (ell=3)
Universal relations can be coded up at the higher level, not within LALSimulation for now.

Python snippet that shows how to set the tidal parameters with a LALDict:
```
hpPP, hcPP = ls.SimInspiralChooseTDWaveform(m1,m2,s1x,s1y,s1z,s2x,s2y,s2z,distance,
                                            inclination,phiRef,longAscNodes,eccentricity,meanPerAno,
                                            deltaT, f_min, f_ref, lal_params,ls.SEOBNRv4)
tSPP=np.arange(hpPP.data.data.size)*deltaT

#insert tidal params in a dictionary
ls.SimInspiralWaveformParamsInsertTidalLambda1(lal_params, lambda1hat)
ls.SimInspiralWaveformParamsInsertTidalLambda2(lal_params, lambda2hat)
ls.SimInspiralWaveformParamsInsertTidalk31(lal_params, k3Tidal1)
ls.SimInspiralWaveformParamsInsertTidalk32(lal_params, k3Tidal2)
ls.SimInspiralWaveformParamsInsertCompactness1(lal_params, comp1)
ls.SimInspiralWaveformParamsInsertCompactness2(lal_params, comp2)
ls.SimInspiralWaveformParamsInsertTidalQuadrupolarFMode1(lal_params, omega02Tidal1)
ls.SimInspiralWaveformParamsInsertTidalQuadrupolarFMode2(lal_params, omega02Tidal2)
ls.SimInspiralWaveformParamsInsertTidalOctupolarFMode1(lal_params, omega03Tidal1)
ls.SimInspiralWaveformParamsInsertTidalOctupolarFMode2(lal_params, omega03Tidal2)

#tidal waveform
hp, hc = ls.SimInspiralChooseTDWaveform(m1,m2,s1x,s1y,s1z,s2x,s2y,s2z,distance,
                               inclination,phiRef,longAscNodes,eccentricity,meanPerAno, 
                               deltaT, f_min, f_ref, lal_params,ls.TEOB)
```


## Interface with universal mapping

  * Should reduce to a 5-D parameter space: q, chi1, chi2, Lambda1, Lambda2
  * Reuse and extend f-mode frequencies Tanja/Tim (MP: not sure what was meant by this)
  * Will be needed lateron

## Tapering / filtering

  * test the tapering applied by Andrea in the LAL code
  * make comparisons between TEOB and BNS NR waveforms
    * FFT NR data
    * for now cut off post-merger signal in FD
    * does the TEOB tapering need to be improved?
    * can we model / fit the late inspiral-merger behavior we see in NR data?
    * ROM input waveforms can use such a fit

## FD ROMs

  * Gaussian Process + LHS
  * TP spline
  * model these quantities?
    * \Delta\phi = \phi_{TEOB} - \phi_{TF2}
    * \ln(A_{TEOB} / A_{TF2})

## NSBH model

### Option 1

  * TEOB + NR hybrids
  * ROM of hybrids - BBH

### Option 2

  * TEOB + NR hybrids
  * ROM of hybrids - Tanja's NSBH code

Note that Tanja's code is currently only in Mma and thus likely very slow. Option 1 seems more feasible.
Ideally find a student to work on this.


## Updates Jan 2017

Michael, Jan 10: 
  * It would be beneficial to build the surrogate on top of existing SEOBNRv4ROM (LAL code)
  * We can reuse the low frequency amplitude and phasing of SEOBNRv4ROM up to some frequency where we deem tidal effects important enough so that we must include them; Michael looked at one example and Mf ~ 0.002 seemed reasonable, but this remains to be checked
  * Michael to provide amplitude-phase XLAL function in SEOBNRv4ROM, so we don't need to deal with phase unwrapping
  * Michael has more utility functions that could be useful and should be added to the repo

## Update Feb 23, 2017

  Discussion: Vivien, Tanja, Tim, Andrea, Michael

Michael's notes:
    * various parameters need to be set from universal relations or hardwired
        * compactness M_NS/R_NS
        * dimensionless quadrupolar Love number k_2
        * dimensionless octupolar Love number k_3
        * quadrupolar f-mode dimensionless frequency omega_02
        * octupolar f-mode dimensionless frequency omega_03
    * TODO:
        * universal relation to provide the mapping; maybe even a prescription for the space orthogonal to the mapping
        * need to assess how well these relations work over the parameter space
        * Andrea to dig out these relations and post them
    * want to only specify: m1, m2, chi1, chi2, lamda1hat, lambda2hat
    * Andrea: have version of TEOB based on SEOBNRv2, SEOBNRv4
    * apparently Jolien has coded up tidal deformability / EOS: find out from Ben
    * Parameter ranges for ROM (BNS):
        * What is the highest mass-ratio? (Lowest: equal-mass)
            * physically above q=2 can't form; q=3 is really restricting based on EOS
            * TODO: needs to be checked at q=4 whether model is reasonable there
        * What is the maximum spin on the NSs?
            * Tim: can be even above 1 for quark stars. For all reasonable EOS 0.7 would be high enough.
            * So, stick with 0.7?
        * What is the maximum tidal deformability?
            * Ben mentions later that 10000 is a conservative upper bound.
            * Could make sense to let the Love number be negative (gravastars?)
    * TEOBBNS uses info from NR on where to taper it off; can be non-smooth at the moment; Andrea will fix this
    * Michael: modifying MPI code to generate EOB waveforms from code used for SEOBNRv4ROM; straightforward; just need parameter mapping
    * Could make sense to build model on top of SEOBNRv4ROM
    * also need full length BNS waveforms for validation
    * can _opt be used? It would help a lot with memory issues in waveform generation
        * Andrea: there are additional frequency dependent parameters; derivatives of Fresnel functions; Zach doesn't want to help
    * Andrea: cherry-pick recent linking fix from master to TEOBNS branch  / or rebase against master
