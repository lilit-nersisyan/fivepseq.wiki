v1.0b2 

- dynamic title for html documents
- genesets not working in python 3. Reason: has_key is not a function for dictionaries (replace with 'keyname' in dictionary)
- replaced time.clock() with time.time()
- codon line chart raw count bug fixed
- frame barplots displaying maximum p-value 
- compute peak p-values for meta-counts based on Poisson distribution

#v1.0b2 TODO 
- rerun with new version and change the frame barplot image in the _static/global_frame_preference.png 
- write documentation for peaks and p-values

# Features

## Count
- exclude 17 nucleotides from termination and start for codon-relative pauses. 
- binomial test for frames
- frame-shifts 
- use translation table information from gff (e.g. transl_table=11) for proper amino acid translation

## Plot
- Export higher quality png (currently only possible with increasing figure size)

# bugs
- BUG: SVG frame barplots are empty


# Resolved issues 

## Count 
- genesets not working in python 3. Reason: has_key is not a function for dictionaries (replace with 'keyname' in dictionary) (1.0b2)
- single log file (0.5.0)
- outlier detection options: constant threshold or probability (0.2.0)
- filter by strand (0.1.5)
- Exclude outliers (0.2.0)
- gene-set filter (0.2.1)
- soft mask: remove case-sensitivity from codon check

## Plot
- codon linecharts do not display correct raw counts (1.0b2)
- Change the html name of the main report (yest_test now) (1.0b2)
- Forbid shuffling samples. It's alphabetical (1.0b0)
- Mention fivepseq version on the plots; please cite us (0.6.0)
- Generate entry page of contents and general info on the input (0.6.0)
- y-axis label for frame barplots (0.4.2)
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
- install phantomjs automatically (conda install phantomjs selenium pillow) - won't resolve
- take multiple genomes as input - is resolved with bash for now
- Plot groups separately based on user-supplied data sheet - explicitely supply different groups for now (max num of samples: 12) 