# Feature detection
Currently, two feature detection methods are implemented in the plugin: [SIFT](http://www.cs.ubc.ca/~lowe/keypoints/) and [BRISK](http://www.asl.ethz.ch/people/lestefan/personal/BRISK). Note than SIFT is protected under a US patent and provided here under the same conditions - if you are using this method for non-commercial use you must obtain a licence from the University of British Colombia. BRISK is provided under a standard BSD 3-clause licence and could be suitable for your method.

The main elements of the feature detection operations in the plugin are:

1. The location of the image file.  
_The base path of this image will be used to write out .sift files (if the option is turned on)_  
2. The specific arguments/settings of the feature detector.  
_The settings are initialised with the OpenCV default values, however these might not be suitable for your case. If you hover over each input in workspace a popup description and explanation should appear._  
3. An option to write out .SIFT files for use in VisualSFM.  
_Writes out files in the .sift format so they can be used in VisualSFM_  
The operation outputs a vector of keypoints and keypoint descriptors. These are used in image matching.

# Image matching
The OpenCV BruteForce matcher is used to find matching features between images. As inputs it requires:  

1. The keypoints and keypoint descriptors for both images.  
2. The ecludian distance measurement method.  
_L1/L2 should be used for SIFT type feature matches while HAMMING and HAMMING2 should be used for binary string descriptors (BRISK)_  
3. The 'Lowe Distance Ratio'  
_See Frank Lowe's [paper](http://www.cs.ubc.ca/~lowe/papers/ijcv04.pdf), section 7.1 for more information on filtering matches by their nearest neighbor distances. The objective is to filter out false matches by evaluating the distance to the next closest neighbor. In the Lowe paper, they suggested using a value of 0.8, however in my experience ratios of 0.6-0.7 results in less incorrect matches, while still having a large number of matches._  
4. Images to draw matches onto (optional)  
_The image file locations are only required if the option to draw matches is selected. This will output an image with the matches overlain, and is useful for checking the feature detection and matching accuracy to fine tune parameters._  
5. Option to write out image matches to a QString  
_This option writes out the image matches to a QString, which can be concatenated into an image matching file for use in VisualSFM._

# Feature detection and image matching workspace
To see how the feature detection and image matching combines, open the [example matching](https://github.com/stuartmead/structurefrommotion/blob/master/examples/imagematching.wsx) file in workspace.  

While it may look complex to begin with, the workflow is fairly straightforward if you follow the flowlines. The two Image operations (green) give the location of the two images you want to match features with. This information is provided to the feature detectors (SIFT and BRISK) as well as the feature matches, as we want to draw the image matches. The feature detectors (BriskDetection and SiftDetection operation) detect one image each, the keypoints and descriptors of which are sent to the feature matcher (MatchFeatures operation). To view the image match quality, we have turned on the draw matches operation and viewed them using an ImageWidget (to get one you can right click on the ImageMatches operation and select "Display with ImageWidget". 

Use this operation to play around with the feature detector and matcher settings to understand the balance between speed, number of features and number of feature matches. This should be used as a first step in creating your specific SfM workflow to fine tune your feature matching process.