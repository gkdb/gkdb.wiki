## The Gyro-Kinetic DataBase (GKDB) project
The Gyro-Kinetic DataBase (GKDB) is a publicly accessible database of &delta;f flux-tube  gyro-kinetic simulations of tokamak plasmas. It was designed to serve the following purposes: 
* Repository for simulation data used in publications and conferences
* Platform for code benchmarks
* Train neural networks for fast and accurate prediction of turbulent transport in the quasi-linear approximation

The GKDB is being developed in the [EUROfusion](https://www.euro-fusion.org/) Enabling Research Project: *Realtime capable first principle transport modelling for tokamak prediction and control*. This project aims to provide an accurate and realtime-capable transport model for tokamak temperature, density, and rotation velocity prediction.

## Database overview ##
The GKDB is a PostgreSQL database and is hosted at `gkdb.org`. It stores the inputs and outputs of a gyro-kinetic simulation with all physical quantities normalized following the GKDB conventions. The physical inputs and outputs, together with the code specific parameters (grids, code version, etc.) necessary to reproduce the simulations are combined into a single `Point`.  
The [database schema]() and the [GKDB parameters definition]() are described in the documentation section.

### Contributing to the GKDB ###
There are several steps in uploading results to the database.
They are roughly shown in the following figure.
First, you must provide the output data in the [GKDB JSON](doc/IO/gkdb_json.md) format.
You should also provide the input file for your code so we can extract the relevant parameters.
These are combined into a single `Point`, uploaded to the staging database and validated.
If all checks passed the `Point` will be added to the main database automatically.

![Procedure for adding data](../gkdb/doc/img/input_procedure.png)

### Codes interfaced with the GKDB ###
The gyro-kinetic code [GKW](https://bitbucket.org/gkw/gkw/wiki/Home) is interfaced with the GKDB. The conversion of GKW data to the GKDB format is documented [here]() and a [Matlab package](tools#gkw-gkdb-interface) has been developed to convert the data and generate a JSON file for submission to the GKDB. 

The interface for the [GENE](http://genecode.org/) and [QuaLiKiz](http://qualikiz.com) codes is in development.

 