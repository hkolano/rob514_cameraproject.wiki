# Team Information
Group members: Hannah Kolano, Aiden Shaevitz, and Natasha Troxler

Project title: Object ID

Team name (on Canvas): Soft sphere

# Description

The goal of this project is to successfully determine the radius of curvature of a fully inflated soft actuator. As a background on the importance of this project the radius of curvature of these soft actuators will be implemented in research on the material properties of silicon when varying the cure kinetics. It is expected that the actuators with lower cure percentages between each layer will be able to withstand a larger ultimate extension in terms of the radius. The radius of curvature at rupture largely connects to the ultimate tensile strength of the actuator.

To complete this project, images of a soft actuator will be taken while it is in an inflated state. These images will then be run through an edge detection process in MATLAB to find the largest point diameter of the inflated actuator. This diameter will then be divided by two to provide the final radius of curvature.

See below for an initial breakdown of the overall project.

| Points | Initial Goal | Accomplished Task |
| ------ | ------------- | ------- |
| 5 | Set up team Github and learn how to use it | Project Github set up. Team used Github Desktop. All members successfully made their own branch, made pull requests, and merged and pulled from the master branch. |
| 5 | Take picture of the actuator with a ruler in-image | Pictures taken. Separate images were taken with the ruler for scaling and the actuators. |
| 5 | Successfully import image into MatLab | Image imported with imread(). Folders set up for image storage within the github framework. |
| 10 | Identify scale of image using the ruler | Centimeters : pixels ratio: = 15 / (3630-868) | 
| 25 | Implement Edge Detection software on image | Successfully processed image into labelled binary image. |
| 30 | Use output edges to find radius of the actuator | Used the properties of the labelled object to rotate so the major axis aligned with the vertical axis, and found the width of the minor axis. |
| 20 | Check code against several images for robustness | Four images were used to check the robustness of the code. Accurate radii were found. It was noted that the threshold value needed to be altered for some of the images to improve accuracy.|


# Results

First, the team developed a plan based on the capabilities of the Matlab toolbox. The general steps are as follows:
1. Isolate the actuator from the background. 
2. Find the radius of the minor axis in pixels. 
3. Finally, map the pixels to actual units of measurement. 

Initially, we thought we would be using edge detection functions to find the sides of the actuator. However, the team found Matlab code that could parse useful data from a binary ‘object’ in an image. Therefore, we moved away from edge detection and used Matlab tools to convert the image to binary instead. 

The team tried parsing an image on an uncontrolled background first, and soon found that it was rather difficult to isolate the actuator from the background. To make our lives easier, Natasha painted the inside of a box black and used an LED lamp to cover it with even lighting. This setup meant our pictures were uniformly distanced and had a simple, high contrast background that could be easily distinguished from the actuator. 

Because of this consistent setup, we could also use a stable pixels:centimeters ratio. To find this value, we placed a ruler at the same distance from the camera as the actuators and measured the pixels between hash marks. 

Here's the image of the ruler that was used for scaling: 

<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Pictures/ScalingRuler.JPG" width="720">

Here's the raw image of the actuator. 

<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Pictures/DSC_0276.JPG" width="720">

The first task was to convert the image to grayscale. Our image was very close to begin with, but this shrinks the necessary storage space to a third. 

<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Progression/GrayImage.png" width="720">

After that, we had to turn the image into a binary image. We used a simple threshold value to decide which pixels should be ‘on’ and which should be ‘off’. We predicted that this would be uniform across all images, since standard lighting was used, but it did have to be tweaked slightly between images. One action item to make our code more robust would be to implement some sort of adaptive thresholding. 

<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Progression/BinaryImage.png" width="720">

The next step was suggested by the Matlab documentation. The toolbox provides a function to fill in areas that are surrounded by ‘on’ pixels. 

<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Progression/BinaryFilled.png" width="720">

The Matlab toolbox provides a function called “bwlabel”. It takes the matrix of 0s and 1s and changes the 1’s into other integers based on continuous sections of 1’s. The result is a matrix of the same size, with distinct ‘objects’ labelled by unique integers. For example, in an ideal case, the  pixels from the tube would all be labeled ‘1’ and the pixels with the actuator would all be labeled ‘2’. However, our images are not so idealistic, and this method output hundreds of objects.  

Matlab also has a way to find the properties of said objects. One of these properties was ‘Area’, which finds the number of pixels that comprises each object. Since our images were so uniform, we simply parsed for the largest object in the image and isolated that. Here’s what Matlab outputs as the largest object in the image: 

<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Progression/IsolatedActuator.png" width="360">

We did not have many issues with this; however, there is also a ‘circularity’ property, so if ‘largest object’ didn’t work to isolate the actuator, we likely could have used that property to find the actuator. 

Using the regionprops() function we extracted the orientation and the indices of the extrema values (uppermost or lowermost point of the furthest left and right pixels). 

Using the indices of the extrema values we were able to calculate the distance between the two pixels and convert those values into cm using the ratio we calculated from the ruler. The ratio was calculated by visual inspection of the ruler and the distance between tick marks in numbers of pixels. To get the radius we divided by two.

Since some of the samples are slightly rotated, we used the orientation from the object properties to rotate the image with the imrotate() function. We repeated this process with the new image to get another radius value.

We then used MATLAB’s plotting functions to generate plots showing the binary images, both rotated and unrotated, with a line across each connecting the extrema values. These lines are good indicators of whether the extrema values were influenced by noise during the thresholding process.

<img src="https://github.com/hkolano/rob514_cameraproject/blob/master/Progression/Radius.png" width="720">

We tested this code on 4 different images at different inflations. The processed images can be found in the [Figures](https://github.com/hkolano/rob514_cameraproject/tree/master/Figures) folder. 

The resulting software and results of this project will be useful in the soft actuator research project. It successfully identifies the radius of curvature of the actuators as required by the project.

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
