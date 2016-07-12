```
## Script to preprocess files before genome assembly

## Trimming by PHRED quality score
# Makes the output directory
mkdir -p trimmed;

# Runs SolexaQA++ dynamictrim and puts outputs in the trimmed directory
SolexaQA++ dynamictrim raw/*.fastq.gz -d trimmed;

## Sort into properly paired reads above 25bp
# Makes the output directory
mkdir -p lengthsorted;
# We will use a loop to iterate over 3 pairs of reads,
# since SolexaQA++ lengthsort requires both paired reads as input

for var in PE310 MP2000 MP5000; do

SolexaQA++ lengthsort trimmed/${var}_L.fastq.trimmed.gz trimmed/${var}_R.fastq.trimmed.gz -d lengthsorted;

done


```