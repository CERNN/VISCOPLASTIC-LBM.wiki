# `lbm.var`

* `DOUBLE_PRECISION ` or `SINGLE_PRECISION` - defines if will be using double or float precision.
* `D3Q19` or `D3Q27` - defines the velocity set used for LBM. If desired 2D fluid simulation (IBM not supported), it is recommended to set one domain direction with length 1 and periodic.
* `#define IBM` - Enables the IBM, comment to disable
* `ID_SIM` - Defines the simulation ID on which all exports will be saved under the folder `PATH_FILES\ID_SIM`
* `PATH_FILES` - Defines the main folder path where the results will be saved.
* `N_STEPS` - Defines the maximum number of time steps that will be performed.
* `MACR_SAVE` - Defines the time interval that macroscopic properties (ie. rho, ux, uy, uz,..) will be saved.
* `DATA_STOP` - Enables or disables simulation stop condition based on treated data.
* `DATA_SAVE` - Enables or disables export of treated data.
* `CHECKPOINT_SAVE` - Defines time interval on which a checkpoint for all simulation properties will be saved. Allowing to return to this state in case of a sudden stop.
* `INI_STEP` - Initial step of the simulation. It automatically gathers if started from a checkpoint.
* `RANDOM_NUMBERS` - Enables or disables the creation of a random number for each lattice.
* `SIMULATION_FOLDER_LOAD_CHECKPOINT` -
* `N_GPUS` -  Number of GPUs being utilized.
* `GPUS_TO_USE[N_GPUS]` -  Device number of the GPUs being utilized. Multiple GPUs can be simulated in a single device by using the same index repeatedly eg.: `GPUS_TO_USE[N_GPUS] = {0,0,0,0};` configure as 4 GPUs.
* `NX`, `NY`,  `NZ_TOTAL` - Domain size in x,y,z directions. `NZ_TOTAL` is divided by `N_GPUS`, creating `N_GPUS` domains with `NZ` length.
* `TAU` - Defines relaxation time. Tau > 0.5 && Tau !=1
* `RHO_0` - Defines value for the initial rho-field.
* `FX`, `FY`, `FZ` - Defines the body forces applied to the fluid.


