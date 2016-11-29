Master tables are generated in `results/`.

## Columns

### Merging / samples

* `chr`/`start`/`end` from merged regions (`MACSscore_summary_valid_merged.bed`)
* `sample_count`
* [Sample name 1]
* ...
* [Sample name *n*]

### Annotation information

source: `[sample name].anno`

* `detailed_annotation`
* `annotation`
* TODO: `annotation_type`
* `gene`

### Matrix information

source: `mast_out.bed`

* `P53match_score_max`
* TODO: `matrix_ID`
* TODO: `P53match_scores`
* TODO: `matrix_IDs`

### BED information

source: `MACSscore_summary_valid_merged.anno`

* `MACS_max` from intersections with samples
* `FE_max` from intersections with samples

### Repeat information

source: `target.fa`

* `repeat_count`
* `peak_length`
* `repeat_proportion`


## File specifics

Filename pattern is `ChIP_master_table_[VALUE TYPE]_[FILTER].txt`

### Value types

`VALUE_TYPE` denotes what value is used under the sample name columns.

* MACS
* FE

### Filters

`FILTER` denotes the filter (if any) applied to the data.

* maxmat
    * all rows
* intersect
    * only contains rows with `sample_count` > 1
* 6mat
    * only contains rows with `MACS_max` > 6