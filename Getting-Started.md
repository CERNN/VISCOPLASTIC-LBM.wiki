
## Setting a problem

In order to configure a problem is necessary to change some files.

### Changing simulation parameters

* To change precision (single or double) and velocity set used, alter the field `PRECISION AND VEL. SET DEFINES`.
* To change output options, as intervals between saving macroscopics, the ID (identification), output folder path, etc. alter the field `OUTPUT DEFINES`.
* To change the data treatment, its frequency, use it as stop condition, save it, etc. alter the field `DATA TREATMENT DEFINES`. 
* To change the initialization mode, alter the field `INITIALIZATION LOADING DEFINES`.
* To change LBM parameters, as tau, lattice size, pressure and velocity values for boundary conditions, etc. alter the field `SIMULATION DEFINES`.

### Boundary Conditions

1. Select a template in _CUDA/boundaryConditionsBuilder/_ and copy it to the same folder. Rename it with the name of the boundary conditions that will be implemented.
2. Alter the functions `gpuBuildBoundaryConditions()` in the file copied to change the boundary conditions to the desired ones, following the template examples.
3. If any boundary condition not implemented is required, the nodes using it must be classified as `BC_SCHEME_SPECIAL` and the function `gpuSchSpecial()` must be updated to treat the special case.
4. Copy the file to the folder with the _[main.cu](../../blob/master/src/CUDA/main.cu)_. Remove any other boundary condition implementation from the folder _CUDA/_.


![images.png](https://github.com/CERNN/VISCOPLASTIC-LBM/blob/master/doc/Images/directions.png)

**Figure 1** - Directions (north, south, east, west, front, back) and axis (x, y, z).

Observations: 
* The file _[nodeTypemap.h](../../blob/master/src/CUDA/structs/nodeTypeMap.h)_ contains the boundary conditions schemes (Zou-He, bounce back, free slip, etc.). The folder _CUDA/boundaryConditionsSchemes/_ contains its implementation. It should be noticed that not all schemes are available for D3Q27 nor all the combinations of schemes and directions (e.g. Zou-He is not available for edges or corners).
* Check compatibility between the boundary conditions scheme used and the collision operator (e.g. Zou-He implemented is not suitable for collision with force term).
* Do not forget to change the author name in the file before upload or share it.
* No case validation is guaranteed. Check it with the author if required.

* A 2D problem can be simulated by making one dimension with length 1 and applying a periodic condition to it.

* For boundary conditions involving the IBM check its section.


### Changing initialization

_[lbmInitialization.cu](../src/CUDA/lbmInitialization.cu)_
* Update `gpuMacrInitValue()` to change initial macroscopics.
* Update `gpuInitialization()` to change initialization (default is equillibrium populations).

_[var.h](../src/CUDA/var.h)_
* Change initialization mode to load macroscopics or populations from checkpoint.


### Non-Newtonian Fluids
* Currently it is supported by three kinds of generalized Newtonian fluid models: Newtonian, Power-Law, and Bingham.
* To change between the types is necessary to uncomment the defines in _[var.h](../../blob/master/src/CUDA/var.h)_. A Newtonian fluid is the default fluid when both defines are commented out.
* The parameters of the constitutive equation for the case of non-Newtonian fluids can be modified on _[nnf.h](../../blob/master/src/CUDA/NNF/nnf.h)_.
* Other kinds generalized Newtonian fluid models can be added by editing `calcOmega` in _[nnf.h](../../blob/master/src/CUDA/NNF/nnf.h)_.

### Immersed Particles
The addition of immersed particles is implemented through the immersed boundary method (IBM). In this method, the particle is modeled as the surface of points that exerts a body force to the fluid. To add to the model:

1. Active the `#defineIBM` in _[var.h](../src/CUDA/var.h)_

2. Define the total number of immersed bodies in the system by modifying `NUM_PARTICLES` in _[ibmVar.h](../../blob/master/src/CUDA/IBM/ibmVar.h)_.

3. Define report interval as well particle and fluid density. 

4. For problems where gravity is present, modify its value in [ibmVar.h](../../blob/master/src/CUDA/IBM/ibmVar.h)_ . This does not apply a hydrostatic pressure to the system.

5. The particle creation occur in _[ibmParticlesCreation.cpp](../../blob/master/src/CUDA/IBM/ibmParticlesCreation.cpp)_, where the initial position and velocity needs to be defined. It is important to define the correct number of particles according to `NUM_PARTICLES` in `ibm.var`, otherwise illegal memory access can occur.

6. Set the boundary conditions for the immersed particles in the frontier: can be either periodic or wall. The changes are defined in _[ibmBoundaryCondition.h](../../blob/master/src/CUDA/IBM/ibmBoundaryCondition.h)_.

7. Set the Physical properties of the particles which are relevant for collision. It currently use a soft-sphere collision model based on Hertz contact theory _[ibmBoundaryCondition.h](../../blob/master/src/CUDA/IBM/ibmBoundaryCondition.h)_.


Observations: 
* 2D problems with IBM are not currently supported.
* It is recommended to modify only the particle density, leaving the `FLUID_DENSITY = 1`, making sure the correct mass conversions are respected.
* Currently, 2 geometries are supported: a fixed cylinder and fixed/moveable sphere. The process to create mesh of points is found in _[particle.cpp](../../blob/master/src/CUDA/IBM/structs/particle.cpp)_. Different geometries can created by modifying the proper parameters.

## Other changes


### Changing collision scheme

_[lbm.cu](../src/CUDA/treatData.cu)_
* The folder _CUDA/collisionSchemes/_ has the implementation for collision schemes. Copy and paste the content of the file with the desired collision to the function `gpuMacrCollisionStream()`, between the macroscopics saving (after `if(save){...}`) and the streaming.
* Compatibility between the boundary conditions and the collision must be checked (e.g. Zou-He not compatible with force).

### Adding macroscopic

_[macroscopics.h](../../blob/master/src/CUDA/structs/macroscopics.h)_
* Update constructor and desctructor (`macroscopics()`, `~macroscopics()`).
* Update memory allocation and deallocation, if the macroscopic is an array (`macrAllocation()`, `macrFree()`).
* Update `copyMacr()`.

_[lbm.cu](../../blob/master/src/CUDA/lbm.cu)_
* Update LBM bulk (`gpuMacrCollisionStream()` and `gpuUpdateMacr()`).

_[lbmInitialization.cu](../../blob/master/src/CUDA/lbmInitialization.cu)_
* Update LBM initalization (`gpuMacrInitValue()` and `gpuInitialization()`).

_[lbmReport.cpp](../../blob/master/src/CUDA/lbmReport.cpp)_
* Update saving functions (`saveMacrBin()`).

_[main.cu](../../blob/master/src/CUDA/main.cu)_
* If loading macroscopics from file is required, update where `LOAD_MACR` is.

_[var.h](../../blob/master/src/CUDA/var.h)_
* If loading macroscopics from file is required, update macroscopics file names to be loaded.

### Changing data treatment

_[macrProc.h](../../blob/master/src/CUDA/structs/macrProc.h)_
* Update `macrProc` struct, adding or deleting required treated variables.
* Update `macrProc` constructor and destructor (`macrProc()` and `~macrProc()`). 

_[treatData.cpp](../../blob/master/src/CUDA/treatData.cpp)_
* Update `treatData()` to alter treatment of macroscopics data.
* Update `printTreatData()` to alter the print of treated date.
* Update `stopSim()` to alter the conditions to stop simulation by treated data.
* Update `saveTreatData()` to alter the data to be saved.
