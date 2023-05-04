# Post-processing of RV data


| <img src="https://user-images.githubusercontent.com/77435060/236143450-20ff9670-d6bf-4747-8b7a-bb1d81aead5e.png" width="400"> |
|:--:| 
| *GUI to use vpr.py for post-processing* |



# Study output parameter

| <img src="https://user-images.githubusercontent.com/77435060/236148629-96a00380-de20-4805-abdb-7adc4a98aa6a.png" width="300">  <img src="https://user-images.githubusercontent.com/77435060/236148789-6bbce4b9-2f5a-4146-93f5-f4c505ad3c31.png" width="250"> |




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