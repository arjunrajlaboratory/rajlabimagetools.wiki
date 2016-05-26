# Overview

SNP-FISH Probes are designed to maximize the discriminatory power between two single nucleotide differences. For a given SNP target, however, the location and the flanking nucleotides are fixed, leaving relatively few design parameters that can be varied. The two parameters that the subsequent scripts optimizes are the oligonucleotide probe length and mask probe length. By calculating binding strength based on the the free energy of base sequences, the following code tries to ensure the maximal theoretical discriminatory power between the two SNPs. For all designs, the SNP will reside on the 5th base position from the 5' end of the designed oligonucleotide.


This design software makes the following assumptions:
1) SNPs located sufficiently far from intron-exon junctions such that oligonucleotide probe will not cross it. (typically > 30 bases)
2) There is only 1 single nucleotide difference over the ~ 30 bases that the probe covers.

If either of these assumptions fail, then the code will not work properly. If these assumptions fail and you are set designing probes for that SNP, you can always manually design probes by taking an ~ 30 base pair region including the SNP(s). We think that optimizing these thermodynamic parameters matters, but the truth is that every probe will require empirical validation and a manual design may work as well or better than the automated design. 


# Design Code Libraries

The SNP-FISH Probe Design directory has has 6 python files in it for probe design. We will discuss them now. 


design.py
fasta.py
thermo.py
seq.py

These four files are libraries that will be drawn on for the SNP design. In the repository, you will also see versions of these files ending in .pyc. These are already python compiled versions and you can just ignore these. 


# Inputting the Design- makeProbesfromFasta

The other two files: makeProbesFromFasta.py and makeProbesfromSeq.py are actually the scripts that you need to modify and run in order to perform the SNP design. In this example repository, the design will be for the mouse gene Evc. 

In order to modify these scripts, you will need a python editor of your choice. If you are a mac user, TextWrangler works well. For the example shown below, we will be going through design using a mac.

When designing SNP probes you will run either makeProbesFromFasta.py or makeProbesfromSeq.py. **Python note: These scripts were written under Python 2.7*. There may be compatibility issues if you run them using Python 3. 

For most design scenarios, I recommend makeProbesFromFasta.py, as the documentation is more thorough looking and it runs off a fasta file for your gene of choice as well as a SNPList file, whose format is seen in the example SNPList_mEvc.txt file shown in the accompanying directory. To export FASTA files correctly, make sure you follow the Raj lab standards for exporting FASTA files from the UCSC genome browser for probe design. 

![SNPList .jpg](https://bitbucket.org/repo/gRe7Bo/images/661756292-SNPList%20.jpg)



The SNPList file contains 5 columns and each row represents a single SNP to design against. The first column is the gene name (should be the same name as in the gene’s corresponding fasta file), the second column shows the WILD TYPE allele, the third column shows the MUTANT allele, the fourth column shows the genomic coordinate. You will want to make sure that your FASTA file and your SNP's genomic coordinates are the same build. SNP_ID is an identifier. that you make to identify each SNP in your probe (we recommend something like geneName_SNP1, geneName_SNP2, etc…)

Open makeProbesFromFasta.py, under the section titled Input Files, make sure you put the names of the SNPLIST and the name of your desired output file. (Note the SNPLIST and corresponding fasta files need to be in this directory).

![makeProbesExample_screen.jpg](https://bitbucket.org/repo/gRe7Bo/images/2507782474-makeProbesExample_screen.jpg)

You can then run the design by navigating to this directory using the terminal and using the command: 


```
#!python

python makeProbesFromFasta.py
```


This should output a series of thermodynamic parameters in the terminal window for each SNP-Mask pair that is designed, looking something like:


```
#!bash

mEvc-WT-mEvc_SNP1
Target RNA: TCAGCCTGAATAAAGAGTTCTACTCCAGG
Probe: ctggagtagaactctttattcaggctg; 27bp
Mask: cagcctgaataaagagttctac; 22bp
Toehold ctgga -3.44 kcal/mol
delta delta G = -7.37 kcal/mol
delta G RNA/DNA = -29.05 kcal/mol
```

If you would like to save these parameters, feel free to pipe the output to a textfile with a name of your choosing. As a note, some SNPs may throw an error where the sequence index is about of bounds. This is likely because the SNP lies too close to an intron-exon junction for a proper probe design. We usually just don’t try to design against these SNPs, so you can delete that row from your SNPLIST table. If you really are set on that SNP for a specific biological question, you will have to try a non-standard design that this code does not support.

The output file should look like the example shown below, with every row corresponding to a SNP probe and a mask probe. Each SNP probe will be replicated in triplicate as it will have three possible mask lengths associated with it. We recommend order two (one of which is the middle length mask) as a starting point for the design.

![SNPOUT_sample.jpg](https://bitbucket.org/repo/gRe7Bo/images/3880974746-SNPOUT_sample.jpg)


# Designing using makeProbesFromSeq.py 

If you do not have multiple SNPs and Fasta files, and instead have a 60 bp or so sequence that contains a SNP, you may find makeProbesFromSeq.py to be easier to use for your design needs. Here, instead of inputting the location of the SNPLIST File, you just input the actual WT and MUT sequences that contain the SNP of interest. This is highlighted in the sample image below.

![makeProbesSeq_exampleT.jpg](https://bitbucket.org/repo/gRe7Bo/images/1070471803-makeProbesSeq_exampleT.jpg)


Once you have properly edited the makeProbesFromSeq.py file, run it by navigating to its directory using the terminal and running the command:

```
#!python

python makeProbesFromSeq.py
```


The output will be the same format as with makeProbesFromFasta.py