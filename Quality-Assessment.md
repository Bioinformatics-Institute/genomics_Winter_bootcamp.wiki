Let's assess the quality of our sequencing data. We will use two common assessment programs, [SolexaQA++](http://solexaqa.sourceforge.net/) and [fastqc](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/).

To obtain help on the program and a list of options on the command-line, enter:
```
# SolexaQA++ and subprograms help
SolexaQA++

SolexaQA++ analysis

SolexaQA++ dynamictrim

SolexaQA++ lengthsort

# Fastqc help
fastq --help

```

It's a good idea to refer back to these if you get lost. Remember to pipe outputs to less (` |less `) if the output scrolls past too fast.

---
OPTION 1: run the SolexaQA++ analysis by running:

```
cd $DNAWORKING
bash $DNASCRIPTS/Analysis.sh
```
This will run a script that analyses all our FASTQ files, puts the outputs in $DNAWORKING/analysis, and opens a window to look at the files.

---
OPTION 2: Run the SolexaQA++ by entering the following commands:
```

## Analyse all fastq files using SolexaQA++ analysis, and put results in a separate directory called "analysis"

# Change to the correct directory
cd $DNAWORKING

# Makes the output directory
mkdir -p $DNAWORKING/analysis;

# Runs SolexaQA++ analysis and puts outputs in the analysis directory
SolexaQA++ analysis $DNARAW/*.fastq.gz -d $DNAWORKING/analysis;

# Opens a file window to look at the files
nautilus $DNAWORKING/analysis
```

Let's examine and discuss these outputs for a while.

---
OPTIONAL: Run fastqc and examine some of the FASTQ files.

You can run fastqc by typing:
```
fastqc
```
This will open the GUI (Graphic User Interface) version of fastqc, where you can browse to the fastq files (`/home/user/genomics_WBC/raw/`).

Alternatively, you can load files directly from the command-line:

```
# Run fastqc on one file, put the outputs in analysis
fastqc $DNARAW/PE310_L.fastq.gz -outdir $DNAWORKING/analysis
# View the report in firefox
firefox $DNAWORKING/analysis/PE310_L_fastqc.html

```

Let's discuss the fastqc results. 