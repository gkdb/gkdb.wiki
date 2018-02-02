### User account for the GKDB
In the future, the database will be open to everybody with read permissions. But for now, a user account is required to access the GKDB server (read and/or write).  
Please send an email to [Karel van de Plassche](mailto:k.l.vandeplassche@differ.nl) or [Yann Camenen](mailto:yann.camenen@univ-amu) if you need access.


### GKDB python module
Data is provided to the to the GKDB via an ASCII file following the [JSON][https://en.wikipedia.org/wiki/JSON] format.
1. Clone the GKDB repository  
    If you have [SSH keys set up](https://help.github.com/articles/connecting-to-github-with-ssh/):
    ```bash
    git clone git@github.com:gkdb/gkdb.git
    ```
    Otherwise:
    ```bash
    git clone https://github.com/gkdb/gkdb.git
    ```

2. If needed, install (i)python3 and pip3 on your computer

3. Install the GKDB module for python (execute the line below in the folder where you cloned the GKDB repository)
    ```bash
    pip3 install --user -e .
    ```