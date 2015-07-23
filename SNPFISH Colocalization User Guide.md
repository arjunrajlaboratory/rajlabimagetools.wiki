This guide will quickly detail the steps needed to perform SNP-FISH colocalization.

1) First, segment and threshold your images as typical. See [Worked Example].(https://bitbucket.org/arjunrajlaboratory/rajlabimagetools/wiki/workedExample)

# Gaussian Fitting

In order to be precise, SNP-FISH requires sub-pixel resolution of the centroid of the RNA spot so that colocalization can be as precise as possible. So, the next thing to do is to add a Gaussian fitting processor the image objects. 

(Note, you may want to save all the commands in a script in your data directory so that you can know exactly what you did later). 

2) Instantiating the Gaussian Fitter. When using SNP-FISH, you will need to fit three channels, one corresponding to the guide probe and the other two to the SNP probes. Typically, these channels are alexa, cy, and tmr. The code below creates the gaussian fitting object, improc2.nodeProcs.TwoStageSpotFitProcessedData(), and adds it to all objects in your directory. The update all command actually runs these objects, which performs the fitting. (Note, this take can take several hours/overnight depending on your data-set size).

# The SNP Colocalizer Class

Once your image objects have completed the gaussian fitting, you are ready to create the SNPColocalizer class and add it to your image objects. 

3) Creating the snpMap.

The snpMap is a custom struct that tells the SNP Colocalizer the your experimental design. It consists of two fields, snpMap.names and snpMap.channels, as shown in the example below.

``` 
snpMap.channels = {'alexa', 'tmr', 'cy'};
snpMap.names = {GUIDE NAME, ...
                WT ALLELE, ...
                MUT ALLELE,};

```

The SNPMap pairs the channels with the corresponding names of the probes tested in your experiment, the order of the two SNP probes does not matter, but the first entry in the SNPMap should always be the guide probe. 

4) Adding the SNP Colocalizer

Add the SNPColocalizer in the same way the Gaussian fitter is added- note that it requires the snpMap. 

```
dataAdder = improc2.processing.DataAdder();
dataAdder.addDataToObject(improc2.nodeProcs.SNPColocalizerData(snpMap), snpMap.channels, 'snpColoc');
dataAdder.repeatForAllObjectsAndQuit();

improc2.processing.updateAll(collection);
```

