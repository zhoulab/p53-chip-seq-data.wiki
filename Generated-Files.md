Generated files are stored in `etc/`.

## `MACSscore_summary_valid_fe.bed`

    concat_sample_beds.R

* concatenation of sample BED files with additional columns for fold enrichment and peak length

## `MACSscore_summary_valid_merged.bed`

    $ bedtools merge -i <(tail -n+2 MACSscore_summary_valid_fe.bed | sort -k1,1 -k2,2n)

* chr, start, stop columns

## `MACSscore_summary_valid_merged.anno`

    $ module load gcc/5.2.0 homer/4.8
    $ annotatePeaks.pl <(cut -f 1,2,3 MACSscore_summary_valid_merged.bed) dm6
