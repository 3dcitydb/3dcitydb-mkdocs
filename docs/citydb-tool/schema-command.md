---
title: Schema command
description: Listing and describing the feature types and data types of the 3DCityDB
tags:
  - citydb-tool
  - schema
  - cql2
---

The `schema` command shows which feature types and data types are available in the 3DCityDB `v5`, which properties they
have, and how they are related to each other. It provides [subcommands](#commands) for listing and describing the types.

This information is particularly useful for writing filters: it tells you the names of the properties, how to build a
property path, and which values a property can be compared with. The CQL2 documentation explains how to use the output
to [find properties and data types](cql2-properties.md#finding-properties-and-data-types) for a filter.

## Synopsis

```bash
citydb schema [OPTIONS] COMMAND
```

## Options

The `schema` command inherits global options from the main [`citydb`](cli.md) command. Additionally, the `schema list`
and `schema describe` subcommands offer more options tailored to their respective tasks.

### Global options

--8<-- "docs/citydb-tool/includes/global-options.md"

For more details on the global options and usage hints, see [here](cli.md#options).

### Schema list options

| Option        | Description                                                                                     | Default value |
|---------------|-------------------------------------------------------------------------------------------------|---------------|
| `[<type>...]` | Types whose subtypes are listed, given as `[prefix:]name`. Without types, all types are listed. |               |
| `--tree`      | Show the type hierarchy as a tree.                                                              |               |

The above options are only available for the `schema list` command.

### Schema describe options

| Option                                          | Description                                                                                                      | Default value |
|-------------------------------------------------|------------------------------------------------------------------------------------------------------------------|---------------|
| `<type>...`                                     | Feature types and data types to describe, given as `[prefix:]name`.                                              |               |
| `--all`                                         | Describe all types.                                                                                              |               |
| `-o`, <code>--output=&lt;file&#124;-&gt;</code> | Write the descriptions to JSON. Use `-` for `stdout`.                                                            |               |
| `--descriptions`                                | Print the descriptions of the properties on the console.                                                         |               |
| `--include-generic-attributes`                  | Include generic attributes and their data types.                                                                 |               |
| `-s`, `--feature-scope=<scope>`                 | Feature scope: `all`, `active`. For `active`, only generic attributes of non-terminated features are considered. | `all`         |

The above options are only available for the `schema describe` command. Either type names or `--all` must be given.

### Database connection options

--8<-- "docs/citydb-tool/includes/db-options.md"

For more details on the database connection options and usage hints, see [here](database.md#using-command-line-options).

## Commands

| Command                                     | Description                                                                                |
|---------------------------------------------|--------------------------------------------------------------------------------------------|
| [`help`](cli.md#help-and-cli-documentation) | [Display help information about the specified command.](cli.md#help-and-cli-documentation) |
| [`list`](#listing-types)                    | [List feature types and data types of the database schema.](#listing-types)                |
| [`describe`](#describing-types)             | [Describe feature types and data types with their properties.](#describing-types)          |

## Usage

### Listing types

Use the `schema list` command to find the name of a type. Without a type name, it lists all feature types and data types.

=== "Linux"

    ```bash
    ./citydb schema list \
        -H localhost \
        -d citdb \
        -u citydb_user \
        -p mySecret
    ```

=== "Windows CMD"

    ```bat
    citydb schema list ^
        -H localhost ^
        -d citdb ^
        -u citydb_user ^
        -p mySecret
    ```

The list is divided into two parts, shortened here to a few types. Top-level feature types are marked.

```text
=== Feature types ===
...
bldg:AbstractBuilding
bldg:Building (top-level)
bldg:BuildingConstructiveElement
...
=== Data types ===
...
con:Elevation
con:Height
...
```

If you pass the name of a type, only this type and all its direct and indirect subtypes are listed. The `--tree` option
shows the hierarchy instead of a sorted list. It can be used with and without type names.

=== "Linux"

    ```bash
    ./citydb schema list [...] con:AbstractConstruction
    ./citydb schema list [...] con:AbstractConstruction --tree
    ```

=== "Windows CMD"

    ```bat
    citydb schema list [...] con:AbstractConstruction
    citydb schema list [...] con:AbstractConstruction --tree
    ```

For a given type, the tree also contains its supertypes. The type itself is marked with `*`:

```text
=== Hierarchy of con:AbstractConstruction ===
core:AbstractObject
`-- core:AbstractFeature
    `-- core:AbstractFeatureWithLifespan
        `-- core:AbstractCityObject
            `-- core:AbstractSpace
                `-- core:AbstractPhysicalSpace
                    `-- core:AbstractOccupiedSpace
                        `-- * con:AbstractConstruction
                            |-- bldg:AbstractBuilding
                            |   |-- bldg:Building (top-level)
                            |   `-- bldg:BuildingPart
                            |-- brid:AbstractBridge
                            |   |-- brid:Bridge (top-level)
                            |   `-- brid:BridgePart
                            |-- con:OtherConstruction (top-level)
                            `-- tun:AbstractTunnel
                                |-- tun:Tunnel (top-level)
                                `-- tun:TunnelPart
```

Data types whose name starts with `ADEOf` are not listed. They are only extension points for ADEs and have no properties.

!!! note
    The types are read from the [metadata tables](../3dcitydb/metadata-module.md) of the database you connect to. The
    command shows what can be stored in the database, not what it contains. Use the [`info`](info.md) command to find out
    which feature types are present in your data.

### Describing types

To get the details of a type, pass its name to the `schema describe` command. You can specify several types, and feature
types and data types can be mixed. They are described in the given order. Use `--all` to describe all types, for example
to [write them to a JSON file](#writing-json).

=== "Linux"

    ```bash
    ./citydb schema describe [...] bldg:Building
    ./citydb schema describe [...] bldg:Building con:Height
    ```

=== "Windows CMD"

    ```bat
    citydb schema describe [...] bldg:Building
    citydb schema describe [...] bldg:Building con:Height
    ```

The prefix can be omitted, in which case upper and lower case are ignored. For example, `building` is the same as
`bldg:Building`. With a prefix, the name must be written exactly as shown in the list of types. The same rules apply to
the `schema list` command.

### Reading the output

The following example shows the output for `bldg:Building`, shortened to a few properties. The timestamps and log levels
in front of each line are omitted.

```text
=== bldg:Building (top-level feature type, object class 901) ===
Description: A Building is a free-standing, self-supporting construction that is roofed, usually walled, ...
Supertype: bldg:AbstractBuilding
Subtypes: none
Attributes:
  core:identifier                    0..1  string
    core:codeSpace                   1..1  string
  core:name                          0..*  core:Code (string)
  core:creationDate                  0..1  timestamp
  con:elevation                      0..*  con:Elevation
  con:height                         0..*  con:Height (double)
  bldg:storeysAboveGround            0..1  core:Integer (integer)
  bldg:storeyHeightsAboveGround      0..1  core:MeasureOrNilReasonList (array)
  ...
Geometries:
  core:envelope                      0..1  core:Envelope
  core:lod2Solid                     0..1  core:AbstractSolid
  depr:lod4Solid                     0..1  core:AbstractSolid
  ...
Related objects:
  core:generalizesTo                 0..*  -> core:AbstractCityObject (relates)
  core:boundary                      0..*  -> core:AbstractSpaceBoundary (contains)
  bldg:address                       0..*  -> core:Address
  ...
```

The first lines describe the type itself:

- The title contains the name and the kind of the type. Feature types can be abstract or top-level. The number is the ID
  of the feature type in the [`OBJECTCLASS`](../3dcitydb/metadata-module.md#objectclass-table) table.
- `Supertype` and `Subtypes` only list the direct relatives. Use [`schema list --tree`](#listing-types) to see the
  complete hierarchy.
- `Value type` is only shown for data types that have a value, see [below](#value-types).

The properties include those inherited from all supertypes. They are ordered from general to specific, so that the
properties of the type itself come after the inherited ones. Deprecated properties (`depr`) are always listed last.
The properties are divided into three groups:

| Group             | Content                                                                                                             | Type column                                                                                                    |
|-------------------|---------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| `Attributes`      | Simple and complex attributes.                                                                                      | Data type, followed by its [value type](#value-types) in parentheses. Basic properties only have a value type. |
| `Geometries`      | Geometry properties, including the envelope.                                                                        | Geometry type.                                                                                                 |
| `Related objects` | Properties that refer to other objects, such as boundary surfaces, addresses, appearances, and implicit geometries. | Target type after the arrow (`->`).                                                                            |

The second column shows how often a property can occur. For example, `0..1` is an optional property with a single value,
and `0..*` can have any number of values. This column is only available if the database provides this information,
which requires 3DCityDB `v5.2` or higher.

Properties indented below another property are nested properties, such as the code space of `core:identifier`.

For relations to other features, the target is followed by the kind of relation: With `contains`, the target is
a part of the feature, such as the boundary surfaces of a building. With `relates`, it is an independent feature that
is only referenced.

!!! tip
    Use the `--descriptions` option to print a description below each property.

### Value types

The value type shows which values a property can be compared with, for example in a [CQL2 filter](cql2.md). The
possible value types are `string`, `integer`, `double`, `boolean`, and `timestamp`.

Some complex data types use one of their own properties as value. Describe the data type to see which one:

```text
=== con:Height (data type) ===
Description: Height represents a vertical distance (measured or estimated) between a low reference and a high reference.
Supertype: none
Subtypes: none
Value type: double (from con:value)
Attributes:
  con:highReference  1..1  core:Code (string)
  con:lowReference   1..1  core:Code (string)
  con:status         1..1  core:String (string)
  con:value          1..1  core:Measure (double)
```

There are two special cases:

- **No value type**: The data type has no value of its own, as for `con:Elevation` in the example above. Only its nested
  properties can be compared.
- **Arrays**: The property stores a list in a single value, shown as `array` or, for example, `doubleArray`. Such
  values cannot be compared.

### Including generic attributes

Generic attributes are not part of the schema but are defined by the data. Use the `--include-generic-attributes` option
to add the generic attributes that are stored for the described feature types. They are listed after the properties:

=== "Linux"

    ```bash
    ./citydb schema describe [...] bldg:Building --include-generic-attributes
    ```

=== "Windows CMD"

    ```bat
    citydb schema describe [...] bldg:Building --include-generic-attributes
    ```

```text
Generic attributes:
  gen:energyPerformance  gen:GenericAttributeSet
    gen:certification    core:String
    gen:demand           core:Double
  gen:ownerName          core:String
```

- Attributes of a generic attribute set are indented below the set. Sets inside another set are listed without their
  attributes.
- If an attribute is stored with several data types, all of them are listed.
- For an abstract feature type, the generic attributes of all its subtypes are listed.
- If no generic attributes are stored for a feature type, `Generic attributes: none` is printed.

By default, the generic attributes of all features are listed. Use `--feature-scope=active` to ignore terminated
features. This option requires `--include-generic-attributes`.

The names are the steps of a property path. How to use generic attributes in a filter is explained in the
[CQL2 documentation](cql2-properties.md#generic-attributes).

!!! note
    The generic attributes are read from the stored features. Depending on the size of the database, this may take more
    time.

### Writing JSON

The descriptions can also be written as JSON using the `--output` option. If a file path is provided, the JSON output
will be written to that file. If `-` is specified instead of a file path, the JSON output will be written to `stdout`.

=== "Linux"

    ```bash
    ./citydb schema describe [...] --all -o types.json      # write all types to a file
    ./citydb schema describe [...] con:Height -o -          # write a single type to stdout
    ```

=== "Windows CMD"

    ```bat
    citydb schema describe [...] --all -o types.json
    citydb schema describe [...] con:Height -o -
    ```

The JSON output contains the name and version of the database and an array with one object per type. The following
example shows the output for `bldg:Building`, shortened to two types.

```json
{
  "metadata": {
    "database": {
      "name": "3D City Database",
      "version": "5.2.0"
    }
  },
  "types": [
    {
      "name": "bldg:Building",
      "kind": "featureType",
      "objectClassId": 901,
      "description": "A Building is a free-standing, self-supporting construction ...",
      "abstract": false,
      "topLevel": true,
      "superType": "bldg:AbstractBuilding",
      "properties": [
        {
          "name": "bldg:buildingPart",
          "description": "Relates the building parts to the Building.",
          "type": "core:FeatureProperty",
          "target": "bldg:BuildingPart",
          "relationType": "contains",
          "minOccurs": 0,
          "maxOccurs": "unbounded"
        }
      ]
    },
    ...
    {
      "name": "con:AbstractConstruction",
      ...
      "superType": "core:AbstractOccupiedSpace",
      "properties": [
        ...
        {
          "name": "con:height",
          "description": "Specifies qualified heights of the construction above ground or below ground.",
          "type": "con:Height",
          "valueType": "double",
          "minOccurs": 0,
          "maxOccurs": "unbounded"
        },
        ...
      ]
    },
    ...
  ]
}
```

Unlike on the console, each type only contains the properties it defines itself. The inherited properties are found in its
supertypes, which are always included in the output. To get all properties of a type, follow `superType` up to the type
without a supertype and collect the properties on the way. The requested types come first, followed by the supertypes
that were not requested.

With the `--include-generic-attributes` option, `metadata` also contains the database connection, the feature scope, and
the time of creation, because the output then depends on the data. The requested feature types get the additional array
`genericAttributes`. It is not added to supertypes that were not requested.

```json
"genericAttributes": [
  {
    "name": "gen:energyPerformance",
    "types": ["gen:GenericAttributeSet"],
    "attributes": [
      {
        "name": "gen:certification",
        "types": ["core:String"]
      },
      ...
    ]
  },
  ...
]
```

The descriptions of the properties are always included in the JSON output. Names without a value are left out, for
example `subTypes` if a type has no subtypes. The following names are not self-explanatory:

| Property                 | Description                                                                                                                      |
|--------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| `metadata`               | Database from which the descriptions were created and, with generic attributes, how and when they were read.                     |
| `kind`                   | `featureType` or `dataType`.                                                                                                     |
| `objectClassId`          | ID of the feature type in the `OBJECTCLASS` table. Not present for data types.                                                   |
| `valueType`              | [Value type](#value-types) of the property or data type. Not present if it cannot be compared.                                   |
| `arrayType`              | Type of the array, given instead of `valueType` if the value is an array.                                                        |
| `valueProperty`          | Property that provides the value of a data type, for example `con:value` for `con:Height`.                                       |
| `target`                 | Feature type or geometry type the property refers to.                                                                            |
| `relationType`           | `contains` or `relates`. Only present for relations to other features.                                                           |
| `minOccurs`, `maxOccurs` | Number of times the property can occur. `maxOccurs` is a number or `unbounded`. Requires 3DCityDB `v5.2` or higher.              |
| `properties`             | Properties of a type or nested properties of a property. The properties of a data type are only listed for the data type itself. |
| `genericAttributes`      | Generic attributes stored for the feature type with their data types. `attributes` contains the attributes of a set.             |

!!! tip
    The JSON output is defined by the JSON schema `schema-description.schema.json`, which is available in the
    `json-schema` folder of the citydb-tool installation directory.
