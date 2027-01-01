---
title: Performance tuning
description: Tuning the configuration of PostgreSQL for the 3DCityDB
tags:
  - 3dcitydb
  - postgresql
  - performance tuning
---

The configuration of the PostgreSQL server has a significant impact on the performance of the 3DCityDB. This applies to
[importing](../citydb-tool/import.md) and [exporting](../citydb-tool/export.md) data as well as to queries on the
database, for example with filters on feature properties. The default settings of PostgreSQL are chosen so that the server
runs on almost any machine. For a large 3DCityDB, they are usually far too small, so adapting them to your system is worth
the effort.

The settings on this page apply to every PostgreSQL server, no matter whether it is installed on a machine or runs in
a [Docker container](docker.md#performance-tuning).

## Important settings

The following settings have the greatest influence on queries and imports:

| Setting                | Default value | Description                                                                                                                                                           |
|------------------------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `shared_buffers`       | `128MB`       | Memory that PostgreSQL uses to cache data. About a quarter of the total memory is a common value for a dedicated database server.                                     |
| `effective_cache_size` | `4GB`         | Estimate of the memory available for caching data, including the cache of the operating system. It does not reserve memory, but makes the use of indexes more likely. |
| `work_mem`             | `4MB`         | Memory for a single sort or hash operation. If it is too small, PostgreSQL writes temporary files to disk.                                                            |
| `random_page_cost`     | `4`           | Estimated cost of reading a random page from disk. A value of about `1.1` is common for SSDs and makes the use of indexes more likely.                                |
| `maintenance_work_mem` | `64MB`        | Memory for maintenance operations such as creating indexes.                                                                                                           |
| `max_wal_size`         | `1GB`         | Amount of changes that are logged before PostgreSQL has to write all changed data to disk. A higher value helps with large imports.                                   |

!!! warning
    Be careful with high values for `work_mem`. The memory is not limited per server, but per operation. A single query can
    use it several times, and so can all other queries running at the same time.

## Generating settings for your system

Database optimization is a complex topic, but tools like [PGTune](https://pgtune.leopard.in.ua/){target="blank"} help
you quickly get a suitable set of settings. Enter the version of your PostgreSQL server and the parameters of your
system, and PGTune suggests settings like these:

``` text
# DB Version: 17
# OS Type: linux
# DB Type: dw
# Total Memory (RAM): 32 GB
# CPUs num: 16
# Connections num: 100
# Data Storage: ssd

max_connections = 100
shared_buffers = 8GB
effective_cache_size = 24GB
maintenance_work_mem = 2GB
checkpoint_completion_target = 0.9
wal_buffers = 16MB
default_statistics_target = 500
random_page_cost = 1.1
effective_io_concurrency = 200
work_mem = 36157kB
huge_pages = try
min_wal_size = 4GB
max_wal_size = 16GB
max_worker_processes = 16
max_parallel_workers_per_gather = 8
max_parallel_workers = 16
max_parallel_maintenance_workers = 4
```

Use the suggested settings as a starting point, and check with your own data and queries whether they improve the
performance.

### Number of connections

The number of connections you enter in PGTune becomes the value of `max_connections`, and also affects the suggested
`work_mem`. It must be high enough for all applications that use the database at the same time. For example, `citydb-tool`
opens a separate connection for each [thread](../citydb-tool/export.md#controlling-the-export-process), and web services
often keep many connections open. If the number is too low, PostgreSQL rejects further connections. The default value of
PostgreSQL is `100`.

### Parallel queries

PostgreSQL can split large queries among several processes. On a server with many CPUs, this can make them considerably
faster. How many processes are used is controlled by these settings, which are also part of the suggestions of PGTune:

- `max_worker_processes` and `max_parallel_workers` limit the number of processes for the entire server. Both are
  usually set to the number of CPUs.
- `max_parallel_workers_per_gather` limits the number of additional processes for a single part of a query.
- `max_parallel_maintenance_workers` does the same for creating an index.

Each of these processes can use `work_mem` for itself, so more processes also need more memory.

For highly parallel queries, it can also help to increase `max_locks_per_transaction`, for which PGTune does not suggest a
value. Try a higher value such as `1024`, and check with your own queries whether it makes a difference. In a Docker
container, you might also have to increase the [shared memory](docker.md#hints-for-highly-parallel-systems).

## Applying the settings

Add the settings to the configuration file `postgresql.conf` of your PostgreSQL server. The following command shows where
to find it:

``` sql
SHOW config_file;
```

Then restart the server. Some settings, such as `shared_buffers` and `max_connections`, only take effect after a restart.

If you use Docker, you can pass the settings when starting the container instead, as described
[here](docker.md#performance-tuning).

## JIT compilation

PostgreSQL can compile parts of expensive queries before running them (just-in-time compilation, JIT). This helps with
long evaluations over many rows, but can slow down queries that only return a few features, for example filters with a
limit. JIT compilation is enabled by default up to PostgreSQL 18, and disabled from PostgreSQL 19 on.

If such queries are slower than expected, run them with `EXPLAIN ANALYZE`. If the output contains a `JIT` section that
accounts for much of the execution time, first disable JIT compilation in your session and run the query again:

``` sql
SET jit = off;
```

If this helps, you can disable it for the entire database. The setting applies to new connections, and a restart of
the server is not required. Applications that keep their connections open, such as web services, may have to be
restarted:

``` sql
ALTER DATABASE <database name> SET jit = off;
```
