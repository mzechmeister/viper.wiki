# Post-processing of RV data

The viper package comes along with the additional script `vpr.py`, which allows to study the output. It easily can be used like

```
vpr tmp.rvo.dat -avg mean
```

together with additional options, described in detail in the table below. The outputs of Fig. 1 were generated using the following comment:

```
vpr GJ588_test_jana.rvo.dat -avg mean -cen -ocen
```

whereby the left plot appears first. By pressing enter in the console the right plot appears. If the user is interested in just one of the plot instead of both, the additional option `-plot` can be used. Typing `-plot rv` will result in the left plot, while `-plot rvo` will end up in the right plot.
The option `-ocen` subtract a mean value from each individual orders. This is helpful in case of shifts between orders caused by the instrument or calibration errors. Due to this option the errors of the combined RVs will be reduced, as it is calculated using the standard deviation from all selected orders. Additionally, the option `-cen` centers the final RVs by subtracting the mean value.

| <img src="https://user-images.githubusercontent.com/77435060/236153307-1e05c8c4-dcc5-4b14-8195-e2fb5ded74ba.png" width="300">  <img src="https://user-images.githubusercontent.com/77435060/236153338-ed2129c8-c0fb-4395-849e-680e283fee1e.png" width="300"> |
|:--:| 
| **Fig. 1:** Output from `vpr.py`. Left: Final RVs of all observations after subtracting the mean values from each individual order. Right: RVs of all orders for all observations (bottom) together with the RV rms for each order. |

`vpr.py` offers by now two weighting options called by the parameter `-avg`. The default is `-avg wmean` using a weighted mean based on the errors of the RVs of the single orders. This helps suppressing the influence of problematic orders with large errors. The user should be aware that using wmean together with `-ocen` will change the calculated RVs. By using `-avg` mean the RVs from all orders are weighted equally and `-ocen` will have no influence on the final RVs, but just on the errors.

For a faster and more intuitive study of the data, the package comes along with a GUI (`GUI_vpr.py`). When starting the GUI, Fig. 2 will appear to the user, showing all options to plot the RV data. After the corresponding file is selected, the user can chose which orders can be combined, if the RV values should be centered and which kind of weighting is wanted. The buttons <kbd>Plot BJD-RV</kbd> and <kbd>Plot o-rv</kbd> allow an easy switch between plotting options as already introduced in Fig. 1. The <kbd>Save</kbd> button will save the revised RV values in an additional file, by printing BJD, RV and e_RV for all observations.

| <img src="https://user-images.githubusercontent.com/77435060/236143450-20ff9670-d6bf-4747-8b7a-bb1d81aead5e.png" width="400"> |
|:--:| 
| **Fig. 2:** GUI to use `vpr.py` for post-processing |

# Study output parameter

If, beside of the RVs, the user is interested in a detailed study of the quality of the reduction, the plots of the modeled parameters can be helpful (Fig. 3). Here the user can chose between all parameters stored in the `tmp_par.dat` file. These parameters can be plotted vs BJD, the observations number n or the single orders. Depending on the selection, the  observation number n or the single orders are color coded. If the user prefers the console over the GUI, the right plot of Fig. 3 can also be produced via:

```
vpr tmp -plot par -parcolx BJD -parcoly norm2
```

Additionally, it it possible to plot the residuals of all observations and orders against each other (Fig. 4). To generate the plot as shown in Fig. 4 via console, type:

```
vpr -res res -nset [‘seq -s, 0 27‘] -oset [8] -ressep 5000
```

with `-ressep` being the offset between the observations.

Moving the mouse over the parameter names in the GUI shows the help text for the most important parameters
and options.

Please be aware, that the `tmp_rvo.dat` as well as the `tmp_par.dat` will be overwritten with any new
reduction, if the `-tag` option is not used. Likewise, the `res` directory will be cleared and should be stored
under another name if the user wants to save the residual values of the last reduction run.

| <img src="https://user-images.githubusercontent.com/77435060/236148629-96a00380-de20-4805-abdb-7adc4a98aa6a.png" width="300">  <img src="https://user-images.githubusercontent.com/77435060/236148789-6bbce4b9-2f5a-4146-93f5-f4c505ad3c31.png" width="300"> |
|:--:| 
| **Fig. 3:** Output from `vpr.py`. *Left:* Look of GUI showing parameter plotting options. *Right:* Parameter plot showing the `norm0` parameter vs BJD with color plotted spectral orders. 

| <img src="https://user-images.githubusercontent.com/77435060/236149789-dcebb815-27fc-497e-aa30-4d4fa80d18ff.png" width="300"> <img src="https://user-images.githubusercontent.com/77435060/236149808-6df56966-2bf5-44e2-ac90-6cc305ee2d8c.png" width="300"> |
|:--:| 
| **Fig. 4:** Output from `vpr.py`. *Left:* Look of GUI showing residual plotting options. *Right:* Residual plot showing the residuals of all observations for a single order. |


# Parameter description of vpr.py

| Parameter | Description |
|-----------|------------ |
|avg| Average typ (mean, weighted mean). <br /> Type = String; Default = wmean <br /> Value = mean, then use mean of selected orders <br /> Value = wmean, then use weighted mean of selected orders (by errors) 
|cen| Center RVs to zero median. <br /> Default = None 
|cmp| Compare two time series. <br /> Type = String; Default = None <br /> e.g. Value = tmp2.rvo.dat 
|cmpocen| Center orders (subtract order offset) of comparison. <br /> Default = None 
|cmposet| Index for order subset of comparison. <br /> Type = String; Default = None <br /> e.g. Value = 7:10, then calculate RV mean for orders 7,8,9 <br /> e.g. Value = 8,12,13, then calculate RV mean for orders 8,12,13 
|ocen| Center orders (subtract order offset). <br /> Default = None 
|offset| RV plotting offset for rvo plot. Just for option -plot nrvo. <br /> Type = Float; Default = 400 <br /> e.g. Value = 100 
|oset| Index for order subset. Just for option -res.<br /> Type = String; Default = None <br /> e.g. Value = 7:10, then calculate RV mean for orders 7,8,9 <br /> e.g. Value = 8,12,13, then calculate RV mean for orders 8,12,13 
|parcolx| Column name for plot par x-axis. Just for option -plot par. <br /> Type = String <br /> e.g. Value = BJD 
|parcoly| Column name for plot par y-axis. Just for option -plot par. <br /> Type = String <br /> e.g. Value = norm0 
|plot| List of plot tasks.<br /> Type = String; Default = ['rv', 'rvo'] <br /> e.g. Value = rv, plots BJD vs RV <br /> e.g. Value = rvo, plots uncombined rv values for all spectral orders <br /> e.g. Value = nrvo, plots uncombined rv values for all spectral orders <br /> e.g. Value = par, plots the modelled parameters 
|save| Filename to save altered RVs. <br /> Type = String; Default = tmp.dat <br /> e.g. Value = tmp\_new.dat 
|res| Plot residuals stacked (folder name) <br /> Type = String; Default = res <br /> e.g. Value = res\_test 
|ressep| Separation between traces (tip: 5 rms) <br /> Type = Float; Default = 1. <br /> e.g. Value = 5.5 