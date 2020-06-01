## Problem description

As a standard test of the numerical method for simulating self-gravitating fluids, we present the evolution of a stable isolated star in equilibrium. This test checks consistency and conservation properties for the coupled system of hydrodynamics and gravity.


## Generate initial data

For initial data, we first solve the Lane-Emden equation. This results
in a white dwarf with mass 0.2 solar mass and radius 4790 km. We provide 
radial density profile [here](wd_single_files/density_profile_nr8000.dat "Density profile data"). 
If you are interested in solving your self, please
check `wdID` directoy in `tools/starID_tools` directory.

Using this profile, we set up particle configuration on a perturbed icosahedral lattice.
To do that, create `initial_n32.par` using below parameters

```
# Sperical particle distribution: initial data parameter file
#
  initial_data_prefix = "wd_initial_n32"

  # geometry: spherical domain with radius R = 1
  domain_type = 1   # 0:box, 1:sphere
  density_profile = "from file"
  input_density_file = "density_profile_nr8000.dat"
  sphere_radius = 4.79283e+08

  # icosahedra lattice with small perturbations
  lattice_nx =  32  # particle lattice dimension
  lattice_type = 3  # 0:rectangular, 1:hcp, 2:fcc, 3:icosahedral
  lattice_perturbation_amplitude = 0.09 # in units of sm. length

  # equation of state type and parameters
  eos_type = "polytropic"
  #poly_gamma = 1.66667   # polytropic index
  poly_gamma = 0.99

  # density and pressure for relaxation stage
  rho_initial = 5.2e+6
  #pressure_initial = 1.56085e+23
  pressure_initial = 1e+28

  # since we only need spherical distribution of particles,
  # set Sedov energy to zero
  sedov_blast_energy = 0.0

  # use a good kernel
  sph_kernel = "Wendland C6"
  sph_eta = 1.5
```

You can also directly download this parameter file [here](wd_single_files/initial_n32.par).
Using this, we can generate initial data via below command
```
mpirun -np 1 ./sedov_3d_generator wd_initial_n32.par
```
Note that you can find `sedov_3d_generator` in your `${PATH_TO_FLECSPH}/flecph/build/app/id_generators` or `${CMAKE_PRE_PATH}/bin` based on your compilation procedure. After successful generation, you will have `wd_initial_n32.h5part` file.

