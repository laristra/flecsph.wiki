# Project outline

Below is a list of current development sub-topics in FleCSPH. (+), (-) and (*) mean "complete", "not complete" or "in progress".

1. **Shocktube tests**: This is a must in every hydro code. We should have this working and giving reasonable results with a good level of accuracy for even as low as 1000 particles.
   * [+] all five Sod tests, not just the 1st, because they test different aspects;
   * [-] choice of viscosity prescriptions;
   * [*] shock tests in 2D and 3D.
1. **Improved SPH**: simple and efficient improvements over standard SPH
   * [-] improved gradient estimators, e.g. linear-exact gradient;
   * [+] variety of kernels: quintic, Wendland, sinc etc.
   * [-] accurate moment-based density reconstruction.
   * [*] adaptive smoothing length with correct tree support
1. **Initial data generators**: Extremely important for a good particle simulation. In general, random
particle sprinkling won't work!
   * [+] uniform perturbed face-centered lattice in arbitrary dimensions;
   * [*] single star;
   * [*] binary white dwarf system;
   * [*] binary neutron star system.
1. **Testing accuracy of hydrodynamics**: General fluid tests
   * [+] Noh test  - Irina has coded this up;
   * [-] Kelvin-Helmholtz instability, 2D and 3D;
   * [-] Rayleigh-Taylor inst., 2D and 3D;
   * [-] Gresho-Chen vortex.
1. **Conservation laws**: Without gravity, these must be maintained at machine precision.
   * [+] conservation of momentum;
   * [+] conservation of energy;
   * [+] conservation of angular momentum.
1. **Equation of state**: Must have a clear, abstract, easy-to-use interface to a variety of equations of state.
   * [+] basic structure and a standalone library;
   * [-] coupling of FleCSPH with the standalone library;
   * [*] white dwarf EoS;
   * [-] Helmholtz EoS;
   * [*] cold neutron star EoS;
   * [*] Tillotson EoS;
   * [-] Mie-Grüneisen equation of state;
   * [*] EoSs from CompOSE library
   * [*] more tabulated EoSs from [here](https://stellarcollapse.org/equationofstate)
1. **Boundary conditions**: Several tests and interesting problems require various boundary conditions.
It becomes more involved if combindations of these conditions are used in multiple dimensions, especially with parallelization. Finally, SPH has difficulties with non-flat boundary conditions or with corners
which are not 90'.
   * [-] reflective;
   * [-] periodic;
   * [-] inflow;
   * [-] outflow;
   * [-] combinations;
   * [-] other boundary conditions with non-90' corners: mapped SPH?
1. **Simulation output**: We need to discuss and agree upon the best way to uniformly output SPH data: e.g., we need to have custom output of scalar / 1D / 2D  ASCII / HDF5, and 3D H5part formats. For example, it should be easy to turn on scalar reduction of energy / momentum / angular momentum and view output as an ASCII file.
   * [+] scalar output;
   * [*] 1D output: e.g., 1D cuts - SPH values along the x/y/z-axis;
   * [-] same for 2D;
   * [*] 3D: H5part: full 3D output;
   * [-] checkpointing.
1. **Simulation input: parameter files**: My personal preference is to have a single parameter file which specifies all simulation parameters that do not require recompilation of the application. It allows to run tests efficiently and keep track of previous simulations.
   * [-] discuss parameter input format for FleCSPH.
1. **Time integrators**
   * [+] Leap frog integrator;
   * [-] Runge-Kutta explicit methods - think about how to implement general RK in the high-level functional task-based framework; What would be the best framework to advect additional quantities with the fluid?
   * [-] Stoermer-Verlet and symplectic integrators;
   * [-] adaptive timesteppers: Bader-Deuflhard, (semi-)implicit adaptive integrators.
   * [-] use abstract interface to represent discrete operator of the linear system for task-based inversion;
1. **FleCSI runtime integration**: How to improve FleCSPH data structures? FleCSPH still not using FleCSI runtime.
Perhaps the most interesting subject.
1. **Gravitation**: high-order multipole methods.
   * [+] monopoles;
   * [-] ideally -- implement up to hexadecapoles;
   * [*] parallelization;
   * [-] how well conservation laws hold?
