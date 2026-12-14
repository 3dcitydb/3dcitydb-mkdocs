# Tokio Takeshiba Dataset - Test Procedure (2)- Sample Commands

## Taking Advise (Inspecting Dataset)

### T001 - Advise

```bash
time python3 citydb-3dtiler.py \
--db-host 172.17.0.2 --db-port 5432 \
--db-name citydb-visualizer \
--db-schema citydb \
--db-username tester --db-password 123456 \
advise 2>&1 | tee shared/log_t001.txt
```

### T002 - Advise wo thematic surfaces

```bash
python3 citydb-3dtiler.py \
--db-host 172.17.0.2 --db-port 5432 \
--db-name citydb-visualizer \
--db-schema citydb \
--db-username tester --db-password 123456 \
--ignore-thematic-surfaces \
advise \
2>&1 | tee shared/log_t002.txt
```

## Tiling with Filter Options

### T003 - Just Tile

```bash
time python3 citydb-3dtiler.py \
--db-host 172.17.0.2 --db-port 5432 \
--db-name citydb-visualizer \
--db-schema citydb \
--db-username tester --db-password 123456 \
tile \
2>&1 | tee shared/log_t003.txt
```

### T004 - Tile wo thematic surfaces

```bash
time python3 citydb-3dtiler.py \
--db-host 172.17.0.2 --db-port 5432 \
--db-name citydb-visualizer \
--db-schema citydb \
--db-username tester --db-password 123456 \
--ignore-thematic-surfaces \
tile \
2>&1 | tee shared/log_t004.txt
```

### T005 - Tile only specific buildings

```bash
time python3 citydb-3dtiler.py \
--db-host 172.17.0.2 --db-port 5432 \
--db-name citydb-visualizer \
--db-schema citydb \
--db-username tester --db-password 123456 \
--id bldg_97287e3a-7844-4b71-b95f-840f8bdf224e,bldg_3fad10e5-8d5c-46b0-83c1-7d23afc798de,bldg_02fcca4c-df92-40b0-9895-9046578e3f1c,bldg_bc1eb1f9-0246-4335-9736-c7888b0f8c85 \
--type-name Building \
tile \
2>&1 | tee shared/log_t005.txt
```

### T006 - Tile only 10K objects after the first 3K

```bash
time python3 citydb-3dtiler.py \
--db-host 172.17.0.2 --db-port 5432 \
--db-name citydb-visualizer \
--db-schema citydb \
--db-username tester --db-password 123456 \
--limit 10000 --start-index 3000 \
tile 2>&1 | tee shared/log.txt
```

### T007 - Tile only the objects in the BBOX

```bash
time python3 citydb-3dtiler.py \
--db-host 172.17.0.2 --db-port 5432 \
--db-name citydb-visualizer \
--db-schema citydb \
--db-username tester --db-password 123456 \
--bbox 139.7496291,35.6608369,139.7568912,35.6651614,6697 \
tile 2>&1 | tee shared/log.txt
```

### T008 - Tile only the objects precisely in the BBOX

```bash
time python3 citydb-3dtiler.py \
--db-host 172.17.0.2 --db-port 5432 \
--db-name citydb-visualizer \
--db-schema citydb \
--db-username tester --db-password 123456 \
--bbox 139.7496291,35.6608369,139.7568912,35.6651614,6697 \
--bbox-mode contains-precise \
tile 2>&1 | tee shared/log.txt
```

## Customization in Tiling

### T009 - Tile with specific attributes & CQL2

```bash
time python3 citydb-3dtiler.py \
--db-host 172.17.0.2 --db-port 5432 \
--db-name citydb-visualizer \
--db-schema citydb \
--db-username tester --db-password 123456 \
--filter " \"gen_地区計画\" = '汐留西地区' AND S_WITHIN(~geom,Buffer(POINT(139.754951 35.668526),0.008))" \
tile \
--attributes selected \
--selected-attributes con_height__con_value,gen_地区計画 \
2>&1 | tee shared/log009.txt
```


### T010 - Tile with specific attributes & SQL Filter

```bash
time python3 citydb-3dtiler.py \
--db-host 172.17.0.2 --db-port 5432 \
--db-name citydb-visualizer \
--db-schema citydb \
--db-username tester --db-password 123456 \
--sql-filter "\"bldg_usage\" like '4%' AND st_intersects(st_buffer(st_geomfromtext('LINESTRING(139.754951 35.668526, 139.753383 35.665119, 139.757382 35.663719)', 6697), 0.0003), ~geom)" \
tile \
--attributes selected \
--selected-attributes con_height__con_value,gen_地区計画,bldg_usage \
2>&1 | tee shared/log010.txt
```


### T011 - Separate Tilesets by considering objectclasses

```bash
time python3 citydb-3dtiler.py \
--db-host 172.17.0.2 --db-port 5432 \
--db-name citydb-visualizer \
--db-schema citydb \
--db-username tester --db-password 123456 \
--sql-filter "~class <> 'TINRelief'" \
tile \
--separate-tilesets objectclass
2>&1 | tee shared/log-t011.txt
```

