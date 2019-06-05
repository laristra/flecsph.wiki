# Relaxation parameters 

- **relaxation_steps** (default 0)
    * Number of iterations for relaxation
    * Typical values depend on relaxation timescales of the problem and value of &beta; in the relaxation force; 
- **relaxation_beta** (default 10<sup>-6</sup>)
    * Parameter in relaxation force that leads to a change in velocities of d**v**/dt = -(&beta; + &gamma; v<sup>2</sup>) **v**
    * Should be positive and on the order of 1/&tau; where &tau; is a problem-dependent relaxation time scale
- **relaxation_gamma** (default 0)
    * Parameter in relaxation force that leads to a change in velocities of d**v**/dt = -(&beta; + &gamma; v<sup>2</sup>) **v**
    * Should be positive and on the order of 10<sup>-2 </sup>&beta;/&lang;&delta;**v**<sup>2</sup>&rang; where &lang;&delta;**v**<sup>2</sup>&rang; is the amplitude of velocity fluctuations
- **relaxation_repulsion_radius** (default 0.25)
    * Introduces particle repulsion if particles are closer than the radius to prevent particle pairing
    * In units of smoothing length
- **relaxation_repulsion_gamma** (default 0)
    * Related to strength of particle repulsion if they are within the repulsion radius 