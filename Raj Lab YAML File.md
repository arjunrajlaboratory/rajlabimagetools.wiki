# What is YAML?

[YAML](https://en.wikipedia.org/wiki/YAML) stands for YAML is a markup language, in the typical recursive naming fashion. Essentially, it is a way of structuring text files in a standard way, so that an object structure is readily readable by most programming languages (including R, MATLAB, and Python) when using a YAML interpreter. When importing yaml files, the data in that file will automatically be put into a struct or list with a predefined structure that can then be used for querying or analysis. The advantage of YAML is that it is simultaneously easily human readable (which many markup languages are not) and machine readable, making it ideal for the sort of documentation that we do for our imaging experiments. 


# How to use YAML with Raj lab analysis? 

In our case, it serves as a really useful way to document experimental information so that it can be later used and manipulated programmatically in downstream analysis. For every experimental folder that contains positions (ie alexa001.tiff, alexa002.tiff... etc), you will want an associated readMe.yaml file in that directory. This readMe file, like a typical readMe file, should describe what is in that experiment and be named appropriately. The only difference between a regular readMe file and the readMe.yaml file is the structure. For the typical Raj lab mac user, TextWrangler is recommended for editing YAML files. 

Though it may seem somewhat annoying at first, YAML files will let you leverage significant functionality that is built in to the image processing toolkit. It can let you use generic analysis scripts as they can reference experimental names/conditions by the information contained within the YAML file instead of hard coding it into the analysis script. Most importantly, for SNP-FISH users, there is a simple package that will automate SNP-FISH analysis in R that requires YAML files in order to function. 

# Getting YAML a interpreter

YAML interpreters are downloadable libraries that for most programming languages. For R, make sure you download the YAML library from CRAN. For MATLAB, the YAML interpreter is included in the rajlabimagetools repository. 


# Standard YAML File Example


```
--- 
ID      : UniqueExperimentIdentifierHere
date    : 2015-01-06
name    : NamethatwillbeusedtolabelFiguresandfileExport

sample:
    organism    : mouse
    cell type   : MEF p2
    date fixed  : 11/26/14
    
purpose : >
  Check IGF2 in H19 expressing MEFs

experimentalConditions:
    antifade : TRUE 
    fixation : formaldehyde

microscopeInformation:
    scope ID : 2
    light source intensity : 100
    perfect Focus : FALSE

channels:
    tmr :
        dye   : cy3
        probe : H19 B6
    cy : 
        dye   : cy5
        probe : H19 CAST
    alexa : 
        dye : CF 610
        probe : H19 guide probe
        dilution: 1:20
    gfp :
        dye : atto488
        probe : IGF2 mRNA
        dilution: 1:20
        
Keywords:


notes : |

```

The above represents a bare-bones example of a readMe.yaml file.  Essentially, anything to the left of a column represents a key and anything to the right of it represents its corresponding value pair. Indentation below a key defines subfields. Feel free to google for more details on the YAML file class. The easiest way to to get used to how this works is to just practice with a sample readMe.yaml file in MATLAB. Load it and then explore the struct that is formed. (You can/should do this in R as well). You can add categories as you desire/require, but the above categories are present a fairly comprehensive list of descriptors for a typical FISH experiment. 

YAML file are most easily edited using textwrangler for our typical Raj lab mac user. One important note is to never use tabs in YAML files, only spaces, as this will lead to an error with the YAML parser. 

# Using a YAML File

## In MATLAB

Rajlabimagetools contains a open source library for parsing MATLAB. If your version does not, please download the most recent version from the bitbucket. Once the YAML library is in your path, you can read a YAML file with the following code:

```
expData = ReadYaml('YAML PATH HERE');
```

## In R

Yaml is a standard library that you can search for on CRAN using the libraries tab in R studio. Simply search for it, download it, and then when you are starting a new script, make sure to invoke it by using:


```
library(yaml)
```


To with the library loaded, you can read in a YAML file file with the following code:

```
yaml.load_file(yaml.dir)
```

See the R Plotting Scripts wiki for more R help or the SNP FISH Analysis wiki for more MATLAB help and context using YAML files. 

