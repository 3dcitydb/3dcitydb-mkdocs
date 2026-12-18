---
title: Database functions for Oracle
description: PL/SQL packages installed with 3DCityDB for Oracle AI Database
tags:
  - 3dcitydb
  - database functions
  - oracle
---

# Database functions for Oracle

The 3DCityDB `v5` for Oracle AI Database is shipped with database-side functions that are automatically installed
during setup. They provide the same functionality as the [functions for PostgreSQL](db-functions.md): deleting or
terminating city objects, computing their envelopes, managing the Coordinate Reference System (CRS) of the 3DCityDB
instance, and utility functions for integrating the 3DCityDB with other tools.

For Oracle, the functions are written in `PL/SQL` and organized in packages that reside in the schema of the 3DCityDB
instance, alongside the data tables. Functions are therefore called with the package name as prefix, for example
`citydb_delete.delete_feature`. Users who access the 3DCityDB instance of another database user must additionally
qualify the package with the schema name (see [schema-qualified examples](db-scripts-oracle.md#granting-and-revoking-access)).

The following table lists the available packages and the [access modes](db-scripts-oracle.md#granting-and-revoking-access)
for which they are granted to other users.

| Package                  | Purpose                                                       | Granted for access mode |
|--------------------------|---------------------------------------------------------------|-------------------------|
| `citydb_delete`          | [Delete functions](#delete-functions)                         | `RW`                    |
| `citydb_terminate`       | [Terminate functions](#terminate-functions)                   | `RU`, `RW`              |
| `citydb_envelope`        | [Envelope functions](#envelope-functions) (read-only)         | `RO`, `RU`, `RW`        |
| `citydb_envelope_update` | [Envelope functions](#envelope-functions) (updating envelopes) | `RU`, `RW`              |
| `citydb_srs`             | [CRS functions](#crs-functions) (read-only)                   | `RO`, `RU`, `RW`        |
| `citydb_srs_admin`       | [CRS functions](#crs-functions) (changing the CRS)            | schema owner only       |
| `citydb_util`            | [Utility functions for the 3DCityDB schema](#utility-functions)                       | `RO`, `RU`, `RW`        |
| `citydb_schema`          | [Utility functions for objects in the 3DCityDB schema](#utility-functions)                       | `RO`, `RU`, `RW`        |

/// table-caption
PL/SQL packages of the 3DCityDB for Oracle.
///

Arrays of IDs are passed to and returned from the functions using the collection type `NUMBER_TAB`, which is
created in the 3DCityDB schema together with the packages.

!!! note
    Functions that modify data, such as the delete and terminate functions, cannot be called from a `SELECT` statement
    in Oracle (`ORA-14551: cannot perform a DML operation inside a query`). Call them from a PL/SQL block instead, as shown in
    the examples below.

## Delete functions

The delete functions enable the removal of single or multiple city objects while automatically managing integrity
constraints between database tables. They provide low-level APIs for deleting data from various tables — from individual
geometries in the [`GEOMETRY_DATA`](geometry-module.md#geometry_data-table) table (`delete_geometry_data` function) to
entire features in the [`FEATURE`](feature-module.md#feature-table) table, alongside their properties, geometries, and
appearances (`delete_feature` function). All delete functions are part of the `citydb_delete` package.

| Function                                                                               | Return type                  | Description                                                                       |
|----------------------------------------------------------------------------------------|------------------------------|-----------------------------------------------------------------------------------|
| **`cleanup_schema`** (procedure)                                                       | –                            | Truncates all data tables                                                         |
| **`delete_feature`**<br/>`(pid NUMBER)` or <br/> `(pid_array NUMBER_TAB)`              | `NUMBER` or<br/>`NUMBER_TAB` | Deletes entries from `FEATURE` table<br/>based on an `id` or `id` array           |
| **`delete_property`**<br/>`(pid NUMBER)` or <br/> `(pid_array NUMBER_TAB)`             | `NUMBER` or<br/>`NUMBER_TAB` | Deletes entries from `PROPERTY` table<br/>based on an `id` or `id` array          |
| **`delete_geometry_data`**<br/>`(pid NUMBER)` or <br/> `(pid_array NUMBER_TAB)`        | `NUMBER` or<br/>`NUMBER_TAB` | Deletes entries from `GEOMETRY_DATA` table<br/>based on an `id` or `id` array     |
| **`delete_implicit_geometry`**<br/>`(pid NUMBER)` or <br/> `(pid_array NUMBER_TAB)`    | `NUMBER` or<br/>`NUMBER_TAB` | Deletes entries from `IMPLICIT_GEOMETRY` table<br/>based on an `id` or `id` array |
| **`delete_appearance`**<br/>`(pid NUMBER)` or <br/> `(pid_array NUMBER_TAB)`           | `NUMBER` or<br/>`NUMBER_TAB` | Deletes entries from `APPEARANCE` table<br/>based on an `id` or `id` array        |
| **`delete_surface_data`**<br/>`(pid NUMBER)` or <br/> `(pid_array NUMBER_TAB)`         | `NUMBER` or<br/>`NUMBER_TAB` | Deletes entries from `SURFACE_DATA` table<br/>based on an `id` or `id` array      |
| **`delete_tex_image`**<br/>`(pid NUMBER)` or <br/> `(pid_array NUMBER_TAB)`            | `NUMBER` or<br/>`NUMBER_TAB` | Deletes entries from `TEX_IMAGE` table<br/>based on an `id` or `id` array         |
| **`delete_address`**<br/>`(pid NUMBER)` or <br/> `(pid_array NUMBER_TAB)`              | `NUMBER` or<br/>`NUMBER_TAB` | Deletes entries from `ADDRESS` table<br/>based on an `id` or `id` array           |

Like their PostgreSQL counterparts, the delete functions are provided in two forms:

- **Deletion of single entries:** One variant accepts the primary key `id` of a single entry to be deleted and returns the
  `id` value if the deletion is successful. If `NULL` is returned, the entry has either already been deleted or an error
  occurred during the deletion process.
- **Deletion of multiple entries:** The other variant accepts a `NUMBER_TAB` collection of `id` values and returns the
  `id` values of the successfully deleted entries as `NUMBER_TAB`.

The following examples demonstrate how to delete features from PL/SQL blocks:

```sql
-- delete a single feature by id
DECLARE
  v_id NUMBER;
BEGIN
  v_id := citydb_delete.delete_feature(1234);
  DBMS_OUTPUT.PUT_LINE('Deleted feature: ' || v_id);
END;
/

-- delete multiple features by passing a collection of ids
DECLARE
  v_ids     NUMBER_TAB;
  v_deleted NUMBER_TAB;
BEGIN
  SELECT id BULK COLLECT INTO v_ids FROM feature WHERE ... ;
  v_deleted := citydb_delete.delete_feature(v_ids);
  DBMS_OUTPUT.PUT_LINE('Deleted ' || v_deleted.COUNT || ' feature(s)');
END;
/
```

The collection-based delete functions require fewer `DELETE` statements and may therefore be faster than deleting the
same number of entries by invoking the delete function for each individual `id`. For very large collections that cover a
significant portion of the table, deleting entries in smaller groups can be more efficient.

The example below deletes all buildings from the 3DCityDB using the single-`id` version of `delete_feature`:

```sql
DECLARE
  v_id NUMBER;
BEGIN
  FOR rec IN (SELECT id FROM feature WHERE objectclass_id = 901) LOOP
    v_id := citydb_delete.delete_feature(rec.id);
  END LOOP;
END;
/
```

!!! note
    When deleting a feature, all its subfeatures connected through
    [`contains`](feature-module.md#relationships) relationships (`val_relation_type = 1`) are deleted as well, following the
    same rules as described for [PostgreSQL](db-functions.md#delete-functions).

The `cleanup_schema` procedure **truncates all data tables** of the 3DCityDB instance and resets their sequences.
This is the fastest way to delete all content from your 3DCityDB `v5`:

```sql
EXEC citydb_delete.cleanup_schema;
```

!!! warning
    `cleanup_schema` cannot be rolled back. Because the 3DCityDB tables share the user schema with any other tables
    of the database user, the procedure only truncates the 3DCityDB data tables (including the changelog table). It aborts
    with the error `ORA-20001` if tables outside the 3DCityDB reference 3DCityDB tables through foreign keys. Drop these
    foreign keys or tables before running `cleanup_schema`.

## Terminate functions

Instead of physically removing city objects, the `terminate_feature` function of the `citydb_terminate` package marks
features as terminated by setting their `termination_date`. See the [PostgreSQL documentation](db-functions.md#terminate-functions)
for a detailed explanation of the concept, which applies to Oracle without changes.

| Function                                                                                    | Return type                  | Description                                                               |
|---------------------------------------------------------------------------------------------|------------------------------|---------------------------------------------------------------------------|
| **`terminate_feature`**<br/>`(pid NUMBER, metadata JSON)` or <br/>`(pid_array NUMBER_TAB, metadata JSON)` | `NUMBER` or<br/>`NUMBER_TAB` | Terminates features in the `FEATURE` table based on an `id` or `id` array |

The optional `metadata` parameter is a JSON object that sets the columns `termination_date`, `last_modification_date`,
`reason_for_update`, `updating_person`, and `lineage` of the terminated features. Timestamps must be given in the format
`YYYY-MM-DDTHH24:MI:SS.FF+TZH:TZM`. Omitted timestamps default to the current time, and an omitted `updating_person`
defaults to the current database user. Subfeatures connected through `contains` relationships are always terminated
together with the feature.

The following example terminates a single feature based on its database `id`:

```sql
DECLARE
  v_id NUMBER;
BEGIN
  v_id := citydb_terminate.terminate_feature(
    1234,
    JSON('{
      "reason_for_update": "test reason",
      "updating_person": "test person",
      "lineage": "test lineage"
    }')
  );
  DBMS_OUTPUT.PUT_LINE('Terminated feature: ' || v_id);
END;
/
```

## Envelope functions

The envelope functions calculate the 3D bounding box of features.

| Function                                                                                              | Return type    | Description                                                                         |
|-------------------------------------------------------------------------------------------------------|----------------|-------------------------------------------------------------------------------------|
| **`citydb_envelope.get_feature_envelope`**<br/>`(fid NUMBER, compute_envelope NUMBER)`                | `SDO_GEOMETRY` | Returns the envelope geometry of a given feature                                    |
| **`citydb_envelope_update.update_feature_envelope`**<br/>`(fid NUMBER, compute_envelope NUMBER)`      | `SDO_GEOMETRY` | Returns the envelope geometry of a given feature and stores it in the `FEATURE` table |

Both functions take the primary key `id` of a feature as input. When the `compute_envelope` parameter is set to `0`
(default), the envelope currently stored in the `envelope` column of the `FEATURE` table is returned. When set to `1`,
or when the stored value is `NULL`, the envelope is computed from the geometries of the feature and its subfeatures
connected through [`contains`](feature-module.md#relationships) relationships across all LoDs, including implicit
geometries. The returned `SDO_GEOMETRY` is the minimal 3D rectangle that encloses the feature, and it can be directly used
as the value for the `envelope` column of the `FEATURE` table.

`get_feature_envelope` only reads data and can be used in queries:

```sql
SELECT citydb_envelope.get_feature_envelope(id, 1) FROM feature WHERE objectid = 'BLDG_0001';
```

`update_feature_envelope` corresponds to the `set_envelope` option of the PostgreSQL function. It additionally writes
the computed envelopes to the `envelope` column of all traversed features and must therefore be called from a PL/SQL
block:

```sql
DECLARE
  v_envelope SDO_GEOMETRY;
BEGIN
  v_envelope := citydb_envelope_update.update_feature_envelope(1234, 1);
END;
/
```

## CRS functions

The CRS functions manage the CRS of the 3DCityDB instance and provide CRS information.

| Function                                                                                                                  | Return type     | Description                                                        |
|---------------------------------------------------------------------------------------------------------------------------|-----------------|--------------------------------------------------------------------|
| **`citydb_srs_admin.change_schema_srid`** (procedure)<br/>`(p_target_srid INTEGER, p_target_srs_name VARCHAR2, p_transform INTEGER)` | –               | Updates the coordinate system of the 3DCityDB instance             |
| **`citydb_srs.check_srid`**<br/>`(p_srid INTEGER)`                                                                        | `INTEGER`       | Checks whether a given SRID is defined in Oracle (`1` = true, `0` = false) |
| **`citydb_srs.get_coord_ref_sys_info`**<br/>`(p_srid INTEGER)`                                                            | `CRS_INFO_TAB`  | Returns the name, type and WKT representation of the specified CRS |
| **`citydb_srs.is_coord_ref_sys_3d`**<br/>`(p_srid INTEGER)`                                                               | `INTEGER`       | Checks whether a CRS is a true 3D system                           |
| **`citydb_srs.is_db_coord_ref_sys_3d`**()                                                                                 | `INTEGER`       | Checks whether the 3DCityDB uses a true 3D CRS                     |
| **`citydb_srs.transform_or_null`**<br/>`(p_geom SDO_GEOMETRY, p_srid INTEGER)`                                            | `SDO_GEOMETRY`  | Transforms a geometry to another CRS, or returns `NULL` for `NULL` input |

The procedure `change_schema_srid` changes the CRS of all `SDO_GEOMETRY` columns in the 3DCityDB schema. It takes the
Oracle SRID of the new CRS and its OGC-compliant name as inputs and operates in two modes, determined by the value of the
`p_transform` parameter:

- **Update metadata only:** Changes the SRID of the geometries and the spatial metadata without transforming
  coordinates (`p_transform = 0`, default).
- **Transform coordinates:** Additionally transforms the coordinates of geometries already stored in the database to
  the new CRS (`p_transform = 1`).

The procedure updates the [`DATABASE_SRS`](metadata-module.md#database_srs-table) table and the entries of the Oracle
spatial metadata view `USER_SDO_GEOM_METADATA`, and drops and recreates the spatial indexes. Depending on the table
size, this can be time-consuming.

```sql
EXEC citydb_srs_admin.change_schema_srid(25833, 'urn:ogc:def:crs:EPSG::25833', 1);
```

!!! warning
    `change_schema_srid` must be executed by the owner of the 3DCityDB schema. Since the 3DCityDB tables share the user
    schema with any other tables of the database user, the procedure changes **all** `SDO_GEOMETRY` columns owned by
    the user, including columns of tables that do not belong to the 3DCityDB.

The remaining functions validate SRIDs and provide information about coordinate reference systems:

```sql
SELECT citydb_srs.check_srid(25832) FROM dual;

SELECT * FROM TABLE(citydb_srs.get_coord_ref_sys_info(25832));
```

## Utility functions

The utility functions provide version and metadata information, and look up sequence values and object-class
hierarchies. Functions returning a collection are queried using the `TABLE` operator.

| Function                                                                                                  | Return type   | Description                                                                    |
|-----------------------------------------------------------------------------------------------------------|---------------|--------------------------------------------------------------------------------|
| **`citydb_util.citydb_version`**()                                                                        | `VERSION_TAB` | Returns the version of the 3DCityDB instance (`version`, `major_version`, `minor_version`, `minor_revision`) |
| **`citydb_util.db_metadata`**()                                                                           | `DB_INFO_TAB` | Returns metadata about the 3DCityDB instance (`srid`, `srs_name`, `coord_ref_sys_name`, `coord_ref_sys_kind`, `wktext`) |
| **`citydb_util.get_seq_values`**<br/>`(p_seq_name VARCHAR2, p_seq_count INTEGER)`                         | `NUMBER_TAB`  | Returns `n` values from the given sequence of the 3DCityDB schema              |
| **`citydb_schema.get_child_objectclass_ids`**<br/>`(p_class_id INTEGER, p_skip_abstract INTEGER)`         | `NUMBER_TAB`  | Returns the `id` values of all transitive subclasses of the given object class |

```sql
SELECT * FROM TABLE(citydb_util.citydb_version);

SELECT srid, srs_name, coord_ref_sys_name FROM TABLE(citydb_util.db_metadata);

SELECT * FROM TABLE(citydb_util.get_seq_values('feature_seq', 10));

SELECT * FROM TABLE(citydb_schema.get_child_objectclass_ids(900, 1));
```

## Differences to PostgreSQL

The following table maps the PostgreSQL functions to their Oracle counterparts where the name or usage differs.

| PostgreSQL                                       | Oracle                                                          |
|--------------------------------------------------|-----------------------------------------------------------------|
| `cleanup_schema(schema_name)`                    | `citydb_delete.cleanup_schema`                                  |
| `delete_*` functions                             | `citydb_delete.delete_*`                                        |
| `terminate_feature`                              | `citydb_terminate.terminate_feature`                            |
| `get_feature_envelope(..., set_envelope = 0)`    | `citydb_envelope.get_feature_envelope`                          |
| `get_feature_envelope(..., set_envelope = 1)`    | `citydb_envelope_update.update_feature_envelope`                |
| `change_schema_srid`                             | `citydb_srs_admin.change_schema_srid`                           |
| `check_srid`, `get_coord_ref_sys_info`, `is_coord_ref_sys_3d`, `is_db_coord_ref_sys_3d` | `citydb_srs.*`                                          |
| `citydb_version`, `db_metadata`, `get_seq_values` | `citydb_util.*`                                                |
| `get_child_objectclass_ids`                      | `citydb_schema.get_child_objectclass_ids`                       |

The following PostgreSQL functions have no Oracle counterpart:

- `get_implicit_geometry_envelope`, `get_envelope`, and `change_column_srid` are only used internally and are not
  available to users.
- `db_properties`, `get_current_schema`, `set_current_schema`, and `schema_exists`. In Oracle, the 3DCityDB instance is
  always the schema of the database user, and the optional `schema_name` parameters of the PostgreSQL functions are not
  needed. Use `ALTER SESSION SET CURRENT_SCHEMA` to work with the 3DCityDB instance of another user.
