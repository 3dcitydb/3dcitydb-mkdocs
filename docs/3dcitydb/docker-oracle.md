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

!!! note "Password rules for `ORACLE_PWD`"
    Replace `<theSecretPassword>` with your own password before running these commands. It must:

    - be at least 15 characters long and start with a letter;
    - contain at least two uppercase letters, two lowercase letters, and two digits;
    - contain at least two special characters selected from `_`, `$`, and `#`;
    - use only letters, digits, `_`, `$`, and `#`;
    - not match the username, its reverse, or the database name, and not contain `oracle` in any casing;
    - when changing an existing password, differ from the previous password by at least 8 characters;
    - be no longer than 1,024 bytes (the Oracle AI Database 26ai maximum).

!!! note "Oracle PDB names"
    Replace `<PDB name>` in the run commands with the PDB service name for the selected base image: `FREEPDB1` for
    Oracle AI Database Free or `ORCLPDB1` for Oracle AI Database Enterprise Edition. Use the actual PDB name for other images.

=== "Linux"

    ``` bash
    git clone https://github.com/3dcitydb/3dcitydb.git
    cd 3dcitydb

    docker build -f Dockerfile.oracle -t 3dcitydb-oracle --build-arg BASEIMAGE_TAG=latest .

    docker run -d --name citydb-oracle -p 1521:1521 \
        -e ORACLE_PWD=<theSecretPassword> \
        -e SRID=<EPSG code> \
        [-e HEIGHT_EPSG=<EPSG code>] \
        [-e SRS_NAME=<mySrsName>] \
        [-e CHANGELOG=<yes|no>] \
        [-e DB_USER=<username>] \
        -e ORACLE_PDB=<PDB name> \
        -v citydb-oradata:/opt/oracle/oradata \
    3dcitydb-oracle

    docker logs -f citydb-oracle
    ```

=== "Windows CMD"

    ``` bat
    git clone https://github.com/3dcitydb/3dcitydb.git
    cd 3dcitydb

    docker build -f Dockerfile.oracle -t 3dcitydb-oracle --build-arg BASEIMAGE_TAG=latest .

    docker run -d --name citydb-oracle -p 1521:1521 ^
        -e ORACLE_PWD=<theSecretPassword> ^
        -e SRID=<EPSG code> ^
        [-e HEIGHT_EPSG=<EPSG code>] ^
        [-e SRS_NAME=<mySrsName>] ^
        [-e CHANGELOG=<yes|no>] ^
        [-e DB_USER=<username>] ^
        -e ORACLE_PDB=<PDB name> ^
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
    docker build -f Dockerfile.oracle -t 3dcitydb-oracle --build-arg BASEIMAGE_TAG=latest .
    ```

=== "Windows CMD"

    ``` bat
    git clone https://github.com/3dcitydb/3dcitydb.git
    cd 3dcitydb
    docker build -f Dockerfile.oracle -t 3dcitydb-oracle --build-arg BASEIMAGE_TAG=latest .
    ```

Docker builds the image for the CPU architecture of your machine. Images for `amd64` and `arm64` are both supported.

!!! tip
    By default, `git clone` checks out the latest development state. To build an image for a specific 3DCityDB release,
    check out the corresponding release tag (`git checkout v<version>`) before running `docker build`. Only releases
    that include the `Dockerfile.oracle` file support Oracle.

### Build arguments

The following build-argument settings select one of the two recommended full Oracle base images. Pass each argument to `docker build` using `--build-arg <NAME>=<value>`. The examples below explicitly select the `latest` tag.

#### Oracle AI Database Free

| Build argument      | Value for the recommended image                         | Description                                                                                                                                                  |
|---------------------|---------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `BASEIMAGE_NAME`    | `container-registry.oracle.com/database/free`           | Oracle AI Database Free base image.                                                                                                                          |
| `BASEIMAGE_TAG`     | `latest`                                                | Latest image tag in the Free repository. The Dockerfile default is `23.26.3.0`; pass `latest` explicitly to use the latest image.                              |
| `BUILDER_IMAGE_TAG` | `21-jdk-jammy`                                          | Tag of the Eclipse Temurin image used in the build stage (Dockerfile default).                                                                                |
| `CITYDB_VERSION`    | _omit to use the source version_                        | Version shown in the container log. If omitted, it is read from the source `version.txt` file.                                                               |

/// table-caption
Build arguments for the recommended Oracle AI Database Free image.
///

#### Oracle AI Database Enterprise Edition

| Build argument      | Value for the recommended image                              | Description                                                                                                                                                  |
|---------------------|--------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `BASEIMAGE_NAME`    | `container-registry.oracle.com/database/enterprise`          | Oracle AI Database Enterprise Edition base image.                                                                                                            |
| `BASEIMAGE_TAG`     | `latest`                                                     | Latest image tag in the Enterprise Edition repository. The Dockerfile default is `23.26.3.0`; pass `latest` explicitly to use the latest image.                |
| `BUILDER_IMAGE_TAG` | `21-jdk-jammy`                                               | Tag of the Eclipse Temurin image used in the build stage (Dockerfile default).                                                                                |
| `CITYDB_VERSION`    | _omit to use the source version_                             | Version shown in the container log. If omitted, it is read from the source `version.txt` file.                                                               |

