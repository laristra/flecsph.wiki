# Setting up equilibrium particle configurations

This page describes generic setup for preparing close-to-equilibrium particle configurations.
**WARNING:** at the moment, only works with Sedov test in 3D.

There are four steps:
1. generate initial data lattice - usually tightly packed HCP, FCC or icosahedral shells;
2. particle relaxation run;
3. [optional] modify quantities on the particles -- assign new ones (for example, assign velocity field, reduce pressure, add blast energy etc.);
4. evolution run.

Steps 1 and 3 are produced with initial data generators, Step 2 - with hydro driver, Step 4 can be either hydro or newtonian. The following example demonstrates how to generate a spherical distribution of particles, relax it to quasi-equilibrium state, add blast energy at the origin and evolve (producing Sedov blast wave in a given density profile): 

1. Produce close-packed lattice with a target mass:
```
  ./sedov_3d_generator initial.par  # produces "mesa_initial.h5part"
```
This lattice does not conform to the target density profile. For example, it can be a uniform sphere of smaller radius but the same mass as a target profile, which is then relaxed in Step 2 to the target profile by applying external force.

2. Relax particles by evolving hydrodynamics in a density-supporting external potential:
```
  ./hydro_3d relaxation.par # reads "mesa_initial.h5part" and produces "mesa_relaxation.h5part"
```

3. Modify quantities on the particles (right now only working in Sedov ID generator). Sedov generator can overwrite pressure, internal energy and blast energy for a given particles configuration:
``` 
  ./sedov_3d_generator modify_paticles.par  # reads the last step in "mesa_relaxation.h5part", 
                 # then overwrites it with a single "Step#0" and particles with new quantities
```

4. Evolution run:
```
  ./hydro_3d evolve.par # takes "mesa_relaxation.h5part" and outputs "mesa_evolution.h5part"
  # or
  ./newtonian_3d evolve.par # you can write your own evolve.par
``` 

Once you find the right set of options, you may want to automate this process (using bash or python scripting).
If you want to save intermediate relaxation history, copy it to a separate file before proceeding to Step 3: "mesa_relaxation.h5part" -> "mesa_relaxation_saved.h5part", because it will be overwritten in Step 3.