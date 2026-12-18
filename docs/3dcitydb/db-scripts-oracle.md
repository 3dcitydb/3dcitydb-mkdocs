---
title: Database scripts for Oracle
description: Database scripts of the 3DCityDB for Oracle AI Database
tags:
  - 3dcitydb
  - database scripts
  - oracle
---

# Database scripts for Oracle

The 3DCityDB `v5` software package comes with shell and SQL scripts for Oracle AI Database for tasks such as
[setting up](../first-steps/setup-oracle.md#3dcitydb-setup-steps) or removing a 3DCityDB instance, managing the
changelog extension, and [granting or revoking access permissions](#granting-and-revoking-access).

The scripts follow the same concepts as the [scripts for PostgreSQL](db-scripts.md). The main difference is that in
Oracle, a 3DCityDB instance is always created in the schema of the database user that runs the scripts. Therefore,
there are no separate scripts for creating or dropping additional data schemas. To create another 3DCityDB instance,
create another database user and run the `create-db` script for this user.

!!! tip
    Follow the [download instructions](../download.md) to obtain the database scripts.

## Shell scripts

The 3DCityDB `v5` shell scripts for Oracle are located in the `3dcitydb/oracle/shell-scripts` directory of the
3DCityDB software package. They are available in two variants, organized into the following subfolders:

1. `unix` for use on UNIX/Linux/macOS systems; and
2. `windows` for use on Windows systems.

The following table provides an overview of the available shell scripts and their purposes.

| Script [.sh\|.bat]   | Description                                                                                         |
|----------------------|-----------------------------------------------------------------------------------------------------|
| `connection-details` | Stores the connection details for a 3DCityDB instance which are used by all other scripts           |
| `create-db`          | Creates a new 3DCityDB instance (relational schema including all database packages) in the user schema |
| `drop-db`            | Drops a 3DCityDB instance (incl. all elements of the relational schema)                             |
| `grant-access`       | Grants read-only, read-update, or read-write access to a 3DCityDB instance                          |
| `revoke-access`      | Revokes access to a 3DCityDB instance that has been granted with `grant-access`                     |
| `create-changelog`   | Create the changelog extension for a 3DCityDB instance                                              |
| `drop-changelog`     | Remove the changelog extension from a 3DCityDB instance                                             |

!!! note
    Upgrade scripts are currently only available for PostgreSQL. See [here](db-upgrade.md) for more information.

The scripts are intended to run in an interactive shell session, prompting the user for necessary information to perform
their tasks. The `connection-details` script serves a special purpose, as it defines the connection details for your
3DCityDB `v5` instance. These details are used by all other scripts, so make sure to adjust them before executing any of
them. This includes the path to the SQL*Plus client, which is required by all scripts.

Open the `connection-details` script with a text editor of your choice and enter the necessary information, as shown
below. The meaning of each variable and its default values are explained in the [setup instructions](../first-steps/setup-oracle.md#step-3-edit-the-connection-details-script).

!!! note "Oracle PDB names"
    Replace `<PDB name>` in the examples with the service name of the PDB for your database: `FREEPDB1` for Oracle AI
    Database Free or `ORCLPDB1` for Enterprise Edition. Use the actual PDB name for other images.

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

!!! info
    If the `sqlplus` executable is already on your `PATH`, you can leave the value of `ORACLE_CLIENT` empty. The scripts
    do not store any password. SQL*Plus prompts for the password of `DB_USER` each time a script is executed.

After adjusting the `connection-details` script, all other scripts can be executed either by double-clicking them or by
running them from within a shell environment. On UNIX/Linux machines, you may first need to set the appropriate file
permissions to make the script executable.

The example below demonstrates how to run the `create-db` script to set up a new 3DCityDB `v5` instance.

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

!!! warning "Dropping a 3DCityDB instance"
    The `drop-db` script removes **all** tables, views, packages, procedures, functions, sequences, and types owned by
    the database user configured in the `connection-details` script, together with all spatial metadata of the user.
    This includes objects that do not belong to the 3DCityDB. Only run it for database users that are exclusively used
    for a 3DCityDB instance. The operation cannot be undone.

## SQL scripts

Technically, the shell scripts listed above are simply wrappers designed to collect user input in a convenient manner.
The actual actions at the database level are carried out by SQL scripts that are invoked by these shell scripts.

The SQL scripts are provided in the `3dcitydb/oracle/sql-scripts` directory of the 3DCityDB software package. They are
designed to be executed with SQL*Plus. Input parameters are passed as positional arguments after the script name, and
the scripts must be run from within the `sql-scripts` directory so that nested scripts are found.

| SQL script             | Arguments                                   |
|------------------------|---------------------------------------------|
| `create-db.sql`        | `<SRID> <SRS_NAME> <CHANGELOG (yes\|no)>`   |
| `drop-db.sql`          | –                                           |
| `create-changelog.sql` | –                                           |
| `drop-changelog.sql`   | –                                           |
| `grant-access.sql`     | `<GRANTEE> <SCHEMA_NAME> <ACCESS_MODE (RO\|RU\|RW)>` |
| `revoke-access.sql`    | `<GRANTEE> <SCHEMA_NAME>`                   |

Below is an example of how to invoke the `create-db.sql` script to set up a 3DCityDB `v5` instance. Replace the
connection-string placeholders with the values from `connection-details`. The required input parameters for this script
are discussed in the [setup instructions](../first-steps/setup-oracle.md#3dcitydb-setup-steps).
Refer to the [SQL*Plus documentation](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqpug/){target="blank"}
for more details on its usage and command-line options.

=== "Linux"

    ```bash
    cd /path/to/3dcitydb/oracle/sql-scripts
    sqlplus -L "<DB user>@<DB host>:<DB port>/<PDB name>" \
        @create-db.sql 25832 "urn:ogc:def:crs:EPSG::25832" no
    ```

=== "Windows CMD"

    ```bat
    cd /d C:\path\to\3dcitydb\oracle\sql-scripts
    sqlplus -L "<DB user>@<DB host>:<DB port>/<PDB name>" ^
        @create-db.sql 25832 "urn:ogc:def:crs:EPSG::25832" no
    ```

The SQL scripts stop with a non-zero exit code on the first SQL or operating system error, which makes them suitable
for automated setups.

!!! tip
    By using shell or environment variables instead of hardcoding values directly into your command as shown above, you make
    it easier to reuse the SQL scripts across different setups or systems. This makes automating things, integrating them
    into other software, or running them as part of a CI/CD pipeline way more flexible. The
    [3DCityDB Docker image for Oracle](docker-oracle.md) uses exactly this approach.

## Granting and revoking access

The `grant-access` script allows you to grant database access to a specified user (the _grantee_) for a 3DCityDB
instance. The script must be executed by the owner of the 3DCityDB schema, i.e., the `DB_USER` in the
`connection-details` script. The grantee must already exist in the database. Three access modes are available:

| Access mode     | Code | Description |
|-----------------|------|-------------|
| **Read-only**   | `RO` | Grants `SELECT` privileges on all tables and views of the 3DCityDB schema, and `EXECUTE` privileges on all types and the read-only packages `citydb_util`, `citydb_schema`, `citydb_srs`, and `citydb_envelope`. No sequence privileges are granted. The grantee can query data but cannot modify it. This is the default. |
| **Read-update** | `RU` | Grants `SELECT`, `INSERT`, and `UPDATE` privileges on all tables and views, and `SELECT` privileges on all sequences. In addition to the read-only packages, `EXECUTE` privileges are granted on `citydb_terminate` and `citydb_envelope_update`. This mode is suitable when users need to read and modify city objects but should not delete data. |
| **Read-write**  | `RW` | Grants `ALL` privileges on all tables, views, and sequences, and `EXECUTE` privileges on all packages listed above as well as `citydb_delete`. The grantee has full access to the 3DCityDB instance. |

The package `citydb_srs_admin` for changing the CRS is never granted and can only be used by the schema owner. See
[database functions](db-functions-oracle.md) for an overview of the packages.

To run the script, execute it from the shell scripts directory:

=== "Linux"

    ```bash
    ./grant-access.sh
    ```

=== "Windows CMD"

    ```bat
    grant-access.bat
    ```

The script will prompt for the following inputs:

1. **Grantee** -- the name of the database user to whom access should be granted.
2. **Schema** -- the target 3DCityDB schema (default: the `DB_USER` from the `connection-details` script).
3. **Access mode** -- the level of access: `RO`, `RU`, or `RW` (default: `RO`).

The script does not create synonyms. The grantee therefore has to qualify table, package, and type names with the
name of the 3DCityDB schema, or set the 3DCityDB schema as default schema of the session:

``` sql
-- qualify object names with the schema name
SELECT COUNT(*) FROM citydb_v5.feature;
SELECT version FROM TABLE(citydb_v5.citydb_util.citydb_version);

-- or change the default schema of the current session
ALTER SESSION SET CURRENT_SCHEMA = citydb_v5;
SELECT COUNT(*) FROM feature;
```

To revoke previously granted access, use the `revoke-access` script:

=== "Linux"

    ```bash
    ./revoke-access.sh
    ```

=== "Windows CMD"

    ```bat
    revoke-access.bat
    ```

The script will prompt for the following inputs:

1. **Grantee** -- the name of the database user whose access should be revoked.
2. **Schema** -- the target 3DCityDB schema (default: the `DB_USER` from the `connection-details` script).

All object privileges that the grantee holds on the 3DCityDB schema are revoked.
