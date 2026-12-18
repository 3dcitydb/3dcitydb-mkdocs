---
title: Setting up a 3DCityDB on Oracle
description: How to set up a 3DCityDB on Oracle AI Database.
tags:
  - 3dcitydb
  - setup
  - oracle
  - bare metal
  - shell scripts
  - database scripts
  - sql scripts
---

# Setting up a 3DCityDB on Oracle

This page explains how to set up a 3D City Database (3DCityDB) instance on an existing _Oracle AI Database 26ai_
installation. The overall procedure is the same as for [PostgreSQL/PostGIS](setup.md): you prepare the database, edit
the `connection-details` script, and run the `create-db` script, which prompts you for the coordinate reference system
and the changelog extension.

The recommended way to set up a bare metal 3DCityDB instance is by using the installation scripts provided as separate
3DCityDB download package. Follow the [download instruction](../download.md) to obtain them. Alternatively,
[use Docker :material-docker:](../3dcitydb/docker-oracle.md) to build and run an Oracle Database container with a
preinstalled 3DCityDB instance.

!!! info "One 3DCityDB instance per database user"
    In Oracle, a database schema is identical to the database user that owns it. A 3DCityDB instance is therefore
    created in the schema of the database user that runs the `create-db` script. To host several 3DCityDB instances in
    the same pluggable database (PDB), simply create one database user per instance.

Before you start, make sure that the [system requirements](requirements.md) are met. In particular, SQL*Plus must be
installed on the machine from which you run the setup scripts.

## 3DCityDB setup steps

### Step 1: Prepare the database user

The 3DCityDB instance is created in a pluggable database (PDB) of your Oracle Database. Use an administrative account,
such as `SYSTEM` or the PDB administrator, to create a dedicated database user that will own the 3DCityDB
instance. This user will also be used to run the 3DCityDB setup scripts in later steps.

The following commands create the user `citydb_v5`, give it a quota on its default tablespace, and grant the
privileges required for a 3DCityDB instance. Connect to the PDB (not to the container database `CDB$ROOT`) before
executing them.

``` SQL
CREATE USER citydb_v5 IDENTIFIED BY "<password>"
  DEFAULT TABLESPACE users
  QUOTA UNLIMITED ON users;

GRANT CREATE SESSION, CONNECT, RESOURCE, DB_DEVELOPER_ROLE TO citydb_v5;
```

