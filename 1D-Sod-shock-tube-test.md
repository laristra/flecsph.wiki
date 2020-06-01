## Problem description

The Sod shock tube is a standard test with a classical Riemann problem to test accuracy in computational fluid dynamics. Here, we provide one example of Sod shock tube test.

## Generate initial data

First, we need to generate initial data. We will use 10,000 particles for this test. Create `sod_test1_n10000.par` using below parameters:

```
# Sodtube test #1 for 10000 particles in linear dimension

# initial data
  initial_data_prefix = "sod_test1_n10000"
  lattice_nx = 10000       # particle lattice linear dimension
  poly_gamma = 1.4        # polytropic index
  sodtest_num  = 1        # which test to generate
  equal_mass = yes        # determines whether equal mass particles are used or equal separation
  sph_eta = 1.5
  lattice_type = 0        # 0:rectangular, 1:hcp, 2:fcc  **in 2d both hcp and fcc are triangular**
  domain_type = 0         # 0:cube, 1:sphere, 2:full box
  box_length = 6.0

# evolution
  sph_kernel = "Wendland C6"
  initial_dt = 1e-12
  sph_variable_h = yes
  adaptive_timestep = yes
  timestep_cfl_factor = 0.75
  #thermokinetic_formulation = no
  final_iteration = 5000
  out_screen_every = 1
  out_scalar_every = 1
  out_h5data_every = 10
  out_diagnostic_every = 1
  output_h5data_prefix = "ev_sod_test1_n10000"
```

Using this, we can generate initial data via below command
```
mpirun -np 1 ./sodtube_1d_generator sod_test1_n10000.par
```
Note that you can find `sodtube_1d_generator` in your `${PATH_TO_FLECSPH}/flecsph/build/app/id_generators` or `${CMAKE_PRE_PATH}/bin` based on your compilation procedure. After successful generation, you will have `sod_test1_n10000.h5part` file.

## Run test
After generating initial data, you can run the test with same parameter file using below command
Using this, we can generate initial data via below command
```
mpirun -np 1 ./hydro_1d sod_test1_n10000.par
```
Note that you can find `hydro_1d` in your `${PATH_TO_FLECSPH}/flecsph/build/app/drivers` or `${CMAKE_PRE_PATH}/bin` based on your compilation procedure. After successful evolution, you will have `ev_sod_test1_n10000.h5part` file.

### Making plot

There are several different ways to plot the results. We encourage user to use whatever user's convenient way but please contact flecsph-support@lanl.gov if you would like to get plotting script from us.
