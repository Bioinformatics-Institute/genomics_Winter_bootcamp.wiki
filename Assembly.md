# Genome assembly using de-bruijn graph-based assemblers

In this tutorial we will assemble the _V.pirina_ contig using Velvet. Velvet is an example of an assembler that is designed to deal with the problem of assembling large numbers of short reads.

[Here](https://en.wikipedia.org/wiki/Velvet_assembler) is an excellent description of Velvet, and the de-bruijn graph that underpins the assembler.Let's discuss the theory of genome assembly briefly.

---

Let's examine the help text for velvet.
Velvet consists of two subprograms, `velveth` and `velvetg`. 

```
velveth

velvetg
```
As we saw before, velveth is basically a preparation step to get the data ready for velvetg.
With the obvious usefulness of PacBio or Illumina long read technology, it's good to highlight where we would fit this data into this process.

When running velveth, there are a number of switches and options, including:

```
directory: directory name for output files
```
Fairly self explanatory.
```
hash_length: EITHER an odd integer (if even, it will be decremented) <= 55 (if above, will be reduced)
           : OR: m,M,s where m and M are odd integers (if not, they will be decremented) with m < M <= 55 (if above, will be reduced) and s is a step (even number). Velvet will then hash from k=m to k=M with a step of s
```
This one takes a bit of explaining. The hash length is the size of the k-mer that the reads are broken down into before k-mer counting. So, it is a critical parameter. You can set a single number (not an even number) or, you can set a range of numbers (between m and M) to try, and velveth output for them all. We will only set a single number due to time restrictions.
```
filename: path to sequence file or - for standard input

File format options:
	-fasta	-fastq	-raw	-fasta.gz	-fastq.gz	-raw.gz	-sam	-bam	-fmtAuto
	(Note: -fmtAuto will detect fasta or fastq, and will try the following programs for decompression : gunzip, pbunzip2, bunzip2

File layout options for paired reads (only for fasta and fastq formats):
	-interleaved	: File contains paired reads interleaved in the one file (default)
	-separate	: Read 2 separate files for paired reads
```
How velveth expects input files to be presented. 
```
Read type options:
	-short	-shortPaired
	...
	-short9	-shortPaired9
	-short10	-shortPaired10
	-long	-longPaired
	-reference
```
Possible library type. When using PacBio or Illumina long reads, they could be included as a `-long` library. However, in many cases long reads are assembled into contigs as part of the service. Assembled reads could be included as a `-reference` library, but this depends on the genome and the completeness of the long read assembly, and would need to be carefully assessed.

---
OPTION 1: Run velvet by running:
```
cd $DNAWORKING
bash $DNASCRIPTS/Assembly.sh
```
---
OPTION 2: Run velvet by entering:
```
velveth # Call the program velveth \
assembly # output to a directory called assembly \
31 # Use a k-mer size of 31 \
-shortPaired -fastq -separate # Library 1 has these characteristics \
trimmed/PE310_L.fastq.trimmed.gz trimmed/PE310_R.fastq.trimmed.gz # Left and right reads for library 1 \
-shortPaired2 -fastq -separate # Library 2 has these characteristics \
trimmed/MP2000_L.fastq.trimmed.gz trimmed/MP2000_R.fastq.trimmed.gz # Left and right reads for library 2 \
-shortPaired3 -fastq -separate # Library 3 has these characteristics \
trimmed/MP5000_L.fastq.trimmed.gz trimmed/MP5000_R.fastq.trimmed.gz # Left and right reads for library 3 ;

velvetg # Call the program velvetg \
assembly #  velvetg expects the output of velveth to be in this directory \
-ins_length 319 # Expected insert size for library 1 \
-ins_length2 2300 # Expected insert size for library 2 \
-ins_length3 3400 # Expected insert size for library 3 \
-exp_cov auto # velvet will estimate the expected coverage \
-cov_cutoff auto # velvet will set a coverage cutoff \;

```
Let's explain these options.. __don't run this code__.
```
velveth # Call the program velveth \
assembly # output to a directory called assembly \
31 # Use a k-mer size of 31 \
-shortPaired -fastq -separate # Library 1 has these characteristics \
trimmed/PE310_L.fastq.trimmed.gz trimmed/PE310_R.fastq.trimmed.gz # Left and right reads for library 1 \
-shortPaired2 -fastq -separate # Library 2 has these characteristics \
trimmed/MP2000_L.fastq.trimmed.gz trimmed/MP2000_R.fastq.trimmed.gz # Left and right reads for library 2 \
-shortPaired3 -fastq -separate # Library 3 has these characteristics \
trimmed/MP5000_L.fastq.trimmed.gz trimmed/MP5000_R.fastq.trimmed.gz # Left and right reads for library 3 ;

velvetg # Call the program velvetg \
assembly #  velvetg expects the output of velveth to be in this directory \
-ins_length 319 # Expected insert size for library 1 \
-ins_length2 2300 # Expected insert size for library 2 \
-ins_length3 3400 # Expected insert size for library 3 \
-exp_cov auto # velvet will estimate the expected coverage \
-cov_cutoff auto # velvet will set a coverage cutoff \;
```
Let's examine the outputs. 
```
ls assembly
```
```
contigs.fa  Graph2  LastGraph  Log  PreGraph  Roadmaps  Sequences  stats.txt```
```
`contigs.fa` is your new assembly. To get some basic statistics on the assembly, enter:
```
cat assembly/Log
```
These reads are derived from a ~700,000bp assembled contig. 
-Have we successfully reassembled it, or partially reassembled? `34 nodes`
-What is the size of the largest contig? `max 387863`
-What is the n50 statistic for this assembly, and why is the n50 statistic a bit silly for this assembly?

---
OPTIONAL: How to include long-read data in an ABySS assembly

Abyss is installed, and running
```
abyss-pe
```
or, more usefully
```
man abyss-pe
```
..allows us to read the manual.

abyss-pe is run in the following way:

```
# abyss-pe k=64 name=vpirina lib='pe1' pe1='L.fastq R.fastq' 
```
We can see abyss-pe allows us to specify the `long` library type as well as `pe` and `mp`. 