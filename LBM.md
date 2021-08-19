# `lbm.var`

`DOUBLE_PRECISION ` or `SINGLE_PRECISION` - defines if will be using double or float precision.

`#define IBM` - Enables the IBM, comment to disable

`ID_SIM` - 

`PATH_FILES` - 

`N_STEPS` - 

`MACR_SAVE` -

`DATA_STOP` -

`DATA_SAVE` -

`CHECKPOINT_SAVE` -

`INI_STEP` -

`RANDOM_NUMBERS` -

`SIMULATION_FOLDER_LOAD_CHECKPOINT` -

`N_GPUS` -  Number of GPUs being utilized.

`GPUS_TO_USE[N_GPUS]` -  Device number of the GPUs being utilized. Multiple GPUs can be simulated in a single device by using the same index repeatedly eg.: `GPUS_TO_USE[N_GPUS] = {0,0,0,0};` configure as 4 GPUs.

`NX`, `NY`,  `NZ_TOTAL` - Domain size in x,y,z directions

`U_MAX` -

`TAU` - 

`RHO_0` -

`FX`, `FY`, `FZ` -


