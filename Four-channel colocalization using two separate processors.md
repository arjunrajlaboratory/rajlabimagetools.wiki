[TOC]

# Introduction

In some cell types and culture conditions, while doing SNP FISH, we may run into problems with spot-shaped autofluorescence in the cells of choice. When this happens in U-87 MG cells the autofluorescence essentially always appears in the gfp channel, and frequently bleeds into tmr, alexa, and cy. (Unpublished data.) As a result, even SNPspotInspector may not go far toward convincing you that your colocalizations called in SNPColocalizer are sufficient. This is the motivation for our FourColorSpotInspector tool: now we can simultaneously inspect SNP FISH data and autofluorescence that may be inadvertently counted as FISH signal.

# Prior processing

Perform [SNP FISH processing](https://bitbucket.org/arjunrajlaboratory/rajlabimagetools/wiki/SNPFISH%20Colocalization%20User%20Guide) as previously described. Then, perform [Two-channel colocalization](https://bitbucket.org/arjunrajlaboratory/rajlabimagetools/wiki/Two-Channel%20Colocalization) between the guide channel and gfp (or your other fourth channel of choice). Keep track of the node names that you use.


# Visual inspection of SNP-colocalized spots with a fourth channel



# Downstream processing for autofluorescence subtraction