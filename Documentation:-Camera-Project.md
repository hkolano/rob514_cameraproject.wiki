# Team Information
Group members: Hannah Kolano, Aiden Shaevitz, and Natasha Troxler

Project title: 3D Reconstruction of Soft Actuator with Two Images

Team name (on Canvas): Soft sphere

# Overview
The goal of this project is to make a 3D point cloud of an inflated soft actuator by using two pictures from DSLR cameras. The point cloud will then have a sphere fit to it. It is important to note that the actuator used to test this code is more of an ellipsoid than a sphere; however, the new versions of the actuators being used for research do have a much more spherical profile when inflated. The new actuators were not used for this project because they are still being fabricated. Moving past the legitimacy of fitting a sphere to this shape, this project involved camera calibration, image processing, creating a 3D point cloud, and fitting a 3D shape to the point cloud. To work towards a better fit for this specific actuator we also attempted to filter the point cloud data and reconstruct a more accurate mesh of the actuator.
The software used for this project was the MATLAB Computer Vision Toolbox.

See below for an initial breakdown of the overall project.

What we’re going to turn in to demonstrate accomplishment of task (with point values):
|Points | Functionality | Accomplished Tasks |
| --- | --- | --- |
| 15 | Camera Calibration | Both the Nikon and Canon cameras were calibrated with a set of checkerboard images. | 
| 5 | Take 2 pictures at known locations | Pictures were taken twice; once with the Nikon and Canon cameras at 90 degrees to each other at known positions; and once with only the Nikon camera, about 10 degrees apart. |
| 20 | Identify recognizable features in both images (using corner detection, feature detection, or similar tool) | Used detectFASTfeatures() from the Matlab computer vision toolbox to detect notable features. Based on results, added a checkerboard pattern to the actuator to give it features to detect. |
| 20 | Use Matlab’s version of RANSAC, MSAC, to find the transformation between the two sets of points. | The Matlab code uses a point tracker to match the feature points between the two images.  Then the estimateFundamentalMatrix function uses MSAC |
| 20 | Use the points and transform to make a point cloud. | The code uses the ‘epipolar inliers’ of the matches to find the transformation matrix between the two cameras. It then triangulates the position of the points based on those coordinates. |
| 20 | Use radius found from the Object ID part of the project to fit a sphere of appropriate size to the point cloud. | pcfitsphere() takes a point cloud and approximates a sphere onto it. It successfully found the actuator; however, since the actuator is actually more of an ellipsoid, the calculated sphere is slightly too large. Real values were mapped to this sphere, ** RESULTS** |
 
We basically followed the steps in the documentation here: 
https://www.mathworks.com/help/vision/ug/structure-from-motion-from-two-views.html

# Process

