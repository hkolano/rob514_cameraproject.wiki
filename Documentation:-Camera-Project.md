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

* Saved camera params and error estimation to external files so we only had to run the calibration "once"

### Take 2 pictures at known locations

TODO: Natasha, did you measure the locations?

### Identify recognizable features in both images

The example given in the documentation uses a function called "detectMinEigenFeatures" to find corners in the image. 


