# Overview
Group members: Hannah Kolano, Aiden Shaevitz, Natasha Troxler

Software to be used: Matlab Computer Vision Toolbox

Task to be accomplished: By taking two 2D images of a soft actuator, reconstruct a 3D sphere using the point clouds.

What we’re going to turn in to demonstrate accomplishment of task (with point values):
|Points | Functionality |
| --- | --- |
| 15 | Camera Calibration |
| 5 | Take 2 pictures at known locations |
| 20 | Identify recognizable features in both images (using corner detection, feature detection, or similar tool) |
| 20 | Use Matlab’s version of RANSAC, MSAC, to find the transformation between the two sets of points. |
| 20 | Use the points and transform to make a point cloud. |
| 20 | Use radius found from the Object ID part of the project to fit a sphere of appropriate size to the point cloud. |
 
https://www.mathworks.com/help/vision/ug/structure-from-motion-from-two-views.html

# Running Notes

### Camera Calibration

TODO: Natasha, talk about how the camera calibration went

The camera calibration process was initially performed for two different cameras. The procedure that was used for calibration is described in the MathWorks documentation for the [Single Camera Calibrator App](https://www.mathworks.com/help/vision/ug/single-camera-calibrator-app.html).

The camera parameters and error estimation structures were then saved to external files. Therefore, we only had to run the calibration code once. 

### Take 2 pictures at known locations

TODO: Natasha, did you measure the locations?

### Identify recognizable features in both images

The example given in the documentation uses a function called "detectMinEigenFeatures" to find corners in the image. The first time we ran the pictures, the features came out as the following. For this first pass, we used no filtering and a 0.2 Minimum Quality for the corners. 

<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Figures/DetectMinEigenFeatures/min2.png" width="720">

To see what features it was actually picking up, we zoomed in a bit:

<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Figures/DetectMinEigenFeatures/min2zoomed.png" width = "720">

The best corners the algorithm detected was the glue between the silicone and the caps! Not a great starting point for identifying similar features between pictures. Stepping back and looking at the pictures, the team decided that it would be difficult for any algorithm to extract features, so we decided to create our own marks on the actuators. 