!!! tip
    You can execute these commands using SQL*Plus, SQLcl, or any other SQL tool, such as
    [Oracle SQL Developer](https://www.oracle.com/database/sqldeveloper/){target="blank"}. Adapt the tablespace name if
    your database uses a different default tablespace for user data.

### Step 2: Oracle Spatial

The 3DCityDB stores geometries using the `SDO_GEOMETRY` data type of Oracle Spatial. Oracle Spatial is part of
every Oracle AI Database installation, so unlike PostGIS for PostgreSQL, **no additional extension needs to be
installed**. The required spatial privileges are covered by the roles granted in the previous step.

### Step 3: Edit the `connection-details` script

Now it's time to use the 3DCityDB setup scripts. Navigate to the `3dcitydb/oracle/shell-scripts` directory where you have
unzipped the 3DCityDB software package. Then, change to the subfolder `unix` or `windows`, depending on your operating
system.

Once inside, locate the `connection-details.[sh|bat]` script and open it with a text editor of your choice.
Enter the connection details of the database user created in step 1 along with the path to the SQL*Plus client. Replace the angle-bracket placeholders in the examples with the values for your database.

| Variable        | Description                                                                                                                                                                                       |
|-----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ORACLE_CLIENT` | Path to the SQL*Plus executable or to the directory containing it. Leave the value empty if `sqlplus` is already on your `PATH`.                                                                  |
| `DB_HOST`       | Host name or IP address of the database server. The default value is `localhost`.                                                                                                                |
| `DB_PORT`       | Port of the Oracle listener. The default port is `1521`.                                                                                                                                          |
| `ORACLE_PDB`    | Service name of the PDB containing the 3DCityDB instance. Suggested default names are `FREEPDB1` for Oracle AI Database Free and `ORCLPDB1` for Enterprise Edition. Use the PDB service name of your database. |
| `DB_USER`       | Database user that owns the 3DCityDB instance. The default value is `citydb`.                                                                                                                    |

!!! note "Oracle PDB names"
    In the examples below, replace `<PDB name>` with the service name for the selected database: `FREEPDB1` for Oracle AI
    Database Free or `ORCLPDB1` for Enterprise Edition. Use the actual PDB name for other images.

Below is an example of the required information to include in the `connection-details` file.

=== "Linux"

    ```bash
    #!/bin/bash
    # Provide your database details here ------------------------------------------
    export ORACLE_CLIENT=/opt/oracle/instantclient_<version>
    export DB_HOST=<DB host>
    export DB_PORT=<DB port>
    export ORACLE_PDB=<PDB name>
    export DB_USER=<DB user>
    #------------------------------------------------------------------------------
    ```

=== "Windows CMD"

    ```bat
    :: Provide your database details here -----------------------------------------
    set ORACLE_CLIENT=C:\oracle\instantclient_<version>
    set DB_HOST=<DB host>
    set DB_PORT=<DB port>
    set ORACLE_PDB=<PDB name>
    set DB_USER=<DB user>
    ::-----------------------------------------------------------------------------
    ```

The scripts connect to the database using the Easy Connect syntax `DB_USER@DB_HOST:DB_PORT/ORACLE_PDB`. The password
is not stored in the `connection-details` script. SQL*Plus prompts you for it when a script is executed.

### Step 4: Execute the `create-db` script

Once the connection details have been set in the `connection-details` file, execute the `create-db.[sh|bat]` script
located in the same folder to begin the setup process. You can do this either by double-clicking the script or
by running it from within a shell environment. On UNIX/Linux machines, you may first need to set the appropriate file
permissions to make the script executable.

=== "Linux"

    ```bash
    chmod u+x create-db.sh
    ./create-db.sh
    ```

=== "Windows CMD"

    ```bat
    create-db.bat
    ```

It is also possible to use a different `connection-details` file from another folder:

=== "Linux"

    ```bash
    ./create-db.sh /path/to/connection-details.sh
    ```

=== "Windows CMD"

    ```bat
    create-db.bat C:\path\to\connection-details.bat
    ```

After executing the script, a welcome message along with usage hints will be displayed on the console. The script
will prompt the user for several essential parameters required for setting up the 3DCityDB instance.
The details of these user inputs are explained in the following steps.

### Step 5: Specify the coordinate reference system

You are prompted for the coordinate reference system (CRS) to be used for the 3DCityDB instance.
Enter the Oracle-specific SRID (**S**patial **R**eference **ID**) of the CRS. For EPSG coordinate reference systems,
the Oracle SRID is usually identical to the EPSG code. There are three parameters that need to be provided in this step:

- __The SRID to be used with the geometries stored in the database:__ Only one SRID can be used for the
  3DCityDB instance. The SRID must be defined in the Oracle coordinate system table `MDSYS.CS_SRS`.
- __The EPSG code of the height system:__ This is considered metadata and does not affect the geometries in the
  database. If the above SRID already references a true 3D CRS or if the height system is unknown, enter "0"
  (meaning "not available"). This is also the default value.
- __The OGC-compliant name of the CRS:__ The CRS name is, for instance, written to CityGML/CityJSON files
  when exporting data from the database. The `create-db` script proposes a URN-encoded name based on your
  input, following OGC recommendations. Simply press ++enter++ to accept the proposed value.

      ```
      urn:ogc:def:crs,crs:EPSG::<SRID>[,crs:EPSG::<HEIGHT_EPSG>]
      ```

You can check whether an SRID is available in your database with the following query:

``` SQL
SELECT srid, cs_name FROM mdsys.cs_srs WHERE srid = 25832;
```

!!! tip
    The coordinate reference system can be changed at any time after setup using the procedure
    `citydb_srs_admin.change_schema_srid`. Refer to the [database functions section](../3dcitydb/db-functions-oracle.md#crs-functions) for
    more information.

### Step 6: Create changelog extension

You can choose whether to create the changelog extension for your 3DCityDB instance. The changelog
extension adds a table to the 3DCityDB schema, where insert, delete, and update operations on top-level city objects
are tracked. Each changelog entry provides metadata about the affected city object (identifier, envelope, etc.),
the database user executing the operation, a reason for the update, and the transaction type.
Database triggers are installed to automatically populate the changelog table. As a result, insert, delete,
and update operations may take longer when the changelog extension is used.

Enter `yes` or `no` to decide whether to install the changelog extension. The default value is `no`, which
can be confirmed by simply pressing ++enter++.

!!! tip
    The changelog extension can be installed and removed at any time after setup using the shell scripts
    `create-changelog` and `drop-changelog`.

### Step 7: Execute the installation

Finally, enter the password of the database user provided in the `connection-details` script when SQL*Plus asks for
it. Afterward, the setup process will begin, and log messages informing you about the progress will be printed to the
console. The setup is complete when the message `3DCityDB instance successfully created.` is displayed.

The setup process will terminate immediately if any errors occur. Possible reasons include:

- The database user does not exist, the password is wrong, or the connection details do not match your PDB.
- The database user lacks the privileges or the tablespace quota listed in [step 1](#step-1-prepare-the-database-user).
- The SRID is not defined in Oracle. In this case, the setup aborts with the error `ORA-20001: The SRID ... is not supported`.
- Parts of the 3DCityDB already exist in the schema because of a previous setup attempt. To prevent this, use a
  database user whose schema is empty, or remove the existing instance first using the `drop-db` script.
- Database objects could not be compiled. In this case, the setup aborts with the error `ORA-20002: Compilation errors found`,
  and the affected objects are listed above the error message.

!!! tip
    In addition to the `connection-details` and `create-db` shell scripts for setting up a 3DCityDB instance, the 3DCityDB
    package includes several other shell and SQL scripts for tasks such as removing a 3DCityDB instance and granting or
    revoking access permissions. Complete documentation of the Oracle database scripts is
    available [here](../3dcitydb/db-scripts-oracle.md).

## Removing a 3DCityDB instance

The `drop-db` script removes the 3DCityDB instance from the schema of the user configured in the `connection-details`
script.

!!! warning
    The `drop-db` script removes **all** tables, views, packages, procedures, functions, sequences, and types owned by the
    database user, together with all spatial metadata of the user. This includes objects that do not belong to the 3DCityDB.
    Only run it for database users that are exclusively used for a 3DCityDB instance. The operation cannot be undone.
