# Welcome to FleCSPH wiki

![](https://github.com/laristra/flecsph/blob/master/doc/flecsph_logo_bg.png)

FleCSPH is a multi-physics compact application that exercises [FleCSI](http://laristra.github.io/flecsi/) parallel data structures for tree-based particle methods. In particular, FleCSPH implements a smoothed-particle hydrodynamics (SPH) solver for the solution of Lagrangian problems in astrophysics and cosmology. This wiki page provides description of different aspects of the code to various degree of detail.

For the latest static version of wiki please refer [here](files/wiki_document.pdf "wiki_document pdf"). 
However, the static version may not be up-to-date with the wiki, so we recommend to refer to the wiki itself for the most recent updates.

## Where you should go to find relevant pieces of information?

- Basic description, installation instructions and tests are given in [README](https://github.com/laristra/flecsph/blob/master/README.md).

- Detailed information about code algorithms and implemented functionalities is given in the LaTeX documentation in the [docs](https://github.com/laristra/flecsph/blob/master/doc/notes/notes.tex) subdirectory. Static PDF (may not be up-to-date): [notes.pdf](files/notes.pdf "note pdf").

- Setup scripts and handy tools for data analysis and visualization can be found in [tools](https://github.com/laristra/flecsph/tree/master/tools) directory. These scripts are mostly self-documented.

- Runtime parameters of FleCSPH are given in [parameters](https://github.com/laristra/flecsph/wiki/Parameters) page. Example input parameter files can be found in [data](https://github.com/laristra/flecsph/tree/master/data) directory.

- If you would like to contribute, please see our [Development Guidelines](https://github.com/laristra/flecsph/blob/master/doc/development.md).

- Some references that might be useful for users are listed in [References](https://github.com/laristra/flecsph/wiki/References)

## Several examples you may want to try

We provide several examples to help starting with FleCSPH. These examples represent typical tests of hydrodynamics and hydrodynamics coupled to gravity. The links below lead to the detailed descriptions for each example. To run these examples, FleCSPH must be built first -- please follow instructions given in our [README](https://github.com/laristra/flecsph/blob/master/README.md) to congifure and build the code.

- [1D Sod shock tube tests](https://github.com/laristra/flecsph/wiki/1D-Sod-shock-tubes)

- [Stellar oscillations](https://github.com/laristra/flecsph/wiki/Stellar-oscillations)

- [White Dwarf Binary](https://github.com/laristra/flecsph/wiki/White-Dwarf-Binary)

## Current Active Contributors

Julien Loiseau, Applied Computer Science Group (CCS-7), Los Alamos National Laboratory\
Hyun Lim, The Computational Physics and Method Group (CCS-2), Los Alamos National Laboratory\
Mark Alexander Randolph Kaltenborn, Department of Physics, The George Washington University and CCS-2, Los Alamos National Laboratory\
Oleg Korobkin, Applied Mathematics and Plasma Physics Group (T-5), Los Alamos National Laboratory\
Christopher M. Mauney, HPC Environments Group, Los Alamos National Laboratory\
Irina Sagert, CCS-2, Los Alamos National Laboratory\
Wesley P. Even, T-5, Los Alamos National Laboratory\
Leon Tong, T-5, Los Alamos National Laboratory \
Michael Falato, CCS-2, Los Alamos National Laboratory

## Previous Contributors
Benjamin K. Bergen, CCS-7, Los Alamos National Laboratory\
Bing-Jyun Tsao, The University of Texas at Austin

## Contacts
If you have any more questions or concerns regarding FleCSPH, please contact our support email via flecsph-support@lanl.gov. 
