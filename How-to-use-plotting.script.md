# Introduction
__Note: For using using this plotting script you must generate your input files using `gen.script` or make files following the convention listed in the "Convention followed" page__  

For plotting put the `plotting_new.script` in the folder of your input files after you have finished simulating.  
eg. path of your input files is `/home/user/Structure_1/` and output files is `/home/user/Structure_1/OUT`, then put `plotting_new.script` in `/home/user/Structure_1/`  

Note that only the most common arguments used in gnuplot are specified by the variables of the `plotting.script` to keep the script simple. Further modification and fine-tuning should be done using the output scripts (which are explained below), got after running plotting.script.

After `plotting.script` running successfully you will get output windows or pictures(`<prefix>.png`) as specified in your script. It will also generate scripts for `gnuplot` as well. The names are as follows

|Simulation type|Output script (`gnuplot`)|
|-|-|
|Band|`Plot_band_<prefix>.script`|
|DOS|`Plot_dos_<prefix>.script`|
|PDOS|`Plot_pdos_<prefix>.script`|

You don't need to run them if run you have run `plotting.script`. Because `plotting.script` generates and runs these files when `plotting.script` is executed. But you can further modify and fine tune those output script files easily to get your intended output plot. If you have made your intended changes in these output script files, you need to run these output script files and not `plotting.script` file. Running `plotting.script` will overwrite any changes done to the output script files. These files are for `gnuplot`, so you can copy paste the command written in these output script files in `gnuplot` for further verification.

# Definition of the used variables
## Switches
* Use `1` for generating that file and `O` for not generating.

|Keyword|Plot|
|-|-|
|`CRE_BAND_PLT`|Band diagram|
|`CRE_DOS_PLT`|DOS|
|`CRE_PDOS_PLT_PER_ATOM`|PDOS (atom)|
|`CRE_PDOS_PLT_PER_ORBITAL`|PDOS (orbital)|
|`CRE_PNG`|Use `1` creating png file, `0` for plotting gnuplot window|
## Manual prefix _(only use if necessary)_
Use `1` to turn on and `0` in `MANUAL_PREFIX` to turn on manual prefix. Disabling manual prefix means prefix will be automatically detected. _Recommended to use `0` here. Use only if your prefix is not getting detected properly_

Provide your prefix in `PREFIX` when manual prefix is on.


## Plotting Band Structure

|Keyword|Description|
|-|-|
|`AUTO_KP_FROM_BAND_NSCF_INPUT`|`1` for automatically getting the names of K points (high symmetry points). `0` for manually providing it through `KP_NAME`|
|`KP_NAME`| For manually providing the names of the K points when `AUTO_KP_FROM_BAND_NSCF_INPUT=0`. Use "{/Symbol G}" or Γ for gamma. eg. `(M "{/Symbol G}" K M)`|
|`Y_RANGE_BND`|Plotting range in the Y axis (`yrange`). Put the values as `(lowerLimit upperLimit)` eg. `(-5 4)`. Keep it empty like this `( )` for plotting the whole range|
|`DRAW_VERTICAL_LINES`|Draw lines at the high symmetry points|
|`VERTICAL_LINE_COLOR`|Color of the vertical lines|
|`LINE_COLOR_BAND`|Set color (`lc`). See the gnuplot reference for which color number to use|
|`LINE_WIDTH_BAND`|Set line width (`lw`)|
|`FERMI_LINE_COLOR`|Fermi level line color|
|`BND_LEGEND`|Legend of line|
|`Y_LBL_BND`|Label of the Y axis (`ylabel`)|
|`X_LBL_BND`|Label of the X axis (`xlabel`)|
|`TEXT_BND`|Put additional text in the plot|
|`L_POS`|Set position of the additional text, eg. `(1 2)`|
|`FONT_SIZ`|Size of the fonts|


## Plotting DOS

|Keyword|Description|
|-|-|
|`Y_RANGE_DOS`|Plotting range in the Y axis (`yrange`). Put the values as `(lowerLimit upperLimit)` eg. `(-5 4)`. Keep it empty like this `( )` for plotting the whole range|
|`X_RANGE_DOS`|Plotting range in the X axis (`xrange`). Put the values as `(lowerLimit upperLimit)` eg. `(-5 4)`. Keep it empty like this `( )` for plotting the whole range|
|`LINE_COLOR_DOS`|Set color (`lc`). See the gnuplot reference for which color number to use|
|`LINE_WIDTH_DOS`|Set line width (`lw`)|
|`DOS_LEGEND`|Legend of line|
|`Y_LBL_DOS`|Label of the Y axis (`ylabel`)|
|`X_LBL_DOS`|Label of the X axis (`xlabel`)|


## Plotting PDOS

|Keyword|Description|
|-|-|
|`Y_RANGE_PDOS`|Plotting range in the Y axis (`yrange`). Put the values as `(lowerLimit upperLimit)` eg. `(-5 4)`. Keep it empty like this `( )` for plotting the whole range|
|`X_RANGE_PDOS`|Plotting range in the X axis (`xrange`). Put the values as `(lowerLimit upperLimit)` eg. `(-5 4)`. Keep it empty like this `( )` for plotting the whole range|
|`PDOS_LEGEND`|Legend of line|
|`Y_LBL_PDOS`|Label of the Y axis (`ylabel`)|
|`X_LBL_PDOS`|Label of the X axis (`xlabel`)|
|`D_QEE`|Put the path of bin folder of QE|
|`COLORS_ATOM`|Color of the lines of for PDOS (atom contribution). Provide values for each atom type, eg. if you have 3 types of atoms then you can write `(4 6 10)`. The number of the color values are provided in gnuplot reference|
|`COLORS_ORBITAL`|Color of the lines of for PDOS (orbital contribution). Provide values for each orbital type, eg. if you have 9 types of atoms then you can write `(4 14 6 1 3 13 11 10 16)`. The number of the color values are provided in gnuplot reference|
|`COLORS_HETER`|Color of the line for heterostructure|
|`LINE_WIDTH_PDOS`|Line width|

If you are not sure about how many colors you need to set, you can run the code once (and obviously running like this will give error but it's OK for this time.) and look for `SET UNIQUE COLORS` in the output of the terminal.

