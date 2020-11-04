# Team Information
Group members: Hannah Kolano, Aiden Shaevitz, and Natasha Troxler

Project title: Object ID

Team name (on Canvas): Soft sphere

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

# Hardware and Software
Hardware used:
* Cardboard box
* Black paint
* 12” ruler
* Nikon D3400 DSLR
* LED lamp
* Tripod 

Pictures of the actuator were taken with a Nikon D3400 camera on a tripod (75cm from the ground to the center of the lens) that was placed approximately 53cm from the center plane of the actuator. On that center plane an image was taken using the ruler to provide a scaling factor for determining the width of the inflated actuators. Further, the center plane of the actuator was approximately 15cm from the background. 

To capture images tailored for processing, the inner surfaces of the cardboard box were painted black to contrast the lightly colored actuators. Moreover, to further advance the quality of the image, the cameras built in flash and an external LED lamp was used. 

All image processing tasks were performed using MATLAB’s Image Processing Toolbox. The specific functionalities used from the toolbox include image preprocessing, object identification, and object property analysis.
