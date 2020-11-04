# Description

The goal of this project is to successfully determine the radius of curvature of a fully inflated soft actuator. As a background on the importance of this project the radius of curvature of these soft actuators will be implemented in research on the material properties of silicon when varying the cure kinetics. It is expected that the actuators with lower cure percentages between each layer will be able to withstand a larger ultimate extension in terms of the radius. The radius of curvature at rupture largely connects to the ultimate tensile strength of the actuator.

To complete this project, images of a soft actuator will be taken while it is in an inflated state. These images will then be run through an edge detection process in MATLAB to find the largest point diameter of the inflated actuator. This diameter will then be divided by two to provide the final radius of curvature.

See below for a breakdown of the overall project in terms of points.

| Points | Functionality |
| ------ | ------------- |
| 5 | Set up team Github and learn how to use it |
| 5 | Take picture of the actuator with a ruler in-image |
| 5 | Successfully import image into MatLab |
| 10 | Identify scale of image using the ruler |
| 25 | Implement Edge Detection software on image |
| 30 | Use output edges to find radius of the actuator |
| 20 | Check code against several images for robustness |



# Results

Original image: 

<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Pictures/DSC_0276.JPG" width="720">

Image after grayscale:

<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Progression/GrayImage.png" width="720">

Image after binarization: 

<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Progression/BinaryImage.png" width="720">

Image after filling in binary:

<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Progression/BinaryFilled.png" width="720">

Isolated actuator:

<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Progression/IsolatedActuator.png" width="360">

Rotated image with radius marked:

<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Progression/Radius.png" width="720">

