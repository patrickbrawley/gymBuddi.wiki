# Raspberry Pi 4 and Camera 
The hardware required for gymBuddi is a Raspberry Pi 4 and Camera. The Raspberry Pi 4 is a powerful single-board computer that runs the gymBuddi software and handles the processing of the camera images. The Raspberry Pi 4 used in gymBuddi runs on the 64-bit version of Raspberry Pi OS, specifically the Debian Bullseye release. The Raspberry Pi camera module is a high-quality camera capable of capturing 8-megapixel still images and 1080p video at 30 frames per second, making it ideal for gymBuddi's real-time requirements. The camera module connects to the Raspberry Pi via a ribbon cable. 

<div align="center">
   <img src=https://github.com/patrickbrawley/gymBuddi/blob/main/Images/Raspberry-Pi-Camera.jpg alt="hardware" width="600" div align=center />
</div>
<br>

The images captured by the camera are initially in a raw format that cannot be easily used for data processing. Therefore, the images are processed using libraries such as OpenCV to enhance their quality and extract useful information. OpenCV (Open Source Computer Vision Library) is a popular computer vision library that is widely used in image processing applications. It provides various functions for image processing, including edge detection, object detection, and image segmentation. In the case of gymBuddi, OpenCV is used to pre-process the images captured by the camera to extract useful information about the user's body position. 


# Pose Classification 
Neural networks and machine learning are powerful technologies that enable computers to learn from data, identify patterns, and make predictions or classifications based on that learning. In a neural network, data is processed through a series of interconnected nodes, or "neurons", which adjust their connections and weights based on the input data, allowing the network to learn from the data over time. This learning process, known as training, involves feeding the network a large dataset with known inputs and outputs, and adjusting the network's parameters until it can accurately predict the outputs for new inputs.

<div align="center">
   <img src=https://github.com/patrickbrawley/gymBuddi/blob/main/Images/neural%20network.png alt="hardware" width="600" div align=center />
</div>
<br>

For gymBuddi, we used a MobileNetV2 model that was trained with TensorFlow and Keras on a dataset of exercise poses, such as the plank, sourced from Kaggle. The MobileNetV2 architecture is a popular choice for image classification tasks, as it is designed to be lightweight and efficient, making it well-suited for real-time pose classification on a Raspberry Pi. During the training process, the model was presented with a large number of images of various exercise poses, along with their associated labels, allowing it to learn the features and characteristics that are common to each pose.

When running on the Raspberry Pi with gymBuddi, the camera captures images of the user, which are then processed using OpenCV. The MobileNetV2 model is then applied to this data to classify the pose, and provide feedback to the user. OpenCV provides gymBuddi with the ability to efficiently and accurately extract pose information from the camera feed, allowing for real-time pose classification and feedback. The combination of the MobileNetV2 model and OpenCV makes gymBuddi a powerful tool for tracking exercise form and providing real-time feedback to users.

In the gymBuddi project, the code is written in such a way that the timer will only count up when the user is in the correct position! This neat addition to the project will ensure no one tries to cut corners on achieving their gainz!

# GUI 
Our intuitive and user-friendly Graphical User Interface (GUI) that was developed with QT5 software makes it effortless to select your desired exercise from the combo box menu with just a few clicks. The start and stop buttons make it convenient to turn on and off both the camera and timer, and with the addition of reset button, you have even more control over your workout. But that's just the beginning - we have even more exciting features in store for the future. With upcoming buttons to set the limit of the count-up timer and the development of a new rep counter feature, you'll be able to track your progress and achieve your fitness goals with ease. We're also developing models for each exercise that will be linked to the combo box menu, and planning to include a feature that allows you to store your personal best for each exercise. gymBuddi is constantly evolving to make your workout experience the best it can be. Try it out and discover the difference!

<div align="center">
   <img src=https://github.com/patrickbrawley/gymBuddi/blob/main/Images/sexyboys.jpg alt="hardware" width="600" div align=center />
