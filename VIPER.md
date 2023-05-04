# viper - Velocity and IP EstimatoR

(**Work in progress** - more to come)

## Important changes towards older versions

1. Using a viper version from 2023 onward, some parameter names have changed towards older versions for a better clarification:

* vg -> rv_guess <br />
* dega -> deg_norm <br />
* degb -> deg_wave <br />
* degc -> deg_bkg <br />

2. In the past the plotting of the modeled chunks was the default, which is not the case any longer. If the user is still interested in watching the plots, the option `-lookfast` will run through the plots, just like in older versions. Furthermore, using `-look` will show the plots and pause, allowing a detailed study of the data.

## Get started

### Installation and System Requirements

Viper runs with Python3 and with the need of the following standard packages: numpy,
scipy, astropy, argparse, datetime and gnuplot.

Download viper via:
`git clone https://github.com/mzechmeister/viper.git` <br />
No further installation is needed.

Create shortcuts:
```
ln -s $PWD/viper/viper.py ~/bin/viper
ln -s $PWD/viper/vpr.py ~/bin/vpr
ln -s $PWD/viper/GUI_viper.py ~/bin/viper_gui
ln -s $PWD/viper/GUI_vpr.py ~/bin/vpr_gui
```

### Running viper

To run viper whether use the GUI GUI_viper.py or run it via the console:

`python3 viper.py "<data files>" <template file> <parameters>`

A simple example using the test datasets would be:

`viper "data/TLS/hd189733/*" data/TLS/Deconv/HARPS*fits -oset 19:21 -nset :4`  

This runs from order 19 (inclusive) to 21 (exclusive) for the first 4 observational files.


## The Algorithm

The main concept of viper is using the forward modelling as described in Butler et al. (1996). Hereby a stellar reference template $I_{stellar}$ is multiplied with the cell FTS $T_{cell}$ and afterwards convolved with the instrument profile $IP$ as well as multiplied with a normalization $k$:

$I_{m}\ {=} \ k \ [ T_{cell} \ (\lambda) \ I_{stellar} \ (\lambda+\delta\lambda)] \ast IP$

By optimizing the parameters of the normalization, wavelength solution, IP and RV shift, the goal is to make this generated model fit best with the observation $I_{m}$, for which the RV should be estimated. In this way a correction of instrument instabilities is possible which allows high precision RV measurements.

The error of the RV $e_{RV}$ by combining the RV measurements of several orders from one observation is calculated by:

$e_{RV}\ {=} \ \frac{std(RV[orders])} {\sqrt{n_{orders}}}$

with $n_{orders}$ being the number of selected orders.

###  Including telluric forward modelling 

As for observations in the optical requiem the telluric lines of the atmosphere are mostly negligible, they are not in the infra-red (IR) or near-infra-red (NIR). One common way to deal with the tellurics is to use additional correction codes, like e.g. Molecfit, to remove the tellurics from all observed spectra. While it would be still possible to do that and use the corrected data files as input, VIPER also offers an option of telluric forward modelling. To do so, the equation above can be extended the following way:

$I_{m}\ {=} \ k \ [ T_{cell} \ (\lambda) \ T_{atm} \ (\lambda) \ I_{stellar} \ (\lambda+\delta\lambda)] \ast IP $

Hereby $T_{atm}$ represents the telluric models, which is a product of the model from all present molecules in the given wavelength range. In case of K-band in the NIR, water, methane and other molecules play an important role  

$T_{atm} \ (\lambda) \ {=} \ T_{H_2O} \ (\lambda) \  T_{CH_4} \ (\lambda) \  T_{CO_2} \ (\lambda) \  T_{N_2O} \ (\lambda) $

For the modelling a synthetic standard model (produced with Molecfit) for each molecule with fixed airmass and PWV of 1 is used. During the optimization procedure the scaling coefficient will be estimated for each molecule

$T_{molecule} \ (\lambda) \ {=} \ T_{molecule} \ (airm=1, \ pwv=1) ^ {coeff} $