/// table-caption
Build arguments for the recommended Oracle AI Database Enterprise Edition image.
///

!!! note "Version-specific tags"
    The Dockerfile's current default tag, `23.26.3.0`, corresponds to the full Oracle AI Database version `23.26.3.0.0`; the registry tag omits the final `.0` segment. Oracle's five-part release number identifies the major release, release-update year, update quarter, monthly recommended patch level, and recut level, respectively.

### Choose a base image

Oracle publishes additional database images and variants. The following two full images are the recommended choices for 3DCityDB. Oracle's [Container Registry guide](https://docs.oracle.com/en/operating-systems/oracle-linux/podman/registries.html#registry_ocr){target="blank"} uses Podman commands, but the registry requirements also apply to Docker: licensed images require sign-in and acceptance of their license terms, and Docker users authenticate with `docker login`.

=== "Oracle AI Database Free"

    Oracle AI Database 26ai Free is available without signing in to the Oracle Container Registry. It is suitable for smaller 3DCityDB datasets that fit the Free Edition limits: up to 2 CPUs, 2 GB of RAM, and 12 GB of user data. See Oracle's [Free Edition licensing restrictions](https://docs.oracle.com/en/database/oracle/oracle-database/26/xeinl/licensing-restrictions.html){target="blank"}.

    ```bash
    docker build -f Dockerfile.oracle -t 3dcitydb-oracle:free \
        --build-arg BASEIMAGE_NAME=container-registry.oracle.com/database/free \
        --build-arg BASEIMAGE_TAG=latest .
    ```

=== "Oracle AI Database Enterprise Edition"

    Choose Enterprise Edition when a dataset or workload exceeds the Free Edition limits. Sign in to the Oracle Container Registry and accept the Enterprise Edition license terms before building:

    ```bash
    docker login container-registry.oracle.com

    docker build -f Dockerfile.oracle -t 3dcitydb-oracle:ee \
        --build-arg BASEIMAGE_NAME=container-registry.oracle.com/database/enterprise \
        --build-arg BASEIMAGE_TAG=latest .
    ```

    The Enterprise Edition image uses `ORCLPDB1` as its default PDB name. Set the [`ORACLE_PDB`](#usage-and-configuration) environment variable accordingly when starting the container.

Oracle also publishes additional images and variants, including Lite and release-update-specific tags. This guide recommends the full Free and Enterprise Edition images above. For image details and available tags, see the [Oracle Container Registry](https://container-registry.oracle.com/ords/ocr/ba/database){target="blank"}. The `latest` tag moves as Oracle publishes new images; check that it refers to a database release supported by the 3DCityDB version you are building.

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
| `ORACLE_PDB`         | Name of the PDB in which the 3DCityDB instance is created. The suggested default PDB name is `FREEPDB1` for Oracle AI Database Free and `ORCLPDB1` for Enterprise Edition. If omitted, this variable defaults to `FREEPDB1`; set it to the PDB name of the selected base image. |

/// table-caption
Environment variables of the 3DCityDB Oracle image.
///

!!! warning "Password rules"
    The startup script uses `ORACLE_PWD` unquoted in SQL statements and connection strings. Follow the password rules in the
    note under [TL;DR](#tl-dr). The same password is used for the administrative accounts and the 3DCityDB user. Change the
    passwords after the first start if the container is not only used for testing.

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

!!! note
    Replace `<theSecretPassword>` with your own password and `<PDB name>` with the PDB service name for the selected
    base image, using the mapping in the Oracle PDB names note above.

``` bash
docker run -d --name citydb-oracle -p 1521:1521 \
    -e ORACLE_PWD=<theSecretPassword> \
    -e SRID=25832 \
    -e ORACLE_PDB=<PDB name> \
    -v citydb-oradata:/opt/oracle/oradata \
3dcitydb-oracle
```

!!! tip
    When mounting a host directory instead of a named volume, the directory must be writable by the `oracle` user
    of the container (UID `54321`).

### Connect to the 3DCityDB instance

The container listens on the default Oracle port `1521`. Use the `docker run -p` switch to expose it to the host. A
container started with the command above hosts a 3DCityDB instance configured like this:

!!! note
    Replace `<PDB name>` below with the same PDB service name used for `ORACLE_PDB`: `FREEPDB1` for Free Edition or
    `ORCLPDB1` for Enterprise Edition. Replace `<theSecretPassword>` with the password you provided to `ORACLE_PWD`.

``` text
CONTAINER NAME    citydb-oracle
DB HOST           localhost or 127.0.0.1
DB PORT           1521
DB SERVICE (PDB)  <PDB name>
DB USER           citydb
DB PASSWD         <theSecretPassword>
DB SRID           25832
DB GMLSRSNAME     urn:ogc:def:crs:EPSG::25832
```

SQL*Plus is included in the image, so you can open an SQL session inside the container:

``` bash
docker exec -it citydb-oracle sqlplus citydb/<theSecretPassword>@<PDB name>
```

From the host or other machines, connect with any Oracle client using the service name of the PDB, for example
`citydb@//localhost:1521/<PDB name>` with SQL*Plus or SQLcl, or the JDBC URL
`jdbc:oracle:thin:@//localhost:1521/<PDB name>`.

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
