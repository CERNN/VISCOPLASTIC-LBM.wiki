
## Setting a problem

In order to configure a problem is necessary to change some files.

## Changing simulation parameters

_[var.h](../src/CUDA/var.h)_
* To change precision (single or double) and velocity set used, alter the field `PRECISION AND VEL. SET DEFINES`.
* To change output options, as intervals between saving macroscopics, the ID (identification), output folder path, etc. alter the field `OUTPUT DEFINES`.
* To change the data treatment, its frequency, use it as stop condition, save it, etc. alter the field `DATA TREATMENT DEFINES`. 
* To change the initialization mode, alter the field `INITIALIZATION LOADING DEFINES`.
* To change LBM parameters, as tau, lattice size, pressure and velocity values for boundary conditions, etc. alter the field `SIMULATION DEFINES`.

### Boundary Conditions

1. Select a template in _CUDA/boundaryConditionsBuilder/_ and copy it to the same folder. Rename it with the name of the boundary conditions that will be implemented.
2. Alter the functions `gpuBuildBoundaryConditions()` in the file copied to change the boundary conditions to the desired ones, following the template examples.
3. If any boundary condition not implemented is required, the nodes using it must be classified as `BC_SCHEME_SPECIAL` and the function `gpuSchSpecial()` must be updated to treat the special case.
4. Copy the file to the folder with the _[main.cu](../src/CUDA/main.cu)_. Remove any other boundary condition implementation from the folder _CUDA/_.


![images.png](https://github.com/CERNN/VISCOPLASTIC-LBM/blob/master/doc/Images/directions.png)

**Figure 1** - Directions (north, south, east, west, front, back) and axis (x, y, z).

Observations: 
* The file _[nodeTypemap.h](../src/CUDA/structs/nodeTypeMap.h)_ contains the boundary conditions schemes (Zou-He, bounce back, free slip, etc.). The folder _CUDA/boundaryConditionsSchemes/_ contains its implementation. It should be noticed that not all schemes are available for D3Q27 nor all the combinations of schemes and directions (e.g. Zou-He is not available for edges or corners).
* Check compatibility between the boundary conditions scheme used and the collision operator (e.g. Zou-He implemented is not suitable for collision with force term).
* Do not forget to change the author name in the file before upload or share it.
* No case validation is guaranteed. Check it with the author if required.