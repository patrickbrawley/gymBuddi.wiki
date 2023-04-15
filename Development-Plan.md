<h1>Development Strategy</h1>
<p>The development plan used by the gymBuddi team will be outlined in this section.  </p>
<h2>Development Tasks</h2>
<p>Our team consists of four members, each working on different aspects of the program. The team tackled each development task in pairs.:</p>
<ul>
<li>Andrew & Reece: GUI development using Qt </li>
<li>Patrick & Lorcan: Neural network model development using TensorFlow</li>
<li>Patrick & Lorcan: Computer vision implementation using OpenCV</li>
<li>Andrew & Reece: Unit testing</li>
</ul>
<p>Each pair is responsible for their respective tasks, and we are using GitHub to manage our codebase and collaborate on the project. We chose to tackle tasks in pairs as at the beginning of the project the team had little prerequisite knowledge. By sharing the knowledge we had between each other we consolidated each others knowledge bases which allowed tasks to be completed quicker. </p>
<h2> Branching and Push, Pull, Merging </h2>
<p>To aid collaboration and avoid conflicts, we utilised branching and push, pull, merging techniques available on Git, GitHub and GitHub Desktop. </p>
<h3>Branching </h3>
<p>Branching was used to allow the team to work on separate features without disrupting the main codebase. We created separate branches for each task, and sometimes for different methods used to attempt to complete tasks, then merged them back to the main branch once the changes were finalised. This approach helped us remain organised and minimises the risk of breaking existing functionality. The only commits to main that were permitted were not code related changes, such as the ReadMe. </p>
<h3>Push, Pull, Merging </h3>
<p> We used push, pull, and merging to share changes between team members and review each others work. When a task was completed, or significant progress was made, the changes would be pushed to our respective branches. Team members could then review each others work and provide feedback. If the changes were accepted, the branch would then be merged to main using pull requests. </p>

<h2>Development Milestones</h2>

<h3>CNN Model</h3>
<p>Originally the team were determined to implement 'TensorFlow lite PoseNet.' TFLite PoseNet is a machine learning model designed for real-time human pose estimation on mobile devices. It is built using TensorFlow Lite, a lightweight version of the TensorFlow machine learning framework optimised for mobile and embedded devices.</p>

<p>The PoseNet model uses a deep convolutional neural network (CNN) to detect and estimate the 2D key points of a human body from an input image or video frame, which can be live stream. These key points are the positions of body joints such as the shoulders and hips. Once these key point locations are estimated, they can be analysed for use in the gymBuddi project by estimating the position the person is in. </p>

<p>TFLite PoseNet is designed to be efficient and lightweight, allowing it to run on mobile devices with limited computing resources. However after implementing it on a Raspberry Pi it was deemed to be ineffective for real time requirements. The processing power of the Raspberry Pi greatly limited the possibility of using the PoseNet model. </p> 

<p>Due to trying to meet the realtime requirements associated with the project the team decided to adopt an image classification method. Code to implement an ELL model was altered for the gymBuddi product. However, when the ELL model was complied for use on a Raspberry Pi 4 there was errors with the CMake script. After attempting to debug this issue, the team concluded the error may have been due to Pi's architecture preventing the ELL model being utilised for the project. So... Back to square one! </p> 

<p>This is when the group tried to create their own model MobileNetV2 using TensorFlow. This would require the group to source their own data set to train the model. The data set for gymBuddi's application would contain many pictures of humans in exercise poses and would be trained so that the product would be able to identify when the user was in the correct position. This would offer realtime feedback to the user regarding their exercise form while using less processing power. A data set, sourced from Kaggle, was used to train the model using tensorflow. The team were able to create a model and export it to be compatible with openCV. However, once again the group were experiencing issues with the model. Due to the model taking a few hours to train and export, debugging was very difficult as the outcome could not be determined until implementing the model into a test code! </p> 

<p>Sadly TensorFlow has defeated the gymBuddi team as of right now, however we plan to strike back! </p> 

<div align="center">
   <img src=https://github.com/patrickbrawley/gymBuddi/blob/main/Images/starwars.jpeg alt="hardware" width="600" div align=center />
</div>
<br> 

<h3>Video Processing</h3>

The gymBuddi team for processing the images was based around a similar project discovered called [Signapse](https://github.com/albanjoseph/Signapse) This fantastic project is to help you learn American Sign Language and we highly recommend you check it out! 

The code from Signapse was edited for the gymBuddi's personal use. By tailoring the code for your own personal use, gymBuddi was able to process video frames would allow users to ensure their form was correct and help them track their progress. The tailored code would help the product achieve its goals as being a personal work out companion! 

For more info on how the video processing code work jump over to out [How It Works](https://github.com/patrickbrawley/gymBuddi/wiki/How-It-Works) section

<h3>GUI</h3>
The development of the gymBuddi GUI was approached in a systematic and modular fashion, ensuring that each component was carefully designed and implemented to seamlessly work together. The GUI was built using the Qt5 framework, which provided a robust platform for creating an interactive and visually appealing user interface.

The GUI was divided into six distinct elements to facilitate the modular design approach:

**Camera:** This component is responsible for displaying the live stream images from the object classification system. It allows the user to watch the real-time video feed and the exercise pose recognition overlay.

**Timer:** Designed to count up from 0 to 120 seconds, the timer provides users with a clear indication of their exercise duration. This allows users to monitor their performance.

**Buttons:** A set of buttons were implemented to control the camera and other features of the application. For example, the start and stop buttons allow users to initiate and pause the live stream as needed. Currently, the buttons additionally control the timer whilst the CNN model is being developed.  

**Logo Ribbon:** To establish brand identity and create a cohesive design, a logo ribbon was integrated into the GUI. This element adds a professional touch to the overall appearance and reinforces the gymBuddi brand.

**Rep Counter:** This component displays the number of exercise repetitions completed by the user. By providing real-time feedback on performance, users can easily track their progress.

**Exercise Selection:** A dedicated section for exercise selection was incorporated into the GUI, enabling users to choose from a variety of available exercises. This feature enhances the flexibility and versatility of the application, catering to user preferences.

The modular approach allowed us to methodically develop and integrate each part, resulting in a comprehensive and cohesive user interface that enhances the overall gymBuddi experience.