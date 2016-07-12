We are using data from the assembly of _Venturia_ _pirina_, a fungal pathogen of Pear.

![Apple scab](https://github.com/Bioinformatics-Institute/genomics_Winter_bootcamp/blob/master/pics/scab.jpeg)

The assembly was done by me and Dr. Kim Plummer at La Trobe University.

# What type of sequencing data are we using?

The data is all from the Illumina platform, although we will highlight how you would use PacBio or other long reads in this process. There are three separate datasets, from three different rounds of sequencing. 

FASTQ files are text files that represent each sequence in the following format:

```
@SEQ_ID
GATTTGGGGTTCAAAGCAGTATCGATCAAATAGTAAATCCATTTGTTCAACTCACAGTTT
+
!''*((((***+))%%%++)(%%%%).1***-+*''))**55CCF>>>>>>CCCCCCC65``` 

```

See the [Wikipedia page](https://en.wikipedia.org/wiki/FASTQ_format) for more details.* 

The three sets of sequencing data are:

1. Paired-end reads of 75bp in length (representing the vast majority of the reads)

This is the typical type of DNA sequencing library on an Illumina platform. The output is two FASTQ files, representing the left and right reads of a paired-end read, in the following orientation:

__----read1--->__ Insert (~300bp in size) __<----read2-----__

2. Mate-paired reads (~2000 bp insert) of 50bp in length

This is an atypical type of DNA sequencing library on an Illumina platform, used primarily for genome assemblies. The two reads are separated by an insert of much larger size (in this case 2000bp). This insert is actually removed before sequencing during circularisation, and a smaller DNA fragment is sequenced. The outcome is that the reads end up in a different orientation:

__<----read1---__ Insert (~2000bp in size) __----read2----->__

__However, these reads have been reverse-complemented such that their orientation matches normal paired-end reads, because downstream programs expect this.__

3. Mate-paired reads (~5000 bp insert) of 50bp in length

Again,  an atypical type of DNA sequencing library on an Illumina platform, used primarily for genome assemblies.  The output is two FASTQ files, representing the left and right reads of a paired-end read, in the following orientation:

__<----read1---__ Insert (~5000bp in size) __----read2----->__


These files are contained in `/user/genomics_WBC repository/raw`. 
```
MP2000_L.fastq.gz  MP5000_L.fastq.gz  PE310_L.fastq.gz
MP2000_R.fastq.gz  MP5000_R.fastq.gz  PE310_R.fastq.gz
```

---
# Optional: Examining the data

When this data was sequenced, we took the reads and mapped them back to the genome, to observe how many paired-end and mate-pair reads were mapping the expected distance apart.
For the paired-end reads, everything was OK.

![Apple scab](https://github.com/Bioinformatics-Institute/genomics_Winter_bootcamp/blob/master/pics/PE310.png)

We can see that most reads are mapping approx 300bp apart, although there is a distribution. No problem.

However for the mate-paired libraries, we would expect most reads to map approximately 2000 and 5000 bp apart (respectively).
This is not what we saw:

![Apple scab](https://github.com/Bioinformatics-Institute/genomics_Winter_bootcamp/blob/master/pics/MP2000.png)

The 2000bp MP library does have many reads that are OK, but many that are not.

![Apple scab](https://github.com/Bioinformatics-Institute/genomics_Winter_bootcamp/blob/master/pics/MP5000.png)

The 5000bp MP library has almost no reads mapping at 5000bp apart, a few mapping at approx 3400bp apart, but most reads are mapping as singletons or acting like paired-end reads.

Conclusion: These libraries, although usable, were not well made!

---
Optional: How was the test data prepared from the larger raw data?

We can't actually assemble a eukaryotic genome in this workshop.. it would be too big. So, the following script, __which you should not run__, shows how the test data was prepared.

In short, we are actually assembling just one large contig of the assembled _V.pirina_ genome.
1. The original raw reads were mapped to just this one contig
2. Reads that were not paired or not the primary alignment were excluded
3. Paired reads were written out of the mapping file into FASTQ files

```
## This script uses the raw data that was used to generate the Vp genome, maps to a subset of the genome (a large 600kb contig) and obtains reads that were properly paired and the primary mapping as left and right read FASTQ files.


# Map Paired-end 310bp insert library
bowtie2  -x Vp_subgenome -p 8 --no-unal --fr -1 ~/Dropbox/PhD/raw_vp_sequence/s_1_1_sequence.fastq.gz -2 ~/Dropbox/PhD/raw_vp_sequence/s_1_2_sequence.fastq.gz  > PE310.sam;

#Convert sam to bam
samtools view -b PE310.sam > PE310.bam;
rm PE310.sam;

# Map mate-paired 2000bp insert library (actually closer to 2300bp as graphics from PhD show); reads have been reverse-complemented
bowtie2  -x Vp_subgenome -p 8 --no-unal --fr -I 1700 -X 2700 -1 MP2000_L.fastq -2 MP2000_R.fastq  > MP2000.sam;

#Convert sam to bam
samtools view -b MP2000.sam > MP2000.bam;
rm MP2000.sam;

# Map mate-paired 5000bp insert library (actually closer to 3400bp as graphics from PhD show); reads have been reverse-complemented
bowtie2  -x Vp_subgenome -p 8 --no-unal --fr -I 3000 -X 3800 -1 MP5000_L.fastq -2 MP5000_R.fastq  > MP5000.sam;

#Convert sam to bam
#samtools view -b MP5000.sam > MP5000.bam;
#rm MP5000.sam;

for var in PE310 MP2000 MP5000; do

bamtools filter -in ${var}.bam -isPrimaryAlignment true -isMapped true -isFirstMate true -isProperPair true | bamtools convert -in - -format fastq > ${var}_L.fastq;

bamtools filter -in ${var}.bam -isPrimaryAlignment true -isMapped true -isSecondMate true -isProperPair true| bamtools convert -in - -format fastq > ${var}_R.fastq;
done
```


