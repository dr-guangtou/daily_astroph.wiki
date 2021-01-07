# Application of Emulator in Cosmology

- #cosmology #emulator #cosmology/simulation
- 2021-01-03

----

## Simulation Suites for Emulation

- [The Coyote Universe]()
	- [Heitmann et al. 2010](https://ui.adsabs.harvard.edu/abs/2010ApJ...715..104H/abstract)
	- By applying our methodology to a large suite of cosmological simulations we show that results for the (gravity-only) nonlinear matter power spectrum can be obtained at 1% accuracy out to k ~ 1 h Mpc^-1.

- [The Mira-Titan Universe](https://cosmology.alcf.anl.gov/)
	- [Heitmann et al. 2016](https://ui.adsabs.harvard.edu/abs/2016ApJ...820..108H/abstract)
	- A suite of eleven cosmological models, evolving almost 33 billion particles each in a (2.1Gpc)^3 volume.

- [The AEMULUS Project](https://aemulusproject.github.io/)
	- [DeRose et al. 2019](https://ui.adsabs.harvard.edu/abs/2019ApJ...875...69D/abstract)
	- A set of 75 (1.05 h^-1 Gpc)^3 simulations with mass resolution in 47 different wCDM cosmologies spanning the range of parameter space allowed by the combination of recent cosmic microwave background, baryon acoustic oscillation, and Type Ia supernova results.
	
- [The Quijote Simulations](https://quijote-simulations.readthedocs.io/en/latest/)
	- [Villaescusa-Navarro et al. 2020](https://ui.adsabs.harvard.edu/abs/2020ApJS..250....2V/abstract)
	- The QUIJOTE simulations are a set of 44,100 full N-body simulations spanning more than 7000 cosmological models in the hyperplane.
	- At a single redshift, the simulations contain more than 8.5 trillion particles over a combined volume of 44,100 (h−1Gpc)^3

- [Dark Quest Simulations]()
	- [Nishimichi et al. 2020](https://ui.adsabs.harvard.edu/abs/2019ApJ...884...29N/abstract)
	- We perform an ensemble of N-body simulations with 2048^3 particles for 101 flat wCDM cosmological models sampled based on a maximin distance sliced Latin hypercube design

- [BACCO Simulations](http://www.dipc.org/bacco/)
	- The BACCO project is a simulation framework specially designed to provide highly-accurate predictions for the distribution of mass, galaxies, and gas as a function of cosmological parameters
	- A suite of 6 N-body simulations that follow the nonlinear growth of dark matter structure within a cubic region of L=1440h −1Mpc on a side.
	
- [Abacus Cosmos](https://lgarrison.github.io/AbacusCosmos/)
	- [Garrison et al. 2018](https://ui.adsabs.harvard.edu/abs/2018ApJS..236...43G/abstract)
	- A suite of 125 cosmological N-body simulations; The simulations span 40 wCDM cosmologies centered on the Planck 2015 cosmology at two mass resolutions

- [MassiveNuS Suite](http://columbialensing.org/)
	- [Liu et al. 2018 - MassiveNuS: cosmological massive neutrino simulations](https://ui.adsabs.harvard.edu/abs/2018JCAP...03..049L/abstract)
	- MassiveNuS (Cosmological Massive Neutrino Simulations) include 100 massive neutrino models + 1 massless model with three varying parameters


----

## Power Spectrum

### Works by the Coyote Universe Group:

#### Heitmann et al. 2009 - [The Coyote Universe. II. Cosmological Models and Precision Emulation of the Nonlinear Matter Power Spectrum](https://ui.adsabs.harvard.edu/abs/2009ApJ...705..156H/abstract)

#### Lawrence et al. 2010 - [The Coyote Universe. III. Simulation Suite and Precision Emulator for the Nonlinear Matter Power Spectrum](https://ui.adsabs.harvard.edu/abs/2010ApJ...713.1322L/abstract)

- This large simulation suite enables us to construct a prediction scheme, or emulator, for the nonlinear matter power spectrum accurate at the percent level

#### Heitmann et al. 2014 - [The Coyote Universe Extended: Precision Emulation of the Matter Power Spectrum](https://ui.adsabs.harvard.edu/abs/2014ApJ...780..111H/abstract)

- We demonstrate improvement over the original spatial dynamic range by an order of magnitude and include $h$ as a new independent variable.
- The extension in h is performed by including perturbation theory results within a multi-scale procedure for building the emulator.

#### Kwan et al. 2015 - [Cosmic Emulation: Fast Predictions for the Galaxy Power Spectrum](https://ui.adsabs.harvard.edu/abs/2015ApJ...810...35K/abstract)

- Fully nonlinear galaxy-galaxy auto and galaxy-dark matter cross power spectrum and correlation function over a range of freely specifiable HOD modeling parameters.
- The emulators are based on [[Halo Occupation Distribution]] models

### The BACCO Simulation:

#### [The BACCO Simulation Project: A baryonification emulator with Neural Networks](https://ui.adsabs.harvard.edu/abs/2020arXiv201115018A/abstract)

- Focus on the [[Baryonic Effect]]
- We present a neural-network emulator for baryonic effects in the non-linear matter power spectrum.
- The emulator is publicly available at [BACCO simulation project](http://www.dipc.org/bacco)
	- It is available here on bitbucket: [`baccoemu`](https://bitbucket.org/rangulo/baccoemu/src/master/)

#### [The BACCO Simulation Project: Exploiting the full power of large-scale structure for cosmology](https://ui.adsabs.harvard.edu/abs/2020arXiv200406245A/abstract)

- Using a cosmology-rescaling technique, we predict the nonlinear mass power spectrum over the redshift range 0 < z < 1.5 and over scales 10−2<k/(hMpc−1)<510−2<k/(hMpc−1)<5 for 800 points in an 8-dimensional cosmological parameter space.

### Others 

#### Agarwal et al. 2014 - [PkANN - II. A non-linear matter power spectrum interpolator developed using artificial neural networks](https://ui.adsabs.harvard.edu/abs/2014MNRAS.439.2102A/abstract)

- Using a suite of 6380 N-body simulations spanning 580 cosmologies, we train ANNs to predict the power spectrum over the cosmological parameter space spanning 3σ confidence level around the concordance cosmology.

#### [Euclid preparation: IX. EuclidEmulator2 -- Power spectrum emulation with massive neutrinos and self-consistent dark energy perturbations](https://ui.adsabs.harvard.edu/abs/2020arXiv201011288E/abstract)

- `EuclidEmulator2`: a fast and accurate predictor for the nonlinear correction of the matter power spectrum.
- The emulator can be found on Github: [`EuclidEmulator2`](https://github.com/miknab/EuclidEmulator2)

#### [Accurate emulator for the redshift-space power spectrum of dark matter halos and its application to galaxy power spectrum](https://ui.adsabs.harvard.edu/abs/2020PhRvD.102f3504K/abstract)

- We develop a simulation-based template, so-called emulator, for the redshift-space power spectrum of dark matter halos

#### [The Mira-Titan Universe. II. Matter Power Spectrum Emulation](https://ui.adsabs.harvard.edu/abs/2017ApJ...847...50L/abstract)

- We introduce a new cosmic emulator for the matter power spectrum covering eight cosmological parameters.
- Code can be found on Github: [`CosmicEmu`](https://github.com/lanl/CosmicEmu)

## Halo Bias

#### [BE-HaPPY: bias emulator for halo power spectrum including massive neutrinos](https://ui.adsabs.harvard.edu/abs/2019JCAP...12..057V/abstract)

- We present a halo bias emulator, BE-HaPPY, calibrated on the N-body simulations, which is fast enough to be used in the standard Markov Chain Monte Carlo approach to cosmological inference.
- The emulator can be found on Github: [`BE_HaPPy`](https://github.com/Valcin/BE_HaPPy)

#### [The Aemulus Project IV: Emulating Halo Bias](https://ui.adsabs.harvard.edu/abs/2019arXiv190713167M/abstract)

- We present a halo bias emulator for modeling the clustering of halos on large scales. It incorporates the cosmological dependence of the bias beyond the mapping of halo mass to peak height.

## Halo Mass Function

#### [The Mira-Titan Universe. III. Emulation of the Halo Mass Function](https://ui.adsabs.harvard.edu/abs/2020ApJ...901....5B/abstract)

- We construct an emulator for the halo mass function over group and cluster mass scales for a range of cosmologies, including the effects of dynamical dark energy and massive neutrinos.
- Code can be found here: [`MiraTitanHMFemulator`](https://github.com/SebastianBocquet/MiraTitanHMFemulator)

#### McClintock et al. 2019 - [The Aemulus Project. II. Emulating the Halo Mass Function](https://ui.adsabs.harvard.edu/abs/2019ApJ...872...53M/abstract)

- [Aemulus Project website](https://aemulusproject.github.io/)
- We present a halo mass function emulator and demonstrate improved accuracy relative to state-of-the-art analytic models

#### [Emulators for the nonlinear matter power spectrum beyond Λ CDM](https://ui.adsabs.harvard.edu/abs/2019PhRvD.100l3540W/abstract)

- We propose a computationally cheap method to create an emulator for modified gravity models by utilizing existing emulators for Λ CDM


## Halo Mass - Concentration Relation 

#### Kwan et al. 2013 - [Cosmic Emulation: The Concentration-Mass Relation for wCDM Universes](https://ui.adsabs.harvard.edu/abs/2013ApJ...768..123K/abstract)

- We present a simple prediction scheme, a cosmic emulator, for the concentration-mass (c-M) relation as a function of cosmological parameters for wCDM models.
- Code can be found [here](https://www.hep.anl.gov/cosmology/CosmicEmu/)

## Galaxy Clustering and Galaxy-Galaxy Lensing

#### [Cosmology with galaxy-galaxy lensing on non-perturbative scales: emulation method and application to BOSS LOWZ](https://ui.adsabs.harvard.edu/abs/2020MNRAS.492.2872W/abstract)

- We describe our non-linear emulation (I.e. interpolation) framework that combines the [[Halo Occupation Distribution]] galaxy bias model with N-body simulations of non-linear structure formation, designed to accurately predict the projected clustering and galaxy-galaxy lensing signals from luminous red galaxies in the redshift range 0.16 < z < 0.36 on comoving scales 0.6 < rp < 30 h^{-1} Mpc.

#### [Dark Quest. I. Fast and Accurate Emulation of Halo Clustering Statistics and Its Application to Galaxy Clustering](https://ui.adsabs.harvard.edu/abs/2019ApJ...884...29N/abstract)

- **Important**
- We develop DARK EMULATOR, which enables fast and accurate computations of the halo mass function, halo-matter cross-correlation, and halo autocorrelation as a function of halo masses, redshift, separations, and cosmological models based on principal component analysis and Gaussian process regression for the large-dimensional input and output data vector.

#### Miyatake et al. 2021 - [Cosmological inference from emulator based halo model I: Validation tests with HSC and SDSS mock catalogs](https://arxiv.org/abs/2101.00113)

- We present validation tests of emulator-based halo model method for cosmological parameter inference based on the Dark Emulator developed by Nishimichi et al. 

#### Zhai et al. 2019 - [The Aemulus Project. III. Emulation of the Galaxy Correlation Function](https://ui.adsabs.harvard.edu/abs/2019ApJ...874...95Z/abstract)

- Using the N-body simulations of the AEMULUS Project, we construct an emulator for the nonlinear clustering of galaxies in real and redshift space

## Weak Lensing Convergence Map

#### [Investigating Cosmological GAN Emulators Using Latent Space Interpolation](https://ui.adsabs.harvard.edu/abs/2020arXiv200410223T/abstract)

- Recent results show that GANs can be used as a fast, efficient and computationally cheap emulator for producing novel weak lensing convergence maps as well as cosmic web data in 2-D and 3-D
- We train a GAN to produce both weak lensing convergence maps and dark matter overdensity field data for multiple redshifts, cosmological parameters and modified gravity models
- Code used in this work can be found on Github: [`cw_wl_GAN`](https://github.com/AndriusT/cw_wl_GAN)

## Lyman-$\alpha$ Forest

#### [An emulator for the Lyman- α  forest in beyond- Λ CDM cosmologies](https://ui.adsabs.harvard.edu/abs/2020arXiv201115127P/abstract)

- We present a Gaussian process emulator modelling the 1D flux power spectrum as a function of the amplitude and slope of the small-scale linear matter power spectrum, and the state of the intergalactic medium at the epoch of interest ($2<z<4$).

#### [Bayesian emulator optimisation for cosmology: application to the Lyman-alpha forest](https://ui.adsabs.harvard.edu/abs/2019JCAP...02..031R/abstract)

- We introduce an emulation procedure that employs Bayesian optimisation of the training set for a Gaussian process interpolation scheme

#### [An emulator for the Lyman-α forest](https://ui.adsabs.harvard.edu/abs/2019JCAP...02..050B/abstract)

- We construct an emulator for the Ly$\alpha$ forest flux power spectrum from 21 small simulations using Latin hypercube sampling and Gaussian process interpolation.

## 21-cm Signal

#### Kern et al. 2017 - [Emulating Simulations of Cosmic Dawn for 21 cm Power Spectrum Constraints on Cosmology, Reionization, and X-Ray Heating](https://ui.adsabs.harvard.edu/abs/2017ApJ...848...23K/abstract)

- We use machine learning algorithms to build a fast emulator that can accurately mimic an expensive simulation of the 21 cm signal across a wide parameter space.

#### Cohen et al. 2020 - [Emulating the global 21-cm signal from Cosmic Dawn and Reionization](https://ui.adsabs.harvard.edu/abs/2020MNRAS.495.4845C/abstract)

- `21cmGEM` - the first emulator of the global 21-cm signal from Cosmic Dawn and the EoR. The smoothness of the output signal is guaranteed by design. We train neural networks to predict the cosmological signal using a database of ∼30 000 simulated signals which were created by varying seven astrophysical parameters
- The code and model are available [here](https://people.ast.cam.ac.uk/~afialkov/Publications.html)

## Likelihood 

#### [Cosmological parameter estimation via iterative emulation of likelihoods](https://ui.adsabs.harvard.edu/abs/2020MNRAS.499.5257P/abstract)

- We propose a new approach to parameter estimation based on an iterative Gaussian emulation of the target likelihood function
- Has connection to [[ML - Simulation-based Inference]]

## Galaxy Model 

### Galaxy Formation Model 

#### [Ultra-fast model emulation with PRISM; analyzing the Meraxes galaxy formation model](https://ui.adsabs.harvard.edu/abs/2020arXiv201114530V/abstract)

- We demonstrate the potential of an emulator-based approach to analyzing galaxy formation models in the domain where constraining data is limited. We have applied the open-source Python package PRISM to the galaxy formation model Meraxes. 
- [`PRISM` - An alternative to MCMC for rapid analysis of models](https://github.com/1313e/PRISM)

### Stellar Population Model

#### [SPECULATOR: Emulating Stellar Population Synthesis for Fast and Accurate Galaxy Spectra and Photometry](https://ui.adsabs.harvard.edu/abs/2020ApJS..249....5A/abstract)

 - `SPECULATOR` -- a fast, accurate, and flexible framework for emulating stellar population synthesis (SPS) models for predicting galaxy spectra and photometry.
 - Code is available on Github: [`speculator`](https://github.com/justinalsing/speculator)
