Viper runs via
```
python3 viper.py "<data files>" <template file> <parameters>
```
whereby the use of a template file is optional.


# File description

## Static Input Files

All static input files are stored in the lib/ < instrument > directory. Depeneding on the selected instrument and
reduction, the following files are needed:
• FTS Cell Spectrum
• Synthetic Telluric Spectra
• blaze, wavesolution (just for CRIRES; possibly removed soon)
The FTS Cell Spectrum varies for all instrument, depending on the wavelength range and present molecules in
the cell. The telluric spectra are needed if the user wants to make use of the telluric forward modelling. The
spectrum of each molecule is stored in a seperated file. Furthermore, the telluric spectra of the optical range and
NIR wavelength range are stored seperately to ensure a faster read in of the corresponding files and therefore
a faster data reduction. All telluric spectra, as delivered together with the viper source code, were generated
using the Molecfit software.



# Parameters

## Parameters for running viper

The following parameters are used for the modelling process and have an influence on the final results.

| Parameter | Description |
|-----------|------------ |
|tplname| Filename of template.<br />Value = input\_tpl.fits<br />If no template is chosen, the template will set to 1. 
|inst| Select instrument.<br />Type  = String; Default = TLS<br />Value = CES<br />Value = CRIRES (CRIRES+)<br />Value = KECK<br />Value = OES (Ondrejov)<br />Value = TLS<br />Value = UVES 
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


## Additional Plotting Parameters for viper

Additional plotting options to study and analyse the quality of the data and reduction. All a switched off by
default.

| Parameter | Description |
|-----------|------------ |
|demo| Demo plots. <br /> Value = 1, then plot raw data <br /> Value = 2, then plot the IP (start guess) <br /> Value = 4, then plot the stellar template <br /> Value = 8, then plot a simple call to the forward model <br /> Value = 16, then plot a wrapper to fit the continuum <br /> Value = 32, then plot a wrapper to fit the wavelength solution <br /> Value = 64, then plot the fit using start parameters <br /> e.g. Value = 7, then plot first three options from above (1+2+4) 
|infoprec| Prints and plots information about precision estimates for the star and the iodine. 
|look| See final fit of chunk and pause. <br /> Type = Slice; Default = None <br /> e.g. Value = 7:10, then show plots for orders 7,8,9 <br /> e.g. Value = 8,12,13, then show plots for orders 8,12,13 <br /> If option is used without additional value, all orders are plotted. 
|lookfast| See final fit of chunk without pause. <br /> Type = Slice; Default = None <br /> e.g. Value = 7:10, then show plots for orders 7,8,9 <br /> e.g. Value = 8,12,13, then show plots for orders 8,12,13 <br /> If option is used without additional value, all orders are plotted. 
|lookguess| Show initial model. <br /> e.g. Value = 7:10, then show plots for orders 7,8,9 <br /> e.g. Value = 8,12,13, then show plots for orders 8,12,13 <br /> If option is used without additional value, all orders are plotted. 
|lookpar| See parameter of chunk. <br /> e.g. Value = 7:10, then show plots for orders 7,8,9 <br /> e.g. Value = 8,12,13, then show plots for orders 8,12,13 <br /> If option is used without additional value, all orders are plotted. 
|lookres| Analyse the residuals. <br /> e.g. Value = 7:10, then show plots for orders 7,8,9 <br /> e.g. Value = 8,12,13, then show plots for orders 8,12,13 <br /> If option is used without additional value, all orders are plotted. 