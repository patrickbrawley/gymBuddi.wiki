# Raspberry Pi 4 and Camera 
The hardware required for GymBuddi is a Raspberry Pi 4 and Camera. The Raspberry Pi 4 is a powerful single-board computer that runs the GymBuddi software and handles the processing of the camera images. The Raspberry Pi 4 used in GymBuddi runs on the 64-bit version of Raspberry Pi OS, specifically the Debian Bullseye release. The Raspberry Pi camera module is a high-quality camera capable of capturing 8-megapixel still images and 1080p video at 30 frames per second, making it ideal for GymBuddi's real-time requirements. The camera module connects to the Raspberry Pi via a ribbon cable. 

<div align="center">
   <img src=https://github.com/patrickbrawley/gymBuddi/blob/main/Images/Raspberry-Pi-Camera.jpg alt="hardware" width="600" div align=center />
</div>
<br>

The images captured by the camera are initially in a raw format that cannot be easily used for data processing. Therefore, the images are processed using libraries such as OpenCV to enhance their quality and extract useful information. OpenCV (Open Source Computer Vision Library) is a popular computer vision library that is widely used in image processing applications. It provides various functions for image processing, including edge detection, object detection, and image segmentation. In the case of GymBuddi, OpenCV is used to preprocess the images captured by the camera to extract useful information about the user's body position. 


# Pose Classification 
Discuss an overview of neural networks, models, computer vision etc. Discuss compilation and building of model. 


# GUI 
Wait to talk to Andrew and Reece for further information. 


# Processing Pipeline 
Preprocessor, Link Splitter 



# Real-time Considerations