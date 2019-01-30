# GKDB PROJECT HAS MOVED TO GITLAB

The GKDB project and related documentation has moved to https://gitlab.com/gkdb/gkdb. If you landed on this page by visiting gkdb.org, please clear your browser cache https://www.refreshyourcache.com.

## The Gyro-Kinetic DataBase (GKDB) project
The Gyro-Kinetic DataBase (GKDB) is a publicly accessible database of &delta;f flux-tube  gyro-kinetic simulations of tokamak plasmas. It was designed to serve the following purposes: 
* Repository for simulation data used in publications and conferences
* Platform for code benchmarks
* Train neural networks for fast and accurate prediction of turbulent transport in the quasi-linear approximation

The GKDB is being developed in the [EUROfusion](https://www.euro-fusion.org/) Enabling Research Project: *Realtime capable first principle transport modelling for tokamak prediction and control*. This project aims to provide an accurate and realtime-capable transport model for tokamak temperature, density, and rotation velocity prediction.

Many of the GKDB tools are still in development. Please [let us know](mailto:k.l.vandeplassche@differ.nl,yann.camenen@univ-amu.fr) if you think a new functionality should be added!!

## Database overview ##
The GKDB is a PostgreSQL database and is hosted at `gkdb.org`. It stores the inputs and outputs of a gyro-kinetic simulation with all physical quantities normalized following the GKDB conventions. The physical inputs and outputs, together with the code specific parameters (grids, code version, etc.) necessary to reproduce the simulations are combined into a single `Point`.  
The [database schema]() and the [GKDB parameters definition](https://github.com/gkdb/gkdb/raw/master/doc/IO/IOGKDB.pdf) are described in the documentation section.

### Contributing to the GKDB ###
The database is meant to be a community tool and the hope is that many users will contribute to populate the GKDB. The main steps to upload data to the GKDB are:
- At the user level
  - Generate a [JSON file](https://en.wikipedia.org/wiki/JSON) containing gyro-kinetic simulation results converted to the [GKDB format](https://github.com/gkdb/gkdb/raw/master/doc/IO/IOGKDB.pdf)
  - Use the [GKDB Python module](tools#gkdb-python-module) to convert the JSON file into an SQL entry. This entry is stored in a temporary database
- At the server level (performed automatically)
  - Compute derived quantities for more convenient queries 
  - Check the entry validity (fields dimensions, ranges, etc.)
  - Check the entry sanity (numerical stability, ambipolarity, etc.)
  - If all checks pass the `Point` is added to the database

For more information on how to upload data, see the [[Getting Started]] section.

### Codes interfaced with the GKDB ###
The gyro-kinetic code [GKW](https://bitbucket.org/gkw/gkw/wiki/Home) is interfaced with the GKDB. The conversion of GKW data to the GKDB format is documented [here]() and a [Matlab package](tools#gkw-gkdb-interface) has been developed to convert the data and generate a JSON file for submission to the GKDB. 

The interface for the [GENE](http://genecode.org/) and [QuaLiKiz](http://qualikiz.com) codes is currently being developed.

 