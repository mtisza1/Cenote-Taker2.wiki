Welcome to the Cenote-Taker2 wiki!

With any suggestions to improve Cenote-Taker2 or if you believe you have verifiable viral contigs that the pipeline is not detecting, please email me at michael.tisza@gmail.com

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

`python run_cenote-taker2.0.1.py --contigs testcontigs_DNA_ct2.fasta --run_title test_DNA_ct --template_file template_180508.sbt --prune_prophage True --mem 32 --cpu 32 --filter_out_plasmids False --enforce_start_codon False --handle_contigs_without_hallmark sketch_all --known_strains blast_knowns --blastn_db /fdb/blastdb/nt`

Note: this command cannot be copy/pasted into your terminal. You must specify the correct path to your Cenote-Taker2 directory and script and to your template file. Further the "--known_strains blast_knowns --blastn_db /fdb/blastdb/nt" arguments specify a locally kept GenBank nt BLAST database. You have to maintain a local copy of this database or perhaps a GenBank virus database to determine if any of your viruses are known viruses.

## RNA virus test contigs: testcontigs_RNA_ct2.fasta
This file contains two contigs. Here's what they are and what to expect from Cenote-Taker2:

testcontig6 = a linear sequence from a known human astrovirus. Should find genome map in the main sequin_directory/
testcontig7 = a linear sequence from a novel levivirus. Should find genome map in the main sequin_directory/

What the output genome maps should look like:

![](https://github.com/mtisza1/Cenote-Taker2/blob/master/cenote_RNA_test_contigs1.png)

Command that I ran:

`python run_cenote-taker2.0.1.py --contigs testcontigs_RNA_ct2.fasta --run_title test_RNA_ct --template_file template_180508.sbt --prune_prophage False --mem 32 --cpu 32 --filter_out_plasmids False --enforce_start_codon False --handle_contigs_without_hallmark sketch_all --known_strains blast_knowns --blastn_db /fdb/blastdb/nt --virus_domain_db rna_virus`

Note: this command cannot be copy/pasted into your terminal. You must specify the correct path to your Cenote-Taker2 directory and script and to your template file. Further the "--known_strains blast_knowns --blastn_db /fdb/blastdb/nt" arguments specify a locally kept GenBank nt BLAST database. You have to maintain a local copy of this database or perhaps a GenBank virus database to determine if any of your viruses are known viruses.
