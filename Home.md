## Welcome to the Gesture-Detection-for-VR wiki!

### Title:
Dissertation: Real-time hand detection for interactive Virtual Reality applications in smartphones

### Programming language: 
C#.

### Framework: 
Unity3D (Game Engine).

### Description:
Dissertation 2018 - MsC. in Computing - Griffith College Dublin.

Virtual Reality is an experience in which the user feels immersed in a virtual three-dimensional environment and is able to look around and interact with the computer-generated world. The most popular method to achieve the immersion is by using Virtual Reality headsets that display the virtual world just in front of the user’s eyes and have sensors that track the head’s movements to change the viewpoint of the scene. Since modern smartphones are increasing their computational power and are also packaged with sensors, many of them support Virtual Reality and can be placed inside a low-cost case to emulate other advanced headsets. However, the manipulation of the virtual world is limited in these specific systems mainly because smartphones rely on the touchscreen to interact.

This project proposes an intuitive method of interaction in mobile Virtual Reality applications by using the phone’s camera to detect the user’s hand gestures and apply actions accordingly. The algorithm studied is the one developed by Viola and Jones with the support of a computer vision library: OpenCV. Viola and Jones algorithm was originally implemented to detect faces in real-time but with the right training process, it can recognise any variety of object classes, in this case, the hand gestures. The training process requires gathering a massive collection of samples that include the object of interest and background images. Finally, a machine learning variant is applied to the data to properly train the detector.

This framework is intended to provide a viable and accessible method of interaction in Virtual Reality systems with minimum hardware requirements and utilising one of the most natural ways that humans have to communicate, using the hands.

### Resources:
Virtual Reality headset for smartphones, a smartphone with a back camera.

### Video:
View [demo](https://www.youtube.com/watch?v=XnVIvu7zGhQ&feature=youtu.be).

### Source Code:
View [source code](https://github.com/erchinoK/Gesture-Detection-for-VR/tree/master/Assets).

***

### Usage:

_VR Headset for smartphone:_

![Headset](/erchinoK/Gesture-Detection-for-VR/blob/master/Assets/Images/headset-2.jpg?raw=true)
![Headset](/erchinoK/Gesture-Detection-for-VR/blob/master/Assets/Images/headset-1.jpg?raw=true)

_VR gesture detection:_

![Gesture detection](/erchinoK/Gesture-Detection-for-VR/blob/master/Assets/Images/headset-3.jpg?raw=true)
![Gesture detection](/erchinoK/Gesture-Detection-for-VR/blob/master/Assets/Images/headset-4.jpg?raw=true)

### Examples of hand gestures to detect:

_Hand gesture to open the menu:_

![Real palm](/erchinoK/Gesture-Detection-for-VR/blob/master/Assets/Images/palm-real.jpg?raw=true)

_Hand gesture to close the menu:_

![Real Ok](/erchinoK/Gesture-Detection-for-VR/blob/master/Assets/Images/ok-real.jpg?raw=true)

_Hand gesture to grab objects and walk:_

![Real grab](/erchinoK/Gesture-Detection-for-VR/blob/master/Assets/Images/grab-real.jpg?raw=true)

***

### Example of hand gestures in VR:

_Example of grabbing an object in VR:_
![Grabbing VR](/erchinoK/Gesture-Detection-for-VR/blob/master/Assets/Images/grab-vr.jpg?raw=true)

_Example of walking in VR (by hovering the green ball at the right of the screen):_
![Walking VR](/erchinoK/Gesture-Detection-for-VR/blob/master/Assets/Images/walk-vr.jpg?raw=true)

_Example of accepting in VR:_
![Ok VR](/erchinoK/Gesture-Detection-for-VR/blob/master/Assets/Images/ok-vr.jpg?raw=true)