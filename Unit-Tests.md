# Unit Testing Overview

This overview expands on the concept of unit testing and how it was integrated within our development process. 


## Purpose

For programming-based projects, Test-Driven Development (TDD) is essential for progressing through the design/development phase. Unit testing is a design tool which enforces TDD and was applied to increase the robustness of our programming project, and to assess how our code performed when further design alterations were added.

Unit tests aim to verify individual sections of code to ensure that singular function operates as intended. These tests are generally simplistic in nature however they are crucial for solidifying the components of our coding structure. The intention is that you provide the unit test with a specific series of inputs to obtain the anticipated output value or behaviour. The unit test is then deemed successful if the desired output has been achieved.  


## Strategy 

TDD may be enforced via unit testing measures which follow the Test Anything Protocol (TAP). This procedure is the industry approach for developing unit tests & producing bug reports and was used to establish our unit tests. Unit tests are created by writing **expectations** & **assertions** which are macros that resemble function calls. It is irrelevant whether you desire the program to run. Unit tests are about whether or not you want the test suite to continue running or not. 

Expectations, represented as "EXPECT_", are used when the condition is expected to hold while assertions, represented as "ASSERT_", are used when the condition **must** hold. An EXPECT failure indicates that the code being tested is defective while an ASSERT failure indicates that the test suite itself is defective. 


## The GymBuddi's Unit Tests

The unit tests for the GymBuddi were developed where applicable and were created to assess both the development of the classification model, and the GUI. 


### GUI Unit Tests

While unit testing for the GUI appeared counter-intuitive, test cases were developed to assess the functionality of the count-up timer and the camera operation. 

The <code>countuptimer_test.cpp</code> test file assesses the basic functionality of the <code>CountUpTimer</code> class. This unit test begins by defining the expected start and end values, the increment value, and the expected number of updates. The test then defines the update and finished callbacks where the update callback increments the number of updates and checks that the value is between the expected start and end values. The finished callback sets a flag to indicate that it has been called. Using these parameters, the timer is initialised where the test the test waits for the timer to finish by processing events using <code>QCoreApplication::processEvents()</code> until the finished callback is called. After the timer finishes, the test checks that the number of updates received is equal to the expected number of updates. The operation is verified by checking that it generates the expected number of updates, and that the updates are within the expected range. 

In addition, the <code>camera_test.cpp</code> file assesses the start & stop functionality by creating a mock pipeline link, starting the camera thread, waiting for the camera to capture a frame, stopping the camera thread, and then verifying that the camera is off and that the pipeline link received at least one scene. The test case begins by creating a <code>MockPipelineLink</code> object and a Camera object. The camera object's callback is set to the <code>MockPipelineLink</code> object. The test then initialises the camera by calling the Start() method. After starting the camera, the test waits for 500 milliseconds using <code>std::this_thread::sleep_for()</code> to allow the camera to capture at least one frame. The camera is then halted by calling the Stop() method. Finally, the test checks that the camera is off by calling the getOn() method and verifying that it returns false. It also checks that the mock pipeline link received at least one scene by calling the <code>getNumScenes()</code> method and verifying that it returns a value greater than zero. This operation is verified by checking that it can start and stop the camera thread, and that the pipeline link receives at least one scene.


### Classification Model Unit Tests

These unit tests were developed to assess the individual components of the classification operation. 

The <code>cnnprocessor_test.cpp</code> test file assesses the CNNProcessor class by loading a sample image and creating a sample scene from the image. This validation case consists of three test cases where the first case, "ProcessScene", determines whether the CNNProcessor can process a scene and check that the result is a valid pose. 
-----

It calls the ProcessScene method of the cnnProcessor object passing the sample scene as input. The test then checks that the processed scene result is greater than the UNKNOWN pose value and less than the NUM_POSES value.

The second test case "MakeBlob" tests whether the CNNProcessor can make a blob from a scene and checks that the resulting blob has the correct dimensions. It calls the MakeBlob method of the cnnProcessor object passing the sample scene as input. The test then checks that the resulting blob's width and height dimensions are equal to the input dimensions specified in the cnnProcessor settings.

These two test cases verify that the CNNProcessor class works correctly by checking that it can process a scene and generate a blob of the correct size from a scene.



## GoogleTest