## Camera Calibration
The camera calibration process was initially performed for two different cameras. The procedure that was used for calibration is described in the MathWorks documentation for the [Single Camera Calibrator App](https://www.mathworks.com/help/vision/ug/single-camera-calibrator-app.html).

The camera calibration process was initially performed for two different cameras, but only one was used in the end. The procedure that was used for calibration is described in the MathWorks documentation for the Single Camera Calibrator App. The steps are summarized here with a few key points highlighted.

Selecting and preparing a checkerboard:
1. Find a checkerboard that is asymmetric. It should have an even number of squares on one edge and an odd number of squares on the other. This prevents the calibrator app from incorrectly determining the orientation of the grid and axes.
2. Mount the checkerboard to a stiff flat surface. We used cardboard for this.
3. Measure the size of the checkerboard squares in millimeters. This will be entered into the calibrator app.
4. Place the checkerboard in a scene with minimal background clutter.

Camera set-up and taking pictures:
1. Place camera on tripod in desired location.
2. Begin to take pictures while moving the checkerboard around in the frame. During this step it is very important to keep the pattern in focus, but do not use auto focus to do so. Additionally, do not change the zoom settings at all. Zooming in or out will change the focal length and alter the results of the camera calibration.
3. Take 15-20 pictures. The documentation recommends 10-20 images for calibration; however, it is better to be on the upper end of this range in case any pictures are rejected.
4. Try to keep the checkerboard pattern about the same distance away from your camera that the object you will be photographing will be. For example our soft actuator was going to be placed about 53 cm away from the lens of the camera so we kept the checkerboard roughly 53 cm away from the camera.
5. Another important note to take good pictures for calibration is to make sure the checkerboard is placed at an angle of less than 45 degrees away from the camera plane. More than 45 degrees will result in high reprojection errors.

Calibration:
1. Open MATLAB and run the command cameraCalibrator. This starts the camera calibrator app.
2. Click on add images and upload all the images of the checkerboard that you took. The calibrator will then scan each image and try to detect a checkerboard. If part of the checkerboard is out of the frame, the image is blurry, the checkerboard is away from the camera plane is too large, or the image is a duplicate then the image will be rejected. Rejected images will be presented in the detection results for review.
3. From here you can see the detected points and the checkerboard origin. Click calibrate to begin the process. Calibration will show you the reprojection error as well as provide the camera’s properties. Barring no extreme reprojection errors  from here the camera parameters can be saved to a MATLAB script for later use. 
4. The camera parameters and error estimation structures were then saved to external files. Therefore, we only had to run the calibration code once.
<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Progression/CameraCalib.PNG" width="720"> 

The main issues that were faced with calibration was ensuring that the camera was in focus enough when the image was taken and that the angle relative to the camera plane was not too large. Pictures for calibration were taken three times due to these issues.

### Take 2 pictures at known locations

The pictures of the actuators were taken with one camera directly in front of the scene and the other camera was moved 13 cm to the right. The second camera was also rotated counterclockwise about 15 degrees. Both cameras were roughly 53 cm from the midplane of the actuator. The raw images from both cameras can be seen below. 

<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Pictures/FrontCam-Nikon/Left1.JPG" width="720"> 

Front camera

<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Pictures/FrontCam-Nikon/Right1.JPG" width="720"> 

Camera shifted 13 cm and rotated 15 degrees

It is important to note that this was not the initial camera set up that was tested. As mentioned in the camera calibration section, the cameras were originally set up to be taking pictures in orthogonal planes. To address why the camera set up was changed, please see the “Identifying recognizable features in both images section.
 

## Identify recognizable features in both images

### Attempt One: Raw actuator at 90 degrees

The example given in the documentation uses a function called "detectMinEigenFeatures" to find corners in the image. The first time we ran the pictures, the features came out as the following. For this first pass, we used no filtering and a 0.2 Minimum Quality for the corners. 

<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Figures/DetectMinEigenFeatures/min2.png" width="720">

To see what features it was actually picking up, we zoomed in a bit:

<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Figures/DetectMinEigenFeatures/min2zoomed.png" width = "720">

The best corners the algorithm detected was the glue between the silicone and the caps! Not a great starting point for identifying similar features between pictures. 

The initial camera setup was such that the cameras were taking pictures in orthogonal planes. One camera was in “front” of the scene 53 cm from the front midplane of the inflated actuator and the other was to the “right” of the scene 53 from the side midplane of the actuator. This setup was suboptimal, but it did make it clear that we needed to draw a pattern on the surface of the actuator to detect features in the image. Without a pattern on the actuator, all the features found were on the caps or in the background of the image rather than on the surface of the actuators.

### Attempt Two: Checkerboard actuator at 90 degrees

Adding a checkerboard pattern to the surface of the actuators solved this issue. There were now a nontrivial number of features, which was an improvement. However, when searching for matching features between the images from the two cameras, there were no matching features found.  This resulted in the figure below.

<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Progression/NoMatchingPoints.PNG" width="720">

The team (eventually) realized we needed to decrease the angle between the two cameras in order to get a sufficient number of matching features. 

### Attempt Three: Checkerboard actuator at a small degree difference

We got much better results with this setup. The feature detector recognized many more points, and was able to do so across the two pictures. Below are the two images overlayed in red and blue, with the lines representing the translation of points from one image to the next. 

<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Progression/reconstructCamera/trackedFeatures.jpg" width = "720">

## Use MSAC to find the translation matrix between the two points

Matlab then has a way of finding the "epipolar inliers". This is the set of translations it will use to calculate the translation matrix between the two cameras. Here is the same image, with only the epipolar inliers displayed. 

<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Progression/reconstructCamera/epipolarInliers.jpg" width = "720">

## Transform to display a point cloud

The Matlab code then calculates the translation matrices, and uses the camera positions to triangulate a point cloud. The figure below shows the point cloud as well as the calculated positions of the two cameras. 

<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Progression/reconstructCamera/pointCloudnoGlobe.jpg" width = "720">

## Fit a sphere of appropriate size to the point cloud

Matlab has a function called pcfitsphere() that inputs a point cloud and generates a sphere to fit the point cloud. 

<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Progression/reconstructCamera/pointCloudwithGlobe.jpg" width="720">

We used the radius information from the previous assignment to approximate the scale of the point cloud to map to real measurements. Below is the same point cloud, but scaled up to the real world. Dimensions are in centimeters. 

<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Progression/reconstructCamera/pointCloudwithGlobe_scaled.jpg" width="720">

That marked the end of the outlined goals. However, the sphere felt inaccurate to the actual shape of the actuator, so we attempted to find a better fitting mechanism. 

# Attempts to fit an Ellipsoid
We decided that fitting an ellipsoid to the point cloud would likely provide a more realistic result when compared to the actual actuator. Unfortunately MATLAB doesn’t have a built-in function that handles fitting ellipsoids to point clouds; however, we explored several other options to fit an ellipsoid or ellipsoid-like mesh to the data. One method we looked at was a function called fit_ellipsoid that took 3D point data and fit the smallest ellipsoid that would fully enclose all of the points using the least squares fit. Another method we looked at was the convhull() function to try and directly fit a convex hull to the point cloud. Ultimately we were unable to fit an ellipsoid that matched the actual geometry of the physical actuator. 

One of the primary issues that we had when trying to fit an ellipsoid to the point cloud (beyond the lack of points representing the overall geometry) was the large amount of noise present in the point cloud. To try and counter this problem, we created inliers from the sphere that we fit to the data. This reduced noise in the point cloud fairly significantly, however there was still some noise from points that were close enough to the surface of the sphere to be considered inliers. In addition to taking inlier points near to the sphere, we calculated the nearest neighbors, but the gaps in the data were too large to make this an effective way to filter noise. This noise, in conjunction with an incomplete point cloud for the actuator, resulted in both the fit_ellipse and convhull() methods being unable to produce realistic results.

The remaining points after using inliers from pcfitsphere() to reduce the amount of noise: 

<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Figures/actuatorpointcloudFromSphereInliers.png" width="720">

The fit_ellipse function applied to the isolated actuator point cloud:

<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Figures/ellipsefit2.png" width = "720">

We believe the enormous ellipse is due to the incomplete data. If we were able to integrate more pictures (more viewpoints) into the model, we may have been able to construct a better ellipse. Unfortunately, as is, we were unable to reconstruct the actual shape of the ellipse.

### What we would (ideally) do to make it better
We recognize that the point cloud that was constructed by the two images taken was only a partial point cloud that represented about a quarter of the actual actuator. For better results, a more complete point cloud should be created. The most straightforward way to do this is to place the actuator on a turntable and take a large sampling of images as it spins. All the images could then be processed and a full point cloud would be created. Having access to this would have made the transition from the point cloud to a reconstructed 3D representation much easier.

Additionally, the images we took had a glare spot on them that hindered the ability to pull all the points from the surface of the actuator. Implementing a more diffused light source would reduce this glare and increase the overall quality of the images. In the end, image quality is vital to the success of the algorithms. Too few images, glare, and camera placement can make or break a 3D reconstruction process.


# Hardware and Software
Hardware used:
* Cardboard box
* Black paint
* Nikon D3400 DSLR and Canon Rebel T3i
* LED Lamp
* Tripods
* Checkerboard (10 mm by 10 mm squares)

The cameras were calibrated using the cameraCalibrator app in MATLAB’s Computer Vision Toolbox and the checkerboard. This was done in the scene that the actuator pictures were going to be taken in to get the most accurate images and to maintain a non-cluttered background. The checkerboard was placed in several locations within the image frame while maintaining an approximate distance from the camera of 53 cm and rotations away from the camera plane of less than 45 degrees.

To take pictures that were optimal for image processing, as with the Object ID project, the inner surfaces of the cardboard box were painted black to contrast the lightly colored actuators and the cameras built in flash as well as an external LED lamp were used. One addition that helped achieve better results for this project was drawing a checkerboard pattern on the actuator itself to help with the feature detection algorithms.

All image processing and 3D reconstruction tasks were performed using MATLAB’s Computer VisionToolbox. The specific functionalities used from the toolbox include, camera calibration, feature detection and matching, point cloud generation, and point cloud shape fitting.

