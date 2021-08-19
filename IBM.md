# `ibm.var`

## Particle Creation Properties
* `NUM_PARTICLES` - Defines the total number of particles in the model. Currently, the memory allocation and iterations are defined by this parameter.
* `IBM_MAX_ITERATION` - Currently IBM uses multi-direct-forcing scheme from Kang and Hassan ([http://doi.wiley.com/10.1002/fld.2304](http://doi.wiley.com/10.1002/fld.2304)). This parameter controls the maximum number of internal iteration that IBM will perform. A value of `1` returns a explicit diffuse method.
* `BREUGEM_PARAMETER` - Breugem [http://dx.doi.org/10.1016/j.jcp.2012.02.026](http://dx.doi.org/10.1016/j.jcp.2012.02.026) recommends that by displacing the IBM nodes by a certain factor, it will increase the accuracy of this method. This parameter controls how much the nodes are displaced inward in lattices units.
* `MESH_COULOMB` -  During node creation for particle, one can opt to modify the position of the nodes similar to how electric charges position in a surface (see [https://doi.org/10.1016/j.jcp.2005.03.017](https://doi.org/10.1016/j.jcp.2005.03.017)

* `FLUID_DENSITY` - Defines the fluid density. 
* `PARTICLE_DENSITY` - Defines the particle density. It is recommended to use the density ratio with  * * `FLUID_DENSITY` instead, while using `FLUID_DENSITY = 1.0`
* `GX`,`GY`,`GZ`  - Defines the gravity value for the IBM. Does not apply to a body force term to the fluid simulation.

* `IBM_THICKNESS` - Assumed boundary thickness for IBM, default value `1`.


## IBM Speed Optimization
* `IBM_PARTICLE_SHELL_THICKNESS`
* `IBM_PARTICLE_UPDATE_DIST`
* `IBM_PARTICLE_UPDATE_INTERVAL`
* `IBM_EULER_OPTIMIZATION`
* `IBM_EULER_SHELL_THICKNESS`
* `IBM_EULER_UPDATE_DIST`
* `IBM_EULER_UPDATE_INTERVAL`

## Simulation Save/Report Parameters
* `IBM_PARTICLES_SAVE` - Defines the period on which the particle center properties are exported. `false` value disables the export.
* `IBM_DATA_REPORT`- Defines the period on which the particle center properties are reported in the terminal . `false` value disables the report.
* `IBM_DATA_STOP` - Enables or disables simulation based on treat data of `stopSimIBM`. Eg. Particle reaching the bottom of the domain.
* `IBM_DATA_SAVE` - Enables or disables the export of treated data of the IBM.
* `IBM_PARTICLES_NODES_SAVE` - Enables or disables the export of the IBM nodes. It will export in the same intervals as `IBM_PARTICLES_SAVE`

* `IBM_MOVEMENT_DISCRETIZATION` - ...

## Other Parameters

* `STENCIL_4` or `STENCIL_2` -  defines the stencil type based Peskin stencils [https://doi.org/10.1017/S0962492902000077](https://doi.org/10.1017/S0962492902000077). The definition can be found in `ibmGlobalFunctions.h`
* `EXPORT_FORCES` - Enables or disables the export of the force field macroscopic, useful for debugging processes. 

# `ibmBoundaryCondition.h`

## Boundary Conditions

* `IBM_BC_i_WALL ` or `IBM_BC_i_PERIODIC` - defines the if frontier in that `i` direction is a fixed wall or periodic for IBM particles.
* `IBM_BC_i_0` in case of periodic walls defines the periodic plane near i = 0 `default: 0`
* `IBM_BC_i_E` in case of periodic walls defines the periodic plane near i = Ni `default: Ni`
* `EXTERNAL_DUCT_BC ``INTERNAL_DUCT_BC` - enables or disables an external or internal collision wall in case a circular or annular duct is utilized.

## Collision Model Parameters
It is currently implemented the soft-sphere collision model, using Hertz-Mindlin contact theory. Some parameters are then necessary.

* `PP_FRICTION_COEF` - Friction coefficient between two particles.
* `PW_FRICTION_COEF` - Friction coefficient between particle and wall.
* `PP_REST_COEF` - Restitution coefficient between two particles in a normal collision.
* `PW_REST_COEF` - Restitution coefficient between particle and wall in a normal collision.
* `PARTICLE_YOUNG_MODULUS` - Particle Young's Modulus.
* `PARTICLE_POISSON_RATIO` - Particle Poisson Ratio.
* `PARTICLE_SHEAR_MODULUS` - Particle Shear Modulus.
* `WALL_YOUNG_MODULUS` - Wall Young's Modulus.
* `WALL_POISSON_RATIO` - Wall Poisson Ratio.
* `WALL_SHEAR_MODULUS` - Wall Shear Modulus.

