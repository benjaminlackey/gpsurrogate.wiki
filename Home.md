Welcome to the gpsurrogate wiki!


[Brainstorming Dec 2016](https://github.com/benjaminlackey/gpsurrogate/wiki/Brainstorming-Dec-2016)


# June 12

* Andrea: TEOB code stalls and oscillates at a large radius
  * very early on, q~ 3, large Lambda, some spin
  * not just isolated points: need to look at detailed code quantities to fix
  
* Andrea: find region where wfs can be generated

* MP: generate TD waveforms, romspline sampling; hdf5; 
  * put code for training set into repo
  * two - three rounds of training sets
  * two validation sets (random) (O(10000) points)
    * if too expensive: start at higher frequency
  * final production: flow = 10 Hz for Mtot=2Msun
    * Lambda in [0, 10000]
    * spins [-0.7, 0.7]
    * mass-ratio [1, 3]

  * initial set: 40Hz
    * Lambda in [0, 3000]
    * spins [-0.2, 0.2]
    * mass-ratio [1, 3]
    * Mtot=2Msun
    * Ben: text file for configs (LHD)
    * validation: randomly uniformly sampled in each parameter (`params = doe.uniform_random_samples(Ndata, limits)
`)
    * use latest version of TEOB branch
    * Ben sends piece of code for universal relations
    * test corners first: then give Ben OK to send LHD configs

# Remaining steps

## PE runs for paper

(Compare against PE run in https://arxiv.org/abs/1610.04742)

Parameter choices
  * m1=m2=1.4Msun
  * chi1=chi2=0.1, flat spin prior
  * lambda1=lambda2 = 1286 (MS1b)
  * SNRs 15, 30, 60 for HLV design

* [x] compile master with patch on vulcan
  - modified pe jhbuild install using git://github.com/mpuerrer/lalsuite
  - Available in ~/pe/master.sh
* [x] compute TEOBv4 injections into frame files (using existing installation)
  - Available in /work/mpuer/projects/SEOBNRv4T_surrogate_PE/injections
* [x] setup PE runs
  - [x] /work/mpuer/projects/SEOBNRv4T_surrogate_PE/PE_SNR*
  - [x] Point to data pack.
  - [x] Runs started Dec 11. (Forgot to set chi2 and q prior, so loads of warning messages. Also could add pseudoFourPN.)
  - [x] Bug in times.txt fixed.
  - [x] All runs started after vulcan maintenance, Dec 19.
  - [ ] Check run progress: `/work/mpuer/projects/SEOBNRv4T_surrogate_PE/check_lalinf_progress.sh`
  - [ ] Wait for runs to complete and look at postproc pages:
    [SNR60](https://galahad.aei.mpg.de/~mpuer/LVC/SEOBNRv4T_surrogate_PE/PE_SNR60/lalinferencemcmc/SEOBNRv4T_surrogate/1197042098.0-0/V1H1L1/posplots.html); There is a second run since the original only lost one temperature chain: [SNR60_2](https://galahad.aei.mpg.de/~mpuer/LVC/SEOBNRv4T_surrogate_PE/PE_SNR60_2/lalinferencemcmc/SEOBNRv4T_surrogatepseudoFourPN/1197042098.0-0/V1H1L1/posplots.html)
    [SNR30](https://galahad.aei.mpg.de/~mpuer/LVC/SEOBNRv4T_surrogate_PE/PE_SNR30/lalinferencemcmc/SEOBNRv4T_surrogate/1197042098.0-0/V1H1L1/posplots.html)
    [SNR20](https://galahad.aei.mpg.de/~mpuer/LVC/SEOBNRv4T_surrogate_PE/PE_SNR20/lalinferencemcmc/SEOBNRv4T_surrogate/1197042098.0-0/V1H1L1/posplots.html)
    [SNR15](https://galahad.aei.mpg.de/~mpuer/LVC/SEOBNRv4T_surrogate_PE/PE_SNR15/lalinferencemcmc/SEOBNRv4T_surrogate/1197042098.0-0/V1H1L1/posplots.html)
    [PE_SNR60_NRTidal](https://galahad.aei.mpg.de/~mpuer/LVC/SEOBNRv4T_surrogate_PE/PE_SNR60_NRTidal/lalinferencemcmc/SEOBNRv4_ROM_NRTidal/1197042098.0-0/V1H1L1/posplots.html)
* [ ] run on GW170817: port code to lalinference_o2



## Surrogate comparison (spline choices)

* [x] generate sparse grid for linear spline: derive power law for TF2:
* [ ] add sparse grids to HDF5
* [ ] implement this in LAL; have an internal switch where one can pick linear or cubic splines
  - what are the speed / accuracy tradeoffs -- ideally make it so that accuracy is comparable (for an example config)
  - is this faster than standard TF2; if so, under which conditions
  - if this yields interesting results discuss it in the paper

## Surrogate for TEOBv4 including quadrupole-monopole terms

* [x] Sylvain has updated code
  - git@git.ligo.org:sylvain.marsat/lalsuite.git (access is set to internal), you should be able to checkout the branch SEOBNRv4T. Note that this branch includes the renaming of the approximant.
  - [ ] there will be some comparison against Tanja's Mathematica code
  - [ ] review of this? -- to be presented to orig review team
* [x] Install SEOBNRv4T on Sylvain's branch on vulcan
  - cloned in vulcan:~/src/SM/lalsuite
  - to use `source /home/mpuer/SEOBNRv4T/etc/lalsuite-user-env.sh`
* [x] Generate training and validation sets from f_min=20Hz
  - The table below shows the traning and validation sets copied from `/home/mpuer/projects/gpsurrogate/src/TEOB_generation/runs/set1`.
  - The data will appear in `vulcan:/work/mpuer/projects/gpsurrogate/QM/20Hz`.
  - Status of runs: All done
    - [x] test_train_20Hz.sh: started Dec 20 pinatubo (on 24 cores: ~ 10 cfgs/hour)
    - [x] test_validation_20Hz.sh: started Dec 21 pinatubo
    - [x] test_validation2_20Hz.sh
    - [x] test_refine_iteration1_20Hz.sh
    - [x] test_Dec5_20Hz.sh    -- one configuration failed
    - [ ] params_testset1d_S1_20Hz.sh: started Jan 10
  - [ ] Clean up raw data on vulcan: 1.6T	/work/mpuer/projects/gpsurrogate/set1

shell script                   | configurations                                | length of cfgs
-------------------------------|-----------------------------------------------|----------------
test_train_20Hz.sh             | params_trainset_corners_lhd.txt               | 32 corners and 128 LHD points
test_validation_20Hz.sh        | params_testset1.txt                           | 1000 points, random uniform
test_validation2_20Hz.sh       | params_testset2.txt                           | 1000 points, random uniform
test_refine_iteration1_20Hz.sh | uncsamp_from_lhd_trainset_iteration1_5col.txt | 200
test_Dec5_20Hz.sh              | uncsamp_from_lhd_trainset_500_Dec5.txt        | 500
params_testset1d_S1_20Hz.sh    | params_testset1d_S1.txt                       | 51


  - Something had happened to `params_testset2.txt`. I restored it from the last version where it appears. The Oct17 change was to expand the lambda1,2 range. (`_pre_Oct17.txt` files are also around, but now obsolete.)
```
wget https://raw.githubusercontent.com/benjaminlackey/gpsurrogate/35b9da2e3652a2a37b22e47d9cec7f3fb2174a7a/src/TEOB_generation/runs/set1/params_testset2.txt
```
  