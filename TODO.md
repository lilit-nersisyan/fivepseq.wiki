# Features

## Setup
- install phantomjs automatically (conda install phantomjs selenium pillow)

## Count
- single log file **NEXT**
- binomial test for frames
- frame-shifts 
- use translation table information from gff (e.g. transl_table=11) for proper amino acid translation

## Plot
- y-axis label for frame barplots **CURRENT**
- Generate entry page of contents and general info on the input **NEXT**
- Mention fivepseq version on the plots; please cite us  **NEXT**
- Export higher quality png (currently only possible with increasing figure size)

# bugs
- BUG: SVG frame barplots are empty

# Resolved issues 

## Count 
- outlier detection options: constant threshold or probability (0.2.0)
- filter by strand (0.1.5)
- Exclude outliers (0.2.0)
- gene-set filter (0.2.1)
- soft mask: remove case-sensitivity from codon check

## Plot 
- combining replicates by taking average (0.4.0)
- Draw legend on top of the figures, not on them.
- Triangle plots out of range for low-count samples.
- Hover annotation and frame names adjusted (0.2.0). 
- Transparent points in triangle plot (0.2.0). 
- Change frame barplot names (0.1.5)
- Supplementary figures: scatter plots for amino acids (0.3.1)
- Supplementary figures: codon heatmaps with +6 distance (0.3.0)
- Scale scatter plots (0.2.2)
- Plots not more than 8 samples (0.2.0)
- Plot multiple directories only (plotting single directories is redundant and useless) (0.1.5)
- Remove asterisk if no title is provided (0.1.5) 

# Suspended issues 
- take multiple genomes as input - is resolved with bash for now
- Plot groups separately based on user-supplied data sheet - explicitely supply different groups for now (max num of samples: 8) 