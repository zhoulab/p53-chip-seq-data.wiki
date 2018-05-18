* chr start end – The locations obtained from 11 validated samples bedtools merged peaks.
* sample_count – This column denotes the number of samples contained in the merged peak.
* 11 samples – Each column contains a MACS/FE score from the corresponding MACS1.4 analysis peak files from the 11 validated samples.
* MACS/FE scores – The scores associate with each peak obtained for each sample using MACS1.4 peak and summit files. 
* detailed_annotation – This column is obtained from Homer annotation of the merged bed file and contains the “Detailed Annotation” information for each peak location – Eg. promoter-TSS (NR_047705).
* annotation – This column gives just the annotation category from the Homer detailed_annotation, eg. LTR, TSS, etc.
* annotation_type – This column gives the sub-type of annotation from the Homer annotation, eg. LTR type can be Gypsy, Pao, etc.
* gene - This column is obtained from Homer annotation of the merged peaks bed file and denotes the gene annotated to be closest to the peak.
* P53match_score – This column represents the presence of the P53 consensus motif in this peak region and the MEME mast score (-log10(hit_p-value)) associated with it.
* repeat_count - The repetitive regions are obtained using Homer findMotifs.pl -mask option which annotates repeats using Ns. This number is obtained using Biopython Seq.IO library which parses the target.fa from Homer output fasta file to count the number of Ns in each peak region. 
* peak_length – The length of the peak location, ie chr (end) – (start).
* repeat_proportion - Calculated as repeat_count/peak_length.