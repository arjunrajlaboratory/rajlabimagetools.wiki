
# Setup

First make a directory to store the images and results of the analysis. Here we are making a directory in the user's home directory called rajlabExample:
```
$ mkdir ~/rajlabExample
```
Copy the images included with the rajlabimagetools distribution into the directory. The precise location of those files will depend on where exactly you installed rajlabimagetools. If your installation ended up in ~/Documents/MATLAB/rajlabimagetools you would copy the images as follows:
```
$ cp  ~/Documents/MATLAB/rajlabimagetools/+improc2/+tests/+data/*.tiff   ~/rajlabExample/
```
You should then see:
```
$ ls ~/rajlabExample/
alexa001.tiff cy001.tiff    dapi001.tiff  tmr001.tiff   trans001.tiff
alexa002.tiff cy002.tiff    dapi002.tiff  tmr002.tiff   trans002.tiff
```