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

### Detailed parameter description for viper

| Parameter | Description |
|-----------|------------ |
|tplname| Filename of template.<br />Value = input\_tpl.fits<br />If no template is chosen, the template will set to 1. |inst| Select instrument.<br />Type  = String; Default = TLS<br />Value = CES<br />Value = CRIRES (CRIRES+)<br />Value = KECK<br />Value = OES (Ondrejov)<br />Value = TLS<br />Value = UVES 
|fts| Filename of Cell FTS.<br />e.g. Value = CRp\_SGC2\_FTStmpl-HR0p007-WN3000-5000\_Kband.dat
|ip| IP model used for convolution.<br />Type = String; Default = g<br />Value = g (Gaussian)<br />Value = ag (asymmetric Gaussian)<br />Value = agr (asymmetric Gaussian with restricted skewness)<br />Value = sg (screwed Gaussian)<br />Value = mg (multi Gaussian) | 
|chunks| Number of chunks within one order.<br />Type = Integer; Default = 1<br />e.g. Value = 2 
|createtpl| Creation of telluric-free stellar template.<br />Default = None<br />If chosen, telluric lines will be removed from selected observations and orders, before generating a combined template.
|deg\_norm| Polynomial degree for flux normalization.<br />Type = Integer; Default = 3<br />e.g. Value = 2 
|deg\_norm\_rat| Rational polynomial degree of denominator for flux normalisation.<br />Type = Integer<br />e.g. Value = 2 
|deg\_wave| Polynomial degree for wavelength scale.<br />Type = Integer; Default = 3<br />e.g. Value = 2 
|deg\_bkg| Number of additional parameters (background).<br />Type = Integer; Default = 1<br />e.g. Value = 2 
|flagfile| Using a selected flag file to remove noisy regions.<br />Type = String; Default = None<br />e.g. Value = lib/CRIRES/flag\_file.dat 
|iphs| Half size of the IP.<br />Type = Integer; Default = 50<br />e.g. Value = 70<br />Use an even number. Make sure your IP is width enough. 
|iset| Borders of used pixel range.<br />Type = Integer<br />e.g. Value = 300 
|kapsig| Kappa sigma clipping value to detect outliers.<br />Type = Float; Default = 0<br />e.g. Value = 3.5 4.5, then use 3.5 for first and 4.5 for second clipping<br />e.g. Value = 0 4.5, then no first clipping and 4.5 for second clipping<br />e.g. Value = 4.5 0, then no second clipping and 4.5 for first clipping<br />e.g. Value = 3.5, then use 3.5 for both 
|molec| Molecular specifies; all: Automatic selection of all present molecules.<br />Type = String; Default = all<br />e.g. Value = H2O, then use model of water tellurics<br />e.g. Value = H2O CH4, then use model of water and methan tellurics<br />e.g. Value = all, then use models of all molecules present<br />Use together with -telluric add. 
|nset| Index for used spectrum files.<br />Type = Number of Integers; Default = 1 ?<br />e.g. if nset = :2, then use the first two files<br />e.g. if nset = 3:8, then uses file 3 to 8 
|nocell| No use of cell FTS for the modelling.<br />Default = None 
|oset| Index for used orders.<br />Type = Number of Integers; Default = 20<br />e.g. if oset = 13, then use just order 13<br />e.g. if oset = 13:16, then use just order 13, 14 and 15<br />e.g. if oset = 11,14,15 , then use just order 11, 14 and 15 
|oversampling| Value for oversampling the template data.<br />Type = Integer; Default = 1<br />e.g. Value = 3 
|rv\_guess| RV start guess in km/s.<br />Type = Float; Default = 1 <br />e.g. Value = 15.6<br />An offset of a few km/s is fine. 
|tag| Output tag for filename.<br />Type = String; Default = tmp<br />e.g. Value = cr2res\_GJ588 
|targ| Target name requested in SIMBAD.<br />Type = String; <br />e.g. Value = GJ588<br />Name conversion as given in SIMBAD Database. If chosen RA,DEC will be taken from the database instead from the file header. Recommended to obtain an accurate barycentric correction. 
|telluric| Dealing with telluric lines.<br />Type = String; Default = None<br />Value = mask, mask telluric lines<br />Value = sig, down weight telluric lines; use tsig parameter for weighting<br />Value = add, use telluric forward modeling<br />Value = add2, telluric forward modelling with combined coeff for non-water molecules 
|tellshift| Allow variable position shift of tellurics.<br />Default = None<br />If chosen, the position of the telluric lines will be optimized during the modelling process. Otherwise the position is fixed. Just one parameter for all selected molecules. 
|tsig| (Relative) sigma value for weighting for tellurics.<br />Type = Float; Default = 1<br />e.g. Value = 0.01 
|vcut| Trim the observation to a range valid for the model [km/s].<br />Type = Float; Default = 100<br />e.g. Value = 300 
|wgt| Weighted least square fit (employ data error).<br />Default = None 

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

Hereby $T_{atm}$ represents the telluric models, which is a product of the model from all present molecules in the given wavelength range. In case of K-band in the NIR, water, methane and other molecules play an important role (Fig. 

$T_{atm} \ (\lambda) \ {=} \ T_{H_2O} \ (\lambda) \  T_{CH_4} \ (\lambda) \  T_{CO_2} \ (\lambda) \  T_{N_2O} \ (\lambda) $

For the modelling a synthetic standard model (produced with Molecfit) for each molecule with fixed airmass and PWV of 1 is used. During the optimization procedure the scaling coefficient will be estimated for each molecule

$T_{molecule} \ (\lambda) \ {=} \ T_{molecule} \ (airm=1, \ pwv=1) ^ {coeff} $
