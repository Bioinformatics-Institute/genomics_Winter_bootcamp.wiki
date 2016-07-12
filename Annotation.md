```
## Script to annotate our new genome with gene predictions
## Using the gene prediction program augustus
mkdir -p annotation;

augustus # Call the augustus program\
--strand=both # Predict genes on both strands \
--genemodel=complete # Predict only genes with a start and stop codon \
--alternatives-from-sampling=true # Predict alternative isoforms based on probabilistic sampling \
--noInFrameStop=true # Do not predict genes with in-frame stop codons that span introns \
--stopCodonExcludedFromCDS=false # Do not exclude the stop codon from the CDS sequence: This is required to produce valid gff files \
--gff3=true # Output in gff3 format \
--cds=true --codingseq=true --protein=true # Also output cds, codingseq and protein \
--species=chaetomium_globosum # Use parameter files from this species (which are contained within the Augustus install) \
assembly/contigs.fa # Predict on this fasta file \
> annotation/Vp_augustus.gff3 # Output to this file \
```