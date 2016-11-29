Figures can be generated using `data_plots.R`:

    > source("data_plots.R")

There will be a file prompt. Choose any master table file.

Use any pre-defined plot:

1. `plot_rep_cutoffs(matrix_cut, interval)`
1. `plot_macs_vs_matrix()`
1. `plot_fe_vs_matrix()`
1. `plot_macs_vs_fe()`
1. `plot_chr_vs_macs(rep_cut)`
1. `plot_matrix_score_hist(rep_cut)`
1. `plot_macs_score_hist(rep_cut)`
1. `plot_rep_count_hist()`
1. `plot_rep_percent_hist(breaks)`
1. `plot_anno_cat_hist(rep_cut)`
1. `plot_anno_cat_vs_rep()`
1. `plot_rep_count_vs_length()`
1. `plot_rep_count_vs_length_box()`
1. `plot_sample_anno_distribution()`
 * this one will need an annotation summary file for all the samples.

Or create your own using the base plot:

    plot_base() + [ggplot layers]