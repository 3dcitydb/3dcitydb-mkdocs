---
# title: Relational schema overview
description: 3DCityDB v5 database schema
tags:
  - 3dcitydb
  - relational schema
  - overview
  - oracle
---

# Relational schema overview

The 3D City Database `v5` is a major revision of the previous `v4` release. The database schema has been
completely redesigned, significantly simplified, and restructured. Unlike `v4`, it no longer uses individual feature
tables with dedicated attribute columns. Instead, the schema is streamlined with fewer tables, including a single
`FEATURE` table for storing all features and objects, and a single `PROPERTY` table that holds most attributes and
associations.

The following figure illustrates the complete 3DCityDB `v5` relational database schema. The tables, columns, and
relationships are identical for all supported database systems. Only the column data types differ, as explained
[below](#database-specific-data-types).

=== "PostgreSQL"

    ![relational schema](assets/relational-schema.png)
    /// figure-caption
    Relational schema of the 3DCityDB `v5` for PostgreSQL/PostGIS.
    ///

=== "Oracle"

    ![relational schema for Oracle](assets/relational-schema-oracle.png)
    /// figure-caption
    Relational schema of the 3DCityDB `v5` for Oracle. A [PDF version](https://github.com/3dcitydb/3dcitydb/blob/master/oracle/db-schema/3dcitydb-schema.pdf){target="blank"}
    of the schema diagram is available in the 3DCityDB GitHub repository.
    ///

All tables of the relational schema are logically grouped into five modules, which are discussed in the
following chapters:

- [**Feature module**](feature-module.md): Contains the core tables for storing feature information, excluding geometry and appearance data.
- [**Geometry module**](geometry-module.md): Contains tables for storing both explicit and implicit geometry data.
- [**Appearance module**](appearance-module.md): Contains tables for storing appearance information.
- [**Metadata module**](metadata-module.md): Holds meta-information about features and their properties.
- [**Codelist module**](codelist-module.md): Stores codelists with their corresponding values.

!!! note
    Although conceptually the database model is applicable to any database system, the following chapters
    mostly use PostgreSQL-specific examples. Figures are available for both PostgreSQL and Oracle, and differences of
    the Oracle implementation are explained where relevant.

## Database-specific data types

The 3DCityDB uses the native data types of each database system. The following table maps the column data types of
the PostgreSQL/PostGIS schema to the corresponding data types of the Oracle schema.

| Purpose                                    | PostgreSQL/PostGIS                                     | Oracle                     |
|--------------------------------------------|--------------------------------------------------------|----------------------------|
| Primary and foreign keys                   | `bigint`                                               | `NUMBER(38)`               |
| Keys of metadata tables, type identifiers  | `integer`                                              | `NUMBER(10)`               |
| Integer values (`val_int`)                 | `bigint`                                               | `NUMBER(38)`               |
| Floating point values                      | `double precision`                                     | `BINARY_DOUBLE`            |
| Boolean flags (e.g., `is_abstract`)        | `integer`                                              | `NUMBER(1)`                |
| Strings                                    | `text`                                                 | `VARCHAR2(n)` with `n` up to `4000` |
| Timestamps                                 | `timestamptz`                                          | `TIMESTAMP WITH TIME ZONE` |
| JSON data                                  | `jsonb`                                                | `JSON`                     |
| Binary data                                | `bytea`                                                | `BLOB`                     |
| Geometries                                 | `geometry` (e.g., `geometry(GEOMETRYZ)`, `geometry(POINTZ)`) | `SDO_GEOMETRY`       |

/// table-caption
Mapping of PostgreSQL/PostGIS data types to Oracle data types in the 3DCityDB `v5` schema.
///

!!! note
    Unlike `text` in PostgreSQL, `VARCHAR2` columns in Oracle have a maximum length, which is shown for each column in
    the Oracle schema diagrams. Most string columns allow `1000` characters, while columns for longer values, such as
    `val_string`, `val_uri`, or `identifier_codespace`, allow `4000` characters.

### Oracle-specific schema details

In addition to the data types, the Oracle implementation of the schema has the following characteristics:

- **Schema:** All tables, sequences, and [PL/SQL packages](db-functions-oracle.md) are created in the schema of the
  database user that runs the setup. There is no separate schema for the database functions like `citydb_pkg` in
  PostgreSQL.
- **Sequences:** Like in PostgreSQL, primary keys in most tables are populated from sequences named `<table>_SEQ` (e.g.,
  `FEATURE_SEQ`), which are used as column default values. The `NAMESPACE`, `OBJECTCLASS`, and `DATATYPE` tables use predefined IDs, while `DATABASE_SRS.SRID` is set from the selected CRS; these keys do not use sequences.
- **Spatial metadata:** Every `SDO_GEOMETRY` column is registered in the Oracle spatial metadata view
  `USER_SDO_GEOM_METADATA` with the SRID of the 3DCityDB instance. Implicit geometries in the `implicit_geometry` column of
  the `GEOMETRY_DATA` table use local coordinates and are registered without SRID.
- **Spatial indexes:** The `envelope` column of the `FEATURE` table and the `geometry` column of the `GEOMETRY_DATA`
  table are indexed with Oracle spatial indexes (`MDSYS.SPATIAL_INDEX_V2`).
- **Changelog:** The [changelog extension](../first-steps/setup-oracle.md#step-6-create-changelog-extension) adds the
  `FEATURE_CHANGELOG` table with its sequence and two triggers on the `FEATURE` table.
