# 3D reconstruction from images
The 3D reconstruction process typically has the following steps:

1. Image acquisition - see [our paper] (http://link.springer.com/chapter/10.1007/978-3-319-15994-2_32) on image acquisition processes.  
2. Image feature matching - see the wiki topic on [image matching] (https://github.com/stuartmead/structurefrommotion/wiki/Image-matching).
3. Triangulation of features and bundle adjustment (also called sparse reconstruction).
4. Dense reconstruction.  

Future development of the plugin will create methods and operations for steps 3-4 but in the meantime we use [VisualSFM] (http://ccwu.me/vsfm/) as the framework to run the bundle adjustment and dense reconstruction steps.  
# Large scale feature matching in Workspace
Here you can leverage the modularity and custumisability of Workspace to develop your own image matching process, using different feature detectors, settings and groups of images. Additionally, you can use the Workspace parallel & distributed functionality to speed up your processing. A simple example of feature matching and writing files for VisualSFM is provided in the two [example] (https://github.com/stuartmead/structurefrommotion/blob/master/examples/MatchImagesInDirectoryBRISK.wsx) [workspaces] (https://github.com/stuartmead/structurefrommotion/blob/master/examples/MatchImagesInDirectorySIFT.wsx).  
## Workspace overview  
Open one of the two workspaces and point the Directory input from "List files in directory" to your structurefrommotion/data directory. This operation lists all files matching your file pattern. When run, the workspace will loop through each image in the directory, detecting features and matching them to other images in the directory. The workspace is divided into two loops, one which loops through each image in the directory, detecting features and writing out a sift file (this is the 'held' image). The second loop then runs through all other images in the directory, matching features to the held image and writing the matches to a text file. To avoid doubling up of processing time, the workspace is designed to only match with images following it in the directory (as ones previous would have already been done). The loop in the "Top-Level Brisk Detection" nested workspace is executed in parallel to speed up processing. Running this workspace will create a set of .sift files and the matches.txt files required for the sparse and dense reconstruction through VisualSFM.
## VisualSFM sparse and dense reconstruction
First, ensure you have installed [VisualSFM] (http://ccwu.me/vsfm/) as well as the [PBA] (http://grail.cs.washington.edu/projects/mcba/) and [CMVS/PMVS] (http://www.di.ens.fr/cmvs/) depending libraries.  

Using the VisualSFM GUI do the following steps:  

1. Load the images in the structurefrommotion/data directory (File>Open + Multi Images)  
2. Import the matches.txt file (SfM>Pairwise Matching>Import Feature Matches)  
3. Run the sparse reconstruction (SfM>Reconstruct Sparse)  
4. Run the dense reconstruction (SfM>Reconstruct Dense)  

This can also be run from executing the following system commands using the SystemCommand operation:  
`VisualSFM sfm+import data output.nvm matches.txt `  
`VisualSFM loadnvm+pmvs output.nvm dense.nvm`  
This will output a .ply file which you can then analyse and process using PointCloudPlugin.
