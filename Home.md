Welcome to the Cenote-Taker2 wiki!

With any suggestions to improve Cenote-Taker2 or if you believe you have verifiable viral contigs that the pipeline is not detecting, please email me at michael.tisza@gmail.com

# Installation notes

Hopefully, the instructions provided in the repo readme provide enough guidance on installing Cenote-Taker2 on your linux HPC or cloud. I always suggest saving a log file of the install to check for errors that you may not notice until trying to run Cenote-Taker2 later.

# Running the provided test datasets

There are two test datasets provided in the repo. One contains contigs from DNA viruses, the other contains contigs from RNA viruses.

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

# Visualizing genome maps

The .gbf files produced by successful runs can be opened with any genome/plasmid viewer. Free softwares include Ugene and SnapGene Viewer. Paid softwares include Geneious, MacVector, and SnapGene. Others probably exist. Note that changes to .gbf files will not be reflected on the .sqn files that are submittable to GenBank.

# The virus discovery module

## How does it work?
For each provided contigs, ORFs are translated and compared to a Hidden Markov Model database of viral hallmark genes using hmmscan.
### What's a Hidden Markov Model database?
In this case, multiple sequence alignments of related amino acid sequences are prepared. Then a probabilistic model of the position and likelihood of conserved amino acid residues is created using [hmmer](https://github.com/EddyRivasLab/hmmer) (i.e. a Hidden Markov Model). Many models go into a database.
### What's a viral hallmark gene?
I define this as a gene only found in some viruses but never in non-viral sequences. I also ONLY consider genes with known function. The classic example of this is a virus capsid gene.
### Where did I get the hallmark gene sequences?
I considered all available virus proteins from GenBank. I also considered protein sequences from a variety of assembled DNA viromes. Pairwise alignment of sequences was conducted using EFI-EST. Clusters of related sequences were clustered with the MCL add-on in Cytoscape. Clusters were extracted, multiple sequence alignments (MSAs) were prepared with MAFFT. MSAs were used as queries for HHsearch. Best hits with probability > 85% were used to name HMMs, which were then prepared with hmmer. HMMs identified as viral replication, packaging or virion proteins were kept. HMMs were tested for specificity to to viral proteins by querying known NON-VIRAL proteins with a permissive E value. HMMs with hits to non-viral proteins were removed. HMMs with coil-coil and Ig-like domains were also removed as these can generate non-specific hits. Some viral HMMs from CDD and Pfam were also used.

### Other discovery notes
Plasmids and conjugative transposons can swap genes with viruses, most notably dsDNA phage. I've taken steps to identify these in the pipeline.


# Use case suggestions

## With Discovery
Suppose you have some contigs from a metagenome, virome, or some other sample, and you want to know which contigs are viral and you want to annotate these contigs.

For contigs from DNA sequencing use "--virus_domain_db standard"

For contigs from RNA virome sequencing (assuming you only want the RNA viruses) use "--virus_domain_db rna_virus"

for contigs from mixed DNA and RNA sequencing (or transcriptome) use "--virus_domain_db standard" as this database contains all models from DNA and RNA datasets


### Speed considerations

The adding more CPUs should improve the speed of processing datasets. 
The best way to increase the speed for users mainly interested in virus discovery is to turn off HHsuite via "--hhsuite_tool none". I would recommend doing this by default if you want to run many large datasets as quickly as possible.


### Minimum length considerations

This is really up to the user. Typically, assemblers generate lots of small contigs and few long contigs. Changing minimum consideration from 5000 nt to 1000 nt may increase the total amount of sequence to be analyzed by several fold. Changing '--minimum_length_linear' has the greatest effect as most sequences are not circular. Therefore, the decision is really just one of how many resources do you have to throw at the dataset, how long are you willing to wait, and how important are small contigs to you?

Hard limits are 1000 nt for detection of circularity and 4000nt for detection of ITRs. Smaller contigs will still be considered as 'linear' contigs if you have lower minimum settings for '--minimum_length_linear'.

### Sequences from samples enriched for viruses
There are many methods for enriching for viral nucleic acid, most of which involve enriching physical viral particles. Checking your purity with [ViromeQC](https://github.com/SegataLab/viromeqc) or other bioinformatic tools could inform which discovery thresholds are trustworthy.

Minimum hallmark genes for circular/ITR sequences (--circ_minimum_hallmark_genes):

Circularity itself is a feature common to some viral families (but also to plasmids) that can clue you in to the nature of the element at hand (same goes for inverted terminal repeats, i.e. ITRs). Because some viruses are so divergent or independently derived from known viruses ([example](https://www.ncbi.nlm.nih.gov/pubmed/32014111)), analyzing all circular sequences in a virus enriched set can be fruitful. To do this, set "--circ_minimum_hallmark_genes 0". Inevitably, some "circles" without hallmark genes will be false positives, so be vigilant. Otherwise, set this to "--circ_minimum_hallmark_genes 1".

Minimum hallmark genes for linear sequences (--lin_minimum_hallmark_genes):

For enriched datasets, I'd set this at "--lin_minimum_hallmark_genes 1". Most viral contigs in your dataset will  represent incomplete genome fragments. Further, large DNA viruses have long "accessory regions" that don't contain any genes I'd consider to be "hallmarks". These accessory regions will be missed, unfortunately. However, even in samples that appear to be highly enriched for virus particles, there will be non-viral elements. The nature of these elements is yet-to-be-determined, but could include [PICIs](https://www.ncbi.nlm.nih.gov/pubmed/26958912).



### Sequences from unenriched (WGS) samples or bacterial genomes

Such datasets have a lot more 'noise' than 'signal', and using a little more caution might be beneficial. 
First of all, I would always use '--prune_prophage True' with these samples (Especially bacterial genomes!). My experience suggests that around half of long viral contigs from unenriched WGS metagenome datasets are flanked by bacterial chromosome sequences on at least one side. 
If your data contain linear large eukaryotic DNA viruses and you've elected to prune prophages, these sequences may have gotten over-chopped or over-pruned. Check the .pdf generated by the pruning script. You can rerun these specific contigs with '--prune_prophage False' to recover the entire contig.

I'd suggest using **'--virus_domain_db virion'** for unenriched datasets/bacterial genomes, as replication genes can occasionally be exchanged with other mobile genetic elements, and a small false-positive rate might be observed.

Minimum hallmark genes for circular/ITR sequences (--circ_minimum_hallmark_genes):

I'd suggest using **'--circ_minimum_hallmark_genes 1'**

Minimum hallmark genes for linear sequences (--lin_minimum_hallmark_genes):

I'd suggest using **'--lin_minimum_hallmark_genes 2'**, but 1 could be used.


## Without Discovery
Suppose you've used some other method to infer which of your contigs are viral. We can skip the discovery step and just do annotation. Arguments to use:

'--circ_minimum_hallmark_genes 0 --lin_minimum_hallmark_genes 0 --minimum_length_linear 1 --prune_prophage False'  
Note: other arguments are up to the user, but each should be considered.


### Note on detecting circularity

Detection of circularity in contigs assembled from Illumina data relies on the fact that most assemblers (e.g. SPAdes, MEGAhit, IDBA_UD) will append direct terminal repeat sequences (equal in length to the largest k-mer used in assembly) to the ends of a contig. Some assemblers will not do this (e.g. CLC Bio), and circularity cannot be determined. Bear in mind that circularity cannot be distinguished from presence of direct repeats on a linear DNA molecule if the repeat sequences is greater in length than the largest k-mer used for assembly.

SPAdes with "Vanilla" settings will occasionally concatenate two ssDNA viral genomes that share a highly conserved hairpin region. Using the '--meta' and '--plasmid' SPAdes options seem to eliminate this problem. 


### Note on segmented viruses

Cenote-Taker2 does not try to bin separate segments of segmented viruses. I understand people might look for contigs with identical terminal sequences to group segments. I don't know how to prepare GenBank files for this type of sequence.

### Notes on prophage pruning

The basic premise for this module is that it quickly annotates each gene on a contig, scores each position based on the annotation (+10 for common virus genes, +5 for hypothetical genes, -3 for common chromosomal genes, 0 for intergenic), and marks the location of virus hallmark genes. Then, sliding 5kb windows are scored and smoothed. Positive "chunks" of windows with the user-determined minimum number of virus hallmark genes get kept as viral sequences. Everything else is discarded. 

Unofficially, I've tested the prophage pruning module on most of the caudoviruses in RefSeq. These should NOT be cut or trimmed by the module, as they contain purely viral sequence. Encouragingly, ~97% of these genomes remain intact, whereas the other ~3% get cut or trimmed in regions where they've picked up genes from bacterial chromosomes that are not commonly found in other caudoviruses.

Error can occur the other way as well, when flanking chromosomal regions don't get fully trimmed. I've seen this occasionally when the virus is integrated adjacent to 'hypothetical' genes or genes that are common in both chromosomal and viral sequences (e.g. some topoisomerases). Ideas on 'rules' I could implement to improve the accuracy of the prophage pruning are most welcome. For example, I'm unaware of how I could accurately identify 'Att' sites. Relatedly, integrase genes are often found near one extreme of an integrated virus's genome. However, there are sometimes genes between the integrase and the integration site, so a hard-and-fast rule seems inappropriate.

## Notes on virus taxonomy
Virus taxonomy is extremely challenging, particularly for divergent viruses. Cenote-Taker2 looks at annotations to find the "best" gene to make a taxonomy call (e.g. RdRp for RNA viruses, terminase or portal for tailed phage). The amino acid sequence of said gene is compared to a database of amino acids from taxonomically defined viruses (mostly RefSeq). This is mostly correct, but finer resolution can be obtained using other, lower throughput methods. [VContact2](https://bitbucket.org/MAVERICLab/vcontact2/src/master/) is typically insightful for bacteriophage (this tool is also available with GUI on CyVerse). 

# Change log
CHANGE LOG - March 19, 2020

Created 'patch1_2.0.1' branch, made changes, then merged back to master
Fixed path to BLASTN database. Improved BLASTN results reporting in .gbf as well as table output. Even close matches to entry in BLASTN database will be annotated with same modules as divergent contigs.
Fixed a bug where contigs with all ORFs being annotated with custom viral HMMs were misformatted.
Fixed some minor things with taxonomy calls. This includes attempts to identify conjugative transposons that have similar replication modules to dsDNA phage. If no virion/packaging genes are present but at least one conjugative transposon-associated gene is present, contig is labeled as conjugative transposon.
Added a wiki with some but not all relvant info on pipeline.
Reformatted README with new schematic and updated info.
Added DNA test contigs and RNA test contigs.

CHANGE LOG - April 21, 2020

Created 'patch4_2.0.1' branch, made changes, then merged back to master.
Fixed formatting bug that cut off certain RPSBLAST result descriptions.
Modified all RPSBLAST searches to '-seg yes' which filters out low-complexity hits
Added ~600 pVOG HMMs from [here](http://dmk-brain.ecn.uiowa.edu/pVOGs/), mostly to bolster viral hallmarks of bacteriophage.
Added [Quenyavirus](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6966834/) RDRP model to rna_virus HMM database and some manually-trimmed helicase domains from small DNA viruses.
Added the ORF calling info (PHANOTATE or Prodigal) to the summary .tsv file.

CHANGE LOG - May 7, 2020

Made minor adjustments to the prophage pruning module to allow pruning annotation of up to 99 prophage from a single parent contig. Added coordinates to pruned prophage .fasta header corresponding with parent contig.

CHANGE LOG - September 15, 2020

Made fairly major edits of the virus hallmark gene HMM database. One change was that models that contained a polyprotein or fusion protein were trimmed down to only contain the hallmark gene domain (e.g. models with major capsid protein fused with capsid maturation protease were trimmed to only have the major capsid protein domain). This effected many RNA virus models and some dsDNA models. Also, genes from GenBank identified by VirFam as phage virion genes but missed by the old Cenote-Taker2 HMMs were identified (Thanks, Igor Tolstoy), and used to generate new HMMs. A small number of models were removed due to non-specific hits.

Also, RPS-BLAST was parallelized more efficiently in the module for linear virus contig annotation.

CHANGE LOG - October 2, 2020

An option "virion" for the "--virus_domain_db" argument was added. With this option, only hallmark genes encoding virion structural (e.g. capsid) genes, packaging genes, and virion maturation genes will be used in the hallmark count (in regards to "--lin_minimum_hallmark_genes" and "--circ_minimum_hallmark_genes").
A bug where Cenote-Taker wasn't finding read coverage information for linear contigs was fixed.
Several changes were made that don't effect the output of the program, but the fixes prevent "ugly" bash errors from being spit out to the terminal.
Edits tested on 'Patch7_2.0.1' branch.