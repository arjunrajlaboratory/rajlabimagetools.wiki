

This directory has has 5 python files in it for probe design.

design.py
fasta.py
thermo.py

These three files are libraries that will be drawn on for the SNP design. The other two files: makeProbesFromFasta.py and makeProbesfromSeq.py are the actually scripts that you need to modify and run in order to perform the SNP design. In order to modify these scripts, you will need a python editor of choice. When designing SNP probes you will run either makeProbesFromFasta.py or makeProbesfromSeq.py. 

Designing using makeProbesFromFasta.py 

In general, I recommend makeProbesFromFasta.py, as this has a bit nicer booking and runs off a fasta file for your gene of choice as well as a SNPList file, whose format is seen in the example SNPList_mEvc.txt file shown in the accompanying directory. The SNPList file contains 5 columns and each row represents a single SNP to design against. The first column is the gene name (should be the same name as in the gene’s corresponding fasta file), the second column shows the WILDTYPE allele, the third column shows the MUTANT allele, the fourth column shows the genomic coordinate (MAKE SURE YOUR FASTA FILE and YOUR SNP’s GENOMIC COORDINATES ARE THE SAME BUILD). SNP_ID is a table that you make to identify each SNP in your probe (we recommend something like geneName_SNP1, geneName_SNP2, etc…)

Open makeProbesFromFasta.py, under the section titled Input Files, make sure you put the names of the SNPLIST and the name of your desired output file. (Note the SNPLIST and corresponding fasta files need to be in this directory).

You can then run the design by navigating to this directory using the terminal and using the command: python makeProbesFromFasta.py.  As a note, some SNPs may throw an error where the sequence index is about of bounds. This is likely because the SNP lies too close to an intron-exon junction for a proper probe design. We usually just don’t try to design against these SNPs, so you can delete that row from your SNPLIST table. If you really are set on that SNP for a specific biological question, you will have to try a non-standard design that this code does not support. 


Designing using makeProbesFromSeq.py 

If you do not have multiple SNPs and Fasta files, and instead have a 60 bp or so sequence that contains a SNP, you may find makeProbesFreSeq.py to be easier to use for your design needs. Here, instead of inputting the location of the SNPLIST File, you just input the actual WT and MUT sequences that contain the SNP of interest.