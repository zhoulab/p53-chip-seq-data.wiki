Master tables are generated in `results/`.

## Columns

Below, columns are grouped together by source. Columns names are in bold.

### Merging / samples

* **chr**/**start**/**end** from merged regions (`MACSscore_summary_valid_merged.bed`)
* **sample_count**
* **[Sample name 1]**
* ...
* **[Sample name *n*]**

### Annotation information

source: `etc/MACSscore_summary_valid_merged.anno`

* **detailed_annotation**
* **annotation**
* TODO: **annotation_type**
* **gene**

### Matrix information

source: `data/mast_out.bed`

* **P53match\_score\_all**
    * comma-delimited list of P53 match scores
* **P53match\_score\_max**
    * maximum value P53 match score from **P53match\_score\_all**
* TODO: **matrix\_ID\_max**
   * row index from `mast_out.bed` corresponding to **P53match\_score\_max**
* TODO: **matrix\_ID\_all**
   * comma-delimited list of row indices from `mast_out.bed` corresponding to values in **P53match\_score\_all**

### BED information

intersect with merged peaks and aggregate scores.

source: `etc/MACSscore_summary_valid_fe.bed`

* **MACS_all**
    * comma-delimited list of MACS scores
* **MACS_max**
    * maximum value MACS score from `MACS_all`
* **FE_all**
    * comma-delimited list of Fold Enrichment scores
* **FE_max**
    * maximum value Fold Enrichment score from **FE_all**

### Repeat information

source: `data/target.fa`

* `repeat_count`
* `peak_length`
* `repeat_proportion`

## File specifics

Filename pattern is `ChIP_master_table_[VALUE TYPE]_[FILTER].txt`

* `VALUE_TYPE` denotes what value is used under the sample name columns.
* `FILTER` denotes the filter option (if any) applied to the data.

### Value types

* `MACS`
* `FE`

### Filters

* `maxmat`
    * exclude the comma-delimited aggregation columns
* `intersect`
    * only contains rows with `sample_count` > 1
* `6mat`
    * only contains rows with `MACS_max` > 6