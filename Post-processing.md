# Post-processing of RV data

| <img src="https://user-images.githubusercontent.com/77435060/236143450-20ff9670-d6bf-4747-8b7a-bb1d81aead5e.png" width="400"> |
|:--:| 
| *GUI to use vpr.py for post-processing* |



# Study output parameter

If the user is beside of the RVs interested in a detailed study of the quality of the reduction, the plots of the modeled parameters can be helpful (Fig. ??). Here the user can chose between all parameters stored in the tmp_par.dat file. These parameters can be plotted vs BJD , the observations number n or the single orders . Depending on the selection, the  bservations number n or the single orders are color coded. If the user prefers the console over the GUI, the right plot of Fig. ?? can also be produced via:

```
1> python3 vpr.py tmp -plot par -parcolx BJD -parcoly norm2
```

Additionally, it it possible to plot the residuals of all observations and orders against each other (Fig. ??). To
generate the plot as shown in Fig. ?? via console, type:

```
1> python3 vpr.py -res res -nset [‘seq -s, 0 27‘] -oset [8] -ressep 5000
```

with -ressep being the offset between the observations.

Moving the mouse over the parameter names in the GUI shows the help text for the most important parameters
and options.

Please be aware, that the tmp_rvo.dat as well as the tmp_par.dat will be overwritten with any new
reduction, if the -tag option is not used. Likewise, the res directory will be cleared and should be stored
under another name if the user wants o save the residual values of the last reduction run.

| <img src="https://user-images.githubusercontent.com/77435060/236148629-96a00380-de20-4805-abdb-7adc4a98aa6a.png" width="300">  <img src="https://user-images.githubusercontent.com/77435060/236148789-6bbce4b9-2f5a-4146-93f5-f4c505ad3c31.png" width="300"> |
|:--:| 
| *Output from vpr.py. Left: Look of GUI showing parameter plotting options. Right: Parameter plot showing
the norm0 parameter vs BJD with color plotted spectral orders.* |

| <img src="https://user-images.githubusercontent.com/77435060/236149789-dcebb815-27fc-497e-aa30-4d4fa80d18ff.png" width="300"> <img src="https://user-images.githubusercontent.com/77435060/236149808-6df56966-2bf5-44e2-ac90-6cc305ee2d8c.png" width="300"> |
|:--:| 
| *Output from vpr.py. Left: Look of GUI showing residual plotting options. Right: Residual plot shhowing the
residuals of all observations for a single order.* |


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