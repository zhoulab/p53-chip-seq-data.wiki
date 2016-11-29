Input files are stored in in `data/`.

## Sample `.bed` files

`data/ValidSamples/`

* `[sample_name]_peaks.bed`
* Headers absent
* Column order:
 * `Chr`
 * `Start`
 * `End`
 * `PeakID`
 * `MACS_Score`

## FE Files

`data/FEFiles/`

* `[sample_name]_peaks.xls`
* ignore first 23 lines
* column order:
    * `chr`
    * `start` (+1)
    * `stop`
    * `length` (`stop` - `start - 1`)
    * MACS score (col 7)
    * `fold_enrichment`

## `mast_out.bed`
* notable columns:
    * `Seq_name`
    * `hit_start`
    * `hit_end`
    * `hit_p.value`

## `target.fa`
* parsed by `Bio.SeqIO`