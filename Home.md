Welcome to the Cenote-Taker2 wiki!

With any suggestions to improve Cenote-Taker2 or if you believe you have verifiable viral contigs that the pipeline is not detecting, please email me at michael.tisza@gmail.com

# Installation notes

Hopefully, the instructions provided in the repo readme provide enough guidance on installing Cenote-Taker2 on your linux HPC or cloud. I always suggest saving a log file of the install to check for errors that you may not notice until trying to run Cenote-Taker2 later.

# Running the provided test datasets

There are two provided test datasets. One contains contigs from DNA viruses, the other contains contigs from RNA viruses.

## DNA virus test contigs: testcontigs_DNA_ct2.fasta
This file contains five contigs. Here's what they are and what to expect from Cenote-Taker2:
testcontig1 = a circular sequence of a novel microvirus quite divergent from current GenBank entries. Should find genome map in the main sequin_directory/

testcontig2 = a circular sequence of a known circovirus (porcine circovirus 1). Should find genome map in the main sequin_directory/

testcontig3 = a linear fragment of a novel phycodnavirus quite divergent from current GenBank entries. Should find genome map in no_end_contigs_with_viral_domain/sequin_directory/

testcontig4 = a linear fragment of a known crAss-like phage containing several viral hallmark genes. Should find genome map in no_end_contigs_with_viral_domain/sequin_directory/

test_contig5 = a linear fragment of a known crAss-like phage with only "accessory" or non-hallmark genes. Should find genome map in non_viral_domain_contig_sketches/sequin_directory/


What the output genome maps should look like:

![](https://github.com/mtisza1/Cenote-Taker2/blob/master/cenote_DNA_test_contigs1.png)

Command that I ran:

```
python run_cenote-taker2.0.1.py --contigs testcontigs_DNA_ct2.fasta --run_title test_DNA_ct --template_file template_180508.sbt --prune_prophage True --mem 32 --cpu 32 --filter_out_plasmids False --enforce_start_codon False --handle_contigs_without_hallmark sketch_all --known_strains blast_knowns --blastn_db /fdb/blastdb/nt
```

Note: this command cannot be copy/pasted into your terminal. You must specify the correct path to your Cenote-Taker2 directory and script and to your template file. Further the "--known_strains blast_knowns --blastn_db /fdb/blastdb/nt" arguments specify a locally kept GenBank nt BLAST database. You have to maintain a local copy of this database or perhaps a GenBank virus database to determine if any of your viruses are known viruses.

## RNA virus test contigs: testcontigs_RNA_ct2.fasta
This file contains two contigs. Here's what they are and what to expect from Cenote-Taker2:

testcontig6 = a linear sequence from a known human astrovirus. Should find genome map in the main sequin_directory/

testcontig7 = a linear sequence from a novel levivirus. Should find genome map in the main sequin_directory/

What the output genome maps should look like:

![](https://github.com/mtisza1/Cenote-Taker2/blob/master/cenote_RNA_test_contigs1.png)

Command that I ran:

```
python run_cenote-taker2.0.1.py --contigs testcontigs_RNA_ct2.fasta --run_title test_RNA_ct --template_file template_180508.sbt --prune_prophage False --mem 32 --cpu 32 --filter_out_plasmids False --enforce_start_codon False --handle_contigs_without_hallmark sketch_all --known_strains blast_knowns --blastn_db /fdb/blastdb/nt --virus_domain_db rna_virus
```

Note: this command cannot be copy/pasted into your terminal. You must specify the correct path to your Cenote-Taker2 directory and script and to your template file. Further the "--known_strains blast_knowns --blastn_db /fdb/blastdb/nt" arguments specify a locally kept GenBank nt BLAST database. You have to maintain a local copy of this database or perhaps a GenBank virus database to determine if any of your viruses are known viruses.

# The virus discovery module

## How does it work?
For each provided contigs, ORFs are translated and compared to a Hidden Markov Model database of viral hallmark genes using hmmscan.
### What's a Hidden Markov Model database?
In this case, multiple sequence alignments of related amino acid sequences are prepared. Then a probabilistic model of the order and frequency of conserved amino acid residues is created using [hmmer](https://github.com/EddyRivasLab/hmmer) (i.e. a Hidden Markov Model). Many models go into a database.
### What's a viral hallmark gene?
I define this as a gene only found in some viruses but never in non-viral sequences. I also ONLY consider genes with known function. The classic example of this is a virus capsid gene.

### Other discovery notes
Plasmids and conjugative transposons can swap genes with viruses, most notably dsDNA phage. I've taken steps to identify these in the pipeline.


# Use case suggestions

## With Discovery
Suppose you have some contigs from a metagenome, virome, or some other sample, and you want to know which contigs are viral and you want to annotate these contigs.

### Sequences from samples enriched for viruses
There are many methods for enriching for viral nucleic acid, most of which involve enriching physical viral particles. Checking your purity with [ViromeQC](https://github.com/SegataLab/viromeqc) or other bioinformatic tools could inform which discovery thresholds are trustworthy.

Minimum hallmark genes for circular/ITR sequences (--circ_minimum_hallmark_genes):

Circularity itself is a feature common to some viral families (but also to plasmids) that can clue you in to the nature of the element at hand (same goes for inverted terminal repeats, i.e. ITRs). Because some viruses are so divergent or independently derived from known viruses ([example](https://www.ncbi.nlm.nih.gov/pubmed/32014111)), analyzing all circular sequences in a virus enriched set can be fruitful. To do this, set "--circ_minimum_hallmark_genes 0". Inevitably, some "circles" without hallmark genes will be false positives, so be vigilant. Otherwise, set this to "--circ_minimum_hallmark_genes 1".

Minimum hallmark genes for linear sequences (--lin_minimum_hallmark_genes):

For enriched datasets, I'd set this at "--lin_minimum_hallmark_genes 1". Most viral contigs in your dataset will  represent incomplete genome fragments. Further, large DNA viruses have long "accessory regions" that don't contain any genes I'd consider to be "hallmarks". These accessory regions will be missed, unfortunately. However, even in samples that appear to be highly enriched for virus particles, there will be non-viral elements. The nature of these elements is yet-to-be-determined, but could include [PICIs](https://www.ncbi.nlm.nih.gov/pubmed/26958912).

For contigs from DNA sequencing use "--virus_domain_db standard"

For contigs from RNA sequencing use "--virus_domain_db rna_virus"

for contigs from mixed DNA and RNA sequencing use "--virus_domain_db standard"  

Note: the 'standard' database contains some RdRp and RNA capsid gene HMMs but not all due to some non-specificity of these models (to retroelements). Therefore 'rna_virus' database is somewhat more sensitive for RNA viruses. It is also useful in that it will not report DNA virus hallmark gene transcripts that may have been sequenced. for mixed sequences, one could do a run with the 'standard' database and then take the "nonviral" contigs and do a run with the 'rna_virus' database to be sure they've picked out everything.



## Without Discovery
Suppose you've used some other method to infer which of your contigs are viral. We can skip this step and just do annotation.

### Note on detecting circularity

### Note on segmented viruses