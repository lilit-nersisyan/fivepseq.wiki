# Features

## Count
- take multiple genomes as input 
- frame-shifts 
- scatter plots for amino acids 
- gene-set filter
- move canonical filtering to counts not to plotting

## Plot
- Export higher quality png (currently only possible with increasing figure size)
- If there are more than 8 samples, plot them on separate html canvases **CURRENT**

# bugs
- BUG: SVG frame barplots are empty

# Resolved issues 
## Count 
- filter by strand (0.1.5)
- Exclude outliers (0.2.0)

## Plot 
- Plot multiple directories only (plotting single directories is redundant and useless) (0.1.5)
- Remove asterisk if no title is provided (0.1.5) 
