Let's assess the quality of our sequencing data. We will use two common assessment programs, [SolexaQA++](http://solexaqa.sourceforge.net/) and [fastqc](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/).

---
OPTIONAL: run the SolexaQA++ analysis by running:

```
cd $DNAWORKING
bash $DNASCRIPTS/Assessment.sh

```

```
## Script to preprocess files before genome assembly

## Analyse all fastq files using SolexaQA++ analysis, and put results in a separate directory called "analysis"

# Makes the output directory
mkdir -p analysis;

# Runs SolexaQA++ analysis and puts outputs in the analysis directory
SolexaQA++ analysis raw/*.fastq.gz -d analysis;

# Opens a file window to look at the files
nautilus analysis
```