</div>
<br>


# Processing Pipeline 

The primary focus in gymBuddi's software architecture design has been the development of an efficient video processing pipeline. The pipeline enables the detection and counting of exercise repetitions in real-time. The architecture consists of a series of interconnected components, or pipeline links, that process the video frames and extract relevant information about the exercises being performed. Once the user is in the correct positions a timer would start counting up.

gymBuddi followed SOLID PRINCIPLES of software design to ensure maintainability, extensibility, and flexibility. The SOLID principles are a set of guidelines for writing maintainable and extensible software, with the ultimate goal of reducing the cost of development and maintenance over time. By the team adhering to these principles, the code was easier to understand, modify, and test, while reducing the risk of introducing bugs or unintended behaviour. In summary, following the SOLID principle improved the overall quality and longevity of the code.

In the gymBuddi software, adherence to the Single Responsibility principle of SOLID is reflected in the design of its classes. Each class has been designed to have only one responsibility or job, which makes the codebase more modular, easier to understand and modify, and minimises the impact of changes made to one part of the system on other parts. This approach ensures that each class is focused on a specific task, making the code more maintainable, testable, and extendable. Therefore, the code ultimately becomes more robust and adaptable.

The gymBuddi software follows SOLID principles by utilising the Open/Closed principle through the use of an inheritance hierarchy to implement its pipeline elements. The base class SceneCallback defines a pure virtual function NextScene(), allowing for flexibility and extensibility by allowing inheriting classes to receive a Scene object via a callback. The PipelineLink class, derived from SceneCallback, adds the RegisterCallback() method to facilitate the transmission and reception of Scene objects for intermediate video processing stages, thus adhering to the Single Responsibility principle.

Furthermore, by extending these interfaces to produce interchangeable pipeline elements that serve a common interface, the software demonstrates adherence to the Interface Segregation principle. The use of derived classes such as Camera, PreProcessor, LinkSplitter, and SchedulableLink also illustrates adherence to the Liskov Substitution principle, as they are substitutable for their base class PipelineLink. 

The main components of the gymBuddi processing pipeline include:

**Camera:** Captures video frames and generates events that are passed through the pipeline.

**PreProcessor**: Handles image preprocessing tasks, such as pixel formatting and drawing rectangles.

**LinkSplitter:** Serves as an intermediary between the PreProcessor and CNNProcessor, allowing the pipeline to branch out and pass the processed scene to multiple components simultaneously. This can be useful for scenarios where different processing elements need to receive the same input data without duplicating it.

**CNNProcessor:** Applies the MobileNetV2-based CNN model to classify the exercise poses.

**GUI:** Displays the video frames and the exercise repetition count.

The LinkSplitter component enables efficient data flow in the pipeline by providing a way to share the same input across multiple processing stages without the need for redundant processing or data duplication.

# Real-time Considerations

When building a computer vision pipeline, it's essential to consider the real-time processing constraints. In our example pipeline, several components help achieve real-time processing:

**SchedulableLink:** By running the scheduling loop on a separate thread, the SchedulableLink ensures that the pipeline can process scenes without being blocked by time-consuming operations. The use of a BlockingQueue for managing scenes also allows the pipeline to wait for new scenes to become available without consuming unnecessary resources.

**PipelineLink and LinkSplitter:** These components allow for easy chaining and splitting of processing elements in the pipeline. By making it simple to connect different processing stages, the pipeline can be optimised to minimise latency and maximise throughput.

**PreProcessor:** The PreProcessor class reduces the amount of data that needs to be processed by focusing only on the region of interest and converting the pixel format to be compatible with OpenCV functions. This can help speed up subsequent processing stages.

**CNNProcessor:** The CNNProcessor utilises a trained Convolutional Neural Network (CNN) model for efficient pose estimation. CNNs are known for their ability to perform complex image processing tasks quickly, making them ideal for real-time applications.

