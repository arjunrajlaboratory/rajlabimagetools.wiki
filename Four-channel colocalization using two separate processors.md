[TOC]

# Introduction

In some cell types and culture conditions, while doing SNP FISH, we may run into problems with spot-shaped autofluorescence in the cells of choice. When this happens in U-87 MG cells the autofluorescence essentially always appears in the gfp channel, and frequently bleeds into tmr, alexa, and cy. (Unpublished data.) As a result, even SNPspotInspector may not go far toward convincing you that your colocalizations called in SNPColocalizer are sufficient. This is the motivation for our FourColorSpotInspector tool: now we can simultaneously inspect SNP FISH data and autofluorescence that may be inadvertently counted as FISH signal.

# Prior processing

Perform [SNP FISH processing](https://bitbucket.org/arjunrajlaboratory/rajlabimagetools/wiki/SNPFISH%20Colocalization%20User%20Guide) as previously described. Then, perform [Two-channel colocalization](https://bitbucket.org/arjunrajlaboratory/rajlabimagetools/wiki/Two-Channel%20Colocalization) between the guide channel and gfp (or your other fourth channel of choice). Keep track of the node names that you use.


# Visual inspection of SNP-colocalized spots with a fourth channel

Using FourColorSpotInspector:

See some example data [here](https://bitbucket.org/arjunrajlaboratory/fourchannelcoloc_example/downloads). It has been fully processed as per the SNP FISH and Two-channel colocalization pipelines above.

After you've completed spot colocalization, now it's time to convince yourself that the colocalizations you're detecting are real! Pick a few random cells from your dataset and note their array and object numbers. For example, in this example dataset, we're considering array 7, object 3. Navigate to your data folder and proceed:

Get the objectHandle for a cell to inspect

```
arrayN = 7;
objN = 3;

tools = improc2.launchImageObjectTools;
tools.navigator.tryToGoToArray(arrayN);
tools.navigator.tryToGoToObj(objN);

objectHandle = tools.objectHandle;

```

Now identify the SNPColocalizer and TwoChannelColocalizer class node names that you want to inspect. For example, in this dataset we're using nodes named 'snpColocFinalzAllow3updated_singletonFixed' and 'noiseTwoChannel'.

```

snpNode = 'snpColocFinalzAllow3updated_singletonFixed';
bgNode = 'noiseTwoChannel';
FourColorSpotInspector(objectHandle, snpNode, bgNode) 

```

![fourChannelScreencap.jpg](https://bitbucket.org/repo/gRe7Bo/images/14980209-fourChannelScreencap.jpg)

* Use the "Up Z" and "Down Z" buttons to navigate between planes. 
* Use the magnifying glass icons on the tool panel to zoom in and out
* Circles are bold when a called spot is most in focus in the viewed plane, and they are regular, or slimmer, when the spot is called but out of focus by one plane up or down.
* Blue and red circles are overlaid on the guide channel when SNPs are colocalized in the snpNode.
* Green circles are overlaid on the guide channel when GFP signal is colocalized in the bgNode.

# Downstream processing for autofluorescence subtraction