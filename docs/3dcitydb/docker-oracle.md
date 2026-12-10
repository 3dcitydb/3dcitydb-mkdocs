---
title: 3DCityDB Docker for Oracle
description: Building and running 3DCityDB Docker images for Oracle AI Database
icon: material/docker
tags:
  - 3dcitydb
  - docker
  - image
  - oracle
---

# 3DCityDB Docker for Oracle

The 3DCityDB software package includes a Dockerfile for running a 3DCityDB `v5` instance on
_Oracle AI Database 26ai_. The resulting image is based on the official
[Oracle Database container images](https://container-registry.oracle.com/ords/ocr/ba/database){target="blank"} and
creates a ready-to-use 3DCityDB instance when a container is started for the first time.

!!! info "No pre-built images"
    Unlike the [PostgreSQL/PostGIS images](docker.md), 3DCityDB Docker images for Oracle are **not published** on
    DockerHub or the GitHub container registry. You need to build the image yourself from the
    [3DCityDB GitHub repository](https://github.com/3dcitydb/3dcitydb){target="blank"} as described below. The base
    images are pulled from the [Oracle Container Registry](https://container-registry.oracle.com){target="blank"}
    during the build. Make sure you agree to the Oracle license terms that apply to the base image you choose.

The image stays as close as possible to the behavior of the Oracle base image. All configuration options of the base
image, such as `ORACLE_PWD` or `ORACLE_CHARACTERSET`, remain available. A startup script added by the 3DCityDB image
creates a database user and sets up the 3DCityDB schema for this user, following the same steps as the
[`create-db` shell script](../first-steps/setup-oracle.md).

## TL;DR

=== "Linux"

    ``` bash
    git clone https://github.com/3dcitydb/3dcitydb.git
    cd 3dcitydb

    docker build -f Dockerfile.oracle -t 3dcitydb-oracle .

    docker run -d --name citydb-oracle -p 1521:1521 \
        -e ORACLE_PWD=<theSecretPassword> \
        -e SRID=<EPSG code> \
        [-e HEIGHT_EPSG=<EPSG code>] \
        [-e SRS_NAME=<mySrsName>] \
        [-e CHANGELOG=<yes|no>] \
        [-e DB_USER=<username>] \
        [-e ORACLE_PDB=<PDB name>] \
        -v citydb-oradata:/opt/oracle/oradata \
    3dcitydb-oracle

    docker logs -f citydb-oracle
    ```

=== "Windows CMD"

    ``` bat
    git clone https://github.com/3dcitydb/3dcitydb.git
    cd 3dcitydb

    docker build -f Dockerfile.oracle -t 3dcitydb-oracle .

    docker run -d --name citydb-oracle -p 1521:1521 ^
        -e ORACLE_PWD=<theSecretPassword> ^
        -e SRID=<EPSG code> ^
        [-e HEIGHT_EPSG=<EPSG code>] ^
        [-e SRS_NAME=<mySrsName>] ^
        [-e CHANGELOG=<yes|no>] ^
        [-e DB_USER=<username>] ^
        [-e ORACLE_PDB=<PDB name>] ^
        -v citydb-oradata:/opt/oracle/oradata ^
    3dcitydb-oracle

    docker logs -f citydb-oracle
    ```

## How to build images

### Build process

The Oracle image is built from the `Dockerfile.oracle` file in the root directory of the
[3DCityDB GitHub repository](https://github.com/3dcitydb/3dcitydb){target="blank"}. The build uses two stages:

1. A Java build stage based on [Eclipse Temurin](https://hub.docker.com/_/eclipse-temurin){target="blank"} assembles
   the 3DCityDB SQL scripts from the repository sources.
2. The runtime stage copies the SQL scripts to `/3dcitydb` and the 3DCityDB startup script to
   `/opt/oracle/scripts/startup` of the Oracle base image.

Clone the repository and run `docker build` from its root directory:

=== "Linux"

    ``` bash
    git clone https://github.com/3dcitydb/3dcitydb.git
    cd 3dcitydb
    docker build -f Dockerfile.oracle -t 3dcitydb-oracle .
    ```

=== "Windows CMD"

    ``` bat
    git clone https://github.com/3dcitydb/3dcitydb.git
    cd 3dcitydb
    docker build -f Dockerfile.oracle -t 3dcitydb-oracle .
    ```

Docker builds the image for the CPU architecture of your machine. Images for `amd64` and `arm64` are both supported.

!!! tip
    By default, `git clone` checks out the latest development state. To build an image for a specific 3DCityDB release,
    check out the corresponding release tag (`git checkout v<version>`) before running `docker build`. Only releases
    that include the `Dockerfile.oracle` file support Oracle.

### Build arguments

The following build arguments are supported. Pass them to `docker build` using `--build-arg <NAME>=<value>`.

| Build argument      | Default value                                 | Description                                                                                                                                             |
|---------------------|-----------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| `BASEIMAGE_NAME`    | `container-registry.oracle.com/database/free` | Name of the Oracle Database base image.                                                                                                                 |
| `BASEIMAGE_TAG`     | `23.26.3.0`                                   | Tag of the Oracle Database base image.                                                                                                                  |
| `BUILDER_IMAGE_TAG` | `21-jdk-jammy`                                | Tag of the Eclipse Temurin image used in the build stage.                                                                                               |
| `CITYDB_VERSION`    | _version of the sources_                      | 3DCityDB version shown in the container log. If not set, the version is read from the `version.txt` file of the sources. Usually, there is no need to set it. |

/// table-caption
Build arguments of the 3DCityDB Oracle Dockerfile.
///

### Choose a base image

The following examples show how to build the image on different Oracle Database base images.

=== "Free"

    Oracle AI Database 26ai Free is the default base image. It is free to use and can be pulled without signing in to the
    Oracle Container Registry.

    ``` bash
    docker build -f Dockerfile.oracle -t 3dcitydb-oracle .
    ```

=== "Free (lite)"

    The `lite` variants of the Free image are considerably smaller and start faster, but omit some database
    components. They are well suited for testing, development, and CI pipelines. The 3DCityDB is tested with the
    `lite` images.

    ``` bash
    docker build -f Dockerfile.oracle -t 3dcitydb-oracle:lite \
        --build-arg BASEIMAGE_TAG=23.26.3.0-lite .
    ```

=== "Enterprise Edition"

    The Enterprise Edition images require you to sign in to the Oracle Container Registry and to accept the license
    terms of the `database/enterprise` repository on the registry website before you can pull them.

    ``` bash
    docker login container-registry.oracle.com

    docker build -f Dockerfile.oracle -t 3dcitydb-oracle:ee \
        --build-arg BASEIMAGE_NAME=container-registry.oracle.com/database/enterprise \
        --build-arg BASEIMAGE_TAG=<tag> .
    ```

    !!! warning
        The 3DCityDB requires Oracle AI Database 26ai. Make sure the selected tag refers to a 26ai release. Also note
        that the default PDB name of the Enterprise Edition images is `ORCLPDB1`, so you have to set the
        [`ORACLE_PDB`](#usage-and-configuration) environment variable accordingly when running the container.

Refer to the [Oracle Container Registry](https://container-registry.oracle.com/ords/ocr/ba/database){target="blank"}
for the list of available images and tags.

## Usage and configuration

A 3DCityDB container is configured with environment variables passed to `docker run` using `-e <VARIABLE>=<value>`.
The following variables are read by the 3DCityDB startup script.

| Environment variable | Description                                                                                                                                                                                                                                                         |
|----------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ORACLE_PWD`         | Password of the Oracle administrative accounts (`SYS`, `SYSTEM`, `PDBADMIN`) **and** of the 3DCityDB database user. This variable is __mandatory__. If it is not set, no 3DCityDB instance is created.                                                              |
| `SRID`               | SRID of the coordinate reference system (CRS) to be used for the 3DCityDB instance. The SRID must be known to Oracle (see [here](../first-steps/setup-oracle.md#step-5-specify-the-coordinate-reference-system)). If the `SRID` is not set, no 3DCityDB instance is created and you end up with a plain Oracle Database container. |
| `HEIGHT_EPSG`        | EPSG code of the height system. You may omit it or use `0` (default value) if the value is unknown or the above `SRID` is already 3D.                                                                                                                                |
| `SRS_NAME`           | The srsName to be used in CityGML exports. If this variable is not set, it is automatically created in the form `urn:ogc:def:crs,crs:EPSG::<SRID>[,crs:EPSG::<HEIGHT_EPSG>]`. If `SRS_NAME` is set, `HEIGHT_EPSG` is ignored.                                       |
| `CHANGELOG`          | __yes__ or __no__ (default value) to specify whether the changelog extension should be created in the 3DCityDB instance.                                                                                                                                             |
| `DB_USER`            | Name of the database user that owns the 3DCityDB instance. The user is created in the PDB if it does not exist. The default value is `citydb`.                                                                                                                       |
| `ORACLE_PDB`         | Name of the pluggable database (PDB) in which the 3DCityDB instance is created. The default value is `FREEPDB1`, which is the PDB of the Free images. Set it to the PDB name of your base image when using other images, e.g., `ORCLPDB1` for the Enterprise Edition. |

/// table-caption
Environment variables of the 3DCityDB Oracle image.
///

!!! warning "Password rules"
    The value of `ORACLE_PWD` is used unquoted in SQL statements and connection strings by the startup script. Use a
    password that starts with a letter and only contains letters, digits, and the characters `_`, `$`, and `#`.
    Also note that the same password is used for the administrative accounts and the 3DCityDB user. Change the passwords
    after the first start if the container is not only used for testing.

Additional options of the Oracle base images, such as `ORACLE_CHARACTERSET`, `ENABLE_ARCHIVELOG`, or
`ENABLE_FORCE_LOGGING`, are documented in the
[Oracle Database container images documentation](https://github.com/oracle/docker-images/blob/main/OracleDatabase/SingleInstance/README.md){target="blank"}
and on the [Oracle Container Registry](https://container-registry.oracle.com/ords/ocr/ba/database){target="blank"}.

### First start and restarts

When a container is started for the first time, the Oracle base image creates a new database. This may take a few
minutes. As soon as the database is open, the base image prints `DATABASE IS READY TO USE!` to the container log and
executes the 3DCityDB startup script, which

1. creates the `USERS` tablespace if the base image does not provide one (e.g., the `lite` images),
2. creates the database user `DB_USER` with `ORACLE_PWD` as password, and grants it the privileges required for a
   3DCityDB instance (see [Oracle setup](../first-steps/setup-oracle.md#step-1-prepare-the-database-user)), and
3. sets up the 3DCityDB schema for this user, using the CRS and changelog settings from the environment variables.

Follow the container log to see when the setup is finished:

``` bash
docker logs -f citydb-oracle
```

``` text
Creating user 'citydb' ...
Creating user 'citydb' done.

Setting up 3DCityDB database schema for user 'citydb' ...
Setting up 3DCityDB database schema for user 'citydb' done.
```

The log then shows a summary of the 3DCityDB configuration. If the setup fails, the log contains the message
`Failed to create user '<DB_USER>'.` or `Failed to set up 3DCityDB database schema for user '<DB_USER>'.`

!!! note
    The container health status reported by `docker ps` is provided by the Oracle base image and only indicates
    whether the database is open. Check the container log to make sure the 3DCityDB setup has finished before
    connecting to the instance.

The startup script runs on **every** container start. If a 3DCityDB instance already exists for `DB_USER`, the setup
is skipped:

``` text
3DCityDB instance already exists for user 'citydb'. Skipping setup.
```

This means that changing `SRID`, `CHANGELOG`, or other 3DCityDB variables has no effect on an existing instance. Use the
[database scripts](db-scripts-oracle.md) and [database functions](db-functions-oracle.md#crs-functions) to change
an existing instance, or start over with a new container and an empty data volume.

### Persist data

Oracle stores its data files in `/opt/oracle/oradata` inside the container. Mount a named volume or a host directory to
this path to keep your 3DCityDB instance when the container is removed or the image is updated:

``` bash
docker run -d --name citydb-oracle -p 1521:1521 \
    -e ORACLE_PWD=changeMe_1234 \
    -e SRID=25832 \
    -v citydb-oradata:/opt/oracle/oradata \
3dcitydb-oracle
```

!!! tip
    When mounting a host directory instead of a named volume, the directory must be writable by the `oracle` user
    of the container (UID `54321`).

### Connect to the 3DCityDB instance

The container listens on the default Oracle port `1521`. Use the `docker run -p` switch to expose it to the host. A
container started with the command above hosts a 3DCityDB instance configured like this:

``` text
CONTAINER NAME    citydb-oracle
DB HOST           localhost or 127.0.0.1
DB PORT           1521
DB SERVICE (PDB)  FREEPDB1
DB USER           citydb
DB PASSWD         changeMe_1234
DB SRID           25832
DB GMLSRSNAME     urn:ogc:def:crs:EPSG::25832
```

SQL*Plus is included in the image, so you can open an SQL session inside the container:

``` bash
docker exec -it citydb-oracle sqlplus citydb/changeMe_1234@FREEPDB1
```

From the host or other machines, connect with any Oracle client using the service name of the PDB, for example
`citydb@//localhost:1521/FREEPDB1` with SQL*Plus or SQLcl, or the JDBC URL
`jdbc:oracle:thin:@//localhost:1521/FREEPDB1`.

### Check the 3DCityDB instance

The following queries check the version and the CRS of the 3DCityDB instance and make sure all database objects
are valid.

``` sql
SELECT version FROM TABLE(citydb_util.citydb_version);

SELECT srid, srs_name, coord_ref_sys_name FROM TABLE(citydb_util.db_metadata);

SELECT COUNT(*) FROM user_objects WHERE status <> 'VALID';
```

The last query should return `0`.

## Removing a container

To remove the container and all of its data, delete the container together with its data volume:

``` bash
docker rm -f citydb-oracle
docker volume rm citydb-oradata
```
