To access the GKDB, you will first need a [user account](#getting-a-user-account-required-to-query-and-upload-data). Once you a have a user account, you can [query the database](#querying-the-gkdb).  
If you want to [upload data to the GKDB](#uploading-data-to-the-gkdb), you will need to [install the GKDB Python module](#install-the-gkdb-python-module-required-to-upload-data--optional-to-query).  

### Getting a user account (required to query and upload data)
For now, a user account is required to access the GKDB server with read and/or write permissions.  
Please send an email to [Karel van de Plassche](mailto:k.l.vandeplassche@differ.nl) or [Yann Camenen](mailto:yann.camenen@univ-amu) to get access.


### Install the GKDB Python module (required to upload data / optional to query)
Data is uploaded to the to the GKDB via an ASCII file following the [JSON](https://en.wikipedia.org/wiki/JSON) format. A Python module has been developed to convert the JSON file into a database `Point` and perform checks on the entry validity. Routines to query the database are also available in the Python module.  
Before [uploading data to the GKDB](#uploading-data-to-the-gkdb), you will therefore need to install the Python module:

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

3. Install the GKDB module for python: execute the line below in the folder where you cloned the GKDB repository
    ```bash
    pip3 install --user -e .
    ```

4. In Python, import the GKDB module
    ```python
    import gkdb.core.model as gkdb
    ```
    When requested, enter your GKDB username and password.

### Querying the GKDB
The GKDB is an SQL database. As SQL interfaces exist for many languages (Matlab, Python, IDL, Java,...), you can use your favorite tool to access the GKDB server. To connect, you will need to have a valid [user account](#getting-a-user-account-required-to-query-and-upload-data). The server name is `gkdb.org` and the database name `gkdb`.  
Alternatively, you can use the [GKDB web browser](#gkdb-web-browser) for a quick overview of the database. Or, if you are interested in a Python interface, you can use the [GKDB Python module](#gkdb-python-module) developed within the GKDB project.  
[[Examples of SQL queries|Documentation]] are provided in the documentation section.

### Uploading data to the GKDB
To be completed