### T012 - Separate Tilesets by considering namespaces

```bash
time python3 citydb-3dtiler.py \
--db-host 172.17.0.2 --db-port 5432 \
--db-name citydb-visualizer \
--db-schema citydb \
--db-username tester --db-password 123456 \
--sql-filter "~namespace <> 'dem'" \
tile \
--separate-tilesets namespace
2>&1 | tee shared/log-t012.txt
```


### T013 - Tile without Styling and with custom folder

```bash
time python3 citydb-3dtiler.py \
--db-host 172.17.0.2 --db-port 5432 \
--db-name citydb-visualizer \
--db-schema citydb \
--db-username tester --db-password 123456 \
--sql-filter "~namespace <> 'dem' AND ~namespace <> 'tun'" \
tile \
--style-mode no-style \
--output-folder withnostyle \
2>&1 | tee shared/log-t013.txt
```

### T014 - Tile with custom style and transparency

```bash
time python3 citydb-3dtiler.py \
--db-host 172.17.0.2 --db-port 5432 \
--db-name citydb-visualizer \
--db-schema citydb \
--db-username tester --db-password 123456 \
--sql-filter "~namespace <> 'dem' AND ~namespace <> 'tun'" \
tile \
--custom-style materials_for_features/tum_colors_transparent.csv \
--transparency blend
2>&1 | tee shared/log-t014.txt
```

### T015 - Tile with property based styling method

```bash
time python3 citydb-3dtiler.py \
--db-host 172.17.0.2 --db-port 5432 \
--db-name citydb-visualizer \
--db-schema citydb \
--db-username tester --db-password 123456 \
--sql-filter "~namespace != 'dem' OR ~namespace !=  'wtr' OR ~namespace != 'tun'" \
tile \
--style-mode property-based \
--attributes selected \
--selected-attributes "gen_町・丁目コード","bldg_usage" \
2>&1 | tee shared/log-t015.txt
```

### T016 - Tile with all attributes

```bash
time python3 citydb-3dtiler.py \
--db-host 172.17.0.2 --db-port 5432 \
--db-name citydb-visualizer \
--db-schema citydb \
--db-username tester --db-password 123456 \
--sql-filter "~namespace != 'dem' OR ~namespace !=  'wtr' OR ~namespace != 'tun'" \
tile \
--attributes all \
2>&1 | tee shared/log-t016.txt
```


<!-- ## T001

python3 citydb-3dtiler.py \
--db-host 172.17.0.2 --db-port 5432 \
--db-name citydb-visualizer \
--db-schema citydb \
--db-username tester --db-password 123456 \
--type-name Building \
tile \
--attributes selected \
--selected-attributes "gen_町・丁目コード" \
--tiles-version 1.0

## T002

python3 citydb-3dtiler.py \
--db-host 172.17.0.2 --db-port 5432 \
--db-name citydb-visualizer \
--db-schema citydb \
--db-username tester --db-password 123456 \
--type-name Building \
tile \
--attributes selected \
--selected-attributes "gen_地区計画","gen_町・丁目コード","gen_説明注記" \
--tiles-version 1.0

## T003

python3 citydb-3dtiler.py \
--db-host 172.17.0.2 --db-port 5432 \
--db-name citydb-visualizer \
--db-schema citydb \
--db-username tester --db-password 123456 \
--type-name Building \
tile \
--attributes all

# T006

python3 citydb-3dtiler.py \
--db-host 172.17.0.2 --db-port 5432 \
--db-name citydb-visualizer \
--db-schema citydb \
--db-username tester --db-password 123456 \
--filter '"con_height__con_value" > 15' \
tile \
--attributes selected \
--selected-attributes "gen_町・丁目コード","con_height__con_value"

python3 citydb-3dtiler.py \
--db-host 172.17.0.2 --db-port 5432 \
--db-name citydb-visualizer \
--db-schema citydb \
--db-username tester --db-password 123456 \
--filter 'con_height__con_value > 15' \
tile \
--attributes selected \
--selected-attributes "gen_町・丁目コード","con_height__con_value"

python3 citydb-3dtiler.py \
--db-host 172.17.0.2 --db-port 5432 \
--db-name citydb-visualizer \
--db-schema citydb \
--db-username tester --db-password 123456 \
--filter '"gen_町・丁目コード" > 4' \
tile \
--attributes selected \
--selected-attributes "gen_町・丁目コード","con_height__con_value" \
--tiles-version 1.0


# T007

python3 citydb-3dtiler.py \
--db-host 172.17.0.2 --db-port 5432 \
--db-name citydb-visualizer \
--db-schema citydb \
--db-username tester --db-password 123456 \
--sql-filter " \"gen_町・丁目コード\" > 4 AND ST_INTERSECTS(ST_BUFFER(ST_GEOMFROMTEXT('LineString(139.752314 35.662958, 139.755611 35.662007, 139.756337 35.661610)', 6697), 0.0003), ~geom) " \
tile \
--attributes selected \
--selected-attributes "gen_町・丁目コード","con_height__con_value" -->