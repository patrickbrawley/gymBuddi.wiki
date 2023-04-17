# Unit Testing Overview 🛠

This overview expands on the concept of unit testing and how it was integrated within our development process. 

<br>

### Purpose

For programming-based projects, Test-Driven Development (TDD) is essential for progressing through the design/development phase. Unit testing is a design tool which enforces TDD and was applied to increase the robustness of our programming project, and to assess how our code performed when further design alterations were added.

Unit tests aim to verify individual sections of code to ensure that singular function operates as intended. These tests are generally simplistic in nature however they are crucial for solidifying the components of our coding structure. The intention is that you provide the unit test with a specific series of inputs to obtain the anticipated output value or behaviour. The unit test is then deemed successful if the desired output has been achieved.  

<br>

### Strategy 

TDD may be enforced via unit testing measures which follow the Test Anything Protocol (TAP). This procedure is the industry approach for developing unit tests & producing bug reports and was used to establish our unit tests. Unit tests are created by writing **expectations** & **assertions** which are macros that resemble function calls. It is irrelevant whether you desire the program to run. Unit tests are about whether or not you want the test suite to continue running or not. 

Expectations, represented as <code>EXPECT_</code>, are used when the condition is expected to hold while assertions, represented as <code>ASSERT_</code>, are used when the condition **must** hold. An "EXPECT" failure indicates that the code being tested is defective while an "ASSERT" failure indicates that the test suite itself is defective. 

<br>

### Unit Testing Foundation

In order for the unit tests to take fruition, a framework was required which can either be constructed or imported. For the gymBuddi's unit tests, the [GoogleTest](https://github.com/google/googletest/) framework was selected for it's diverse library and it's ease of implementation. 

<br>

## The GymBuddi's Unit Tests

The unit tests for the GymBuddi were developed where applicable and were created to assess both the development of the classification model, and the GUI. 

<br>

### GUI Unit Tests

While unit testing for the GUI appeared counter-intuitive, test cases were developed to assess the functionality of the count-up timer and the camera operation. 

<br>

#### Count-up Timer Test

The <code>countuptimer_test.cpp</code> test file assesses the basic functionality of the <code>CountUpTimer</code> class. This unit test begins by defining the expected start and end values, the increment value, and the expected number of updates. The test then defines the update and finished call backs where the update call back increments the number of updates and checks that the value is between the expected start and end values. The finished call back sets a flag to indicate that it has been called. Using these parameters, the timer is initialised where the test the test waits for the timer to finish by processing events using <code>QCoreApplication::processEvents()</code> until the finished call back is called. After the timer finishes, the test checks that the number of updates received is equal to the expected number of updates. The operation is verified by checking that it generates the expected number of updates, and that the updates are within the expected range. 

<br>

#### Camera Unit Test

In addition, the <code>camera_test.cpp</code> file assesses the start & stop functionality by creating a mock pipeline link, starting the camera thread, waiting for the camera to capture a frame, stopping the camera thread, and then verifying that the camera is off and that the pipeline link received at least one scene. The test case begins by creating a <code>MockPipelineLink</code> object and a Camera object. The camera object's call back is set to the <code>MockPipelineLink</code> object. The test then initialises the camera by calling the <code>Start()</code> method. After starting the camera, the test waits for 500 milliseconds using <code>std::this_thread::sleep_for()</code> to allow the camera to capture at least one frame. The camera is then halted by calling the <code>Stop()</code> method. Finally, the test checks that the camera is off by calling the <code>getOn()</code> method and verifying that it returns false. It also checks that the mock pipeline link received at least one scene by calling the <code>getNumScenes()</code> method and verifying that it returns a value greater than zero. This operation is verified by checking that it can start and stop the camera thread, and that the pipeline link receives at least one scene.

<br>

### Classification Model Unit Tests

These unit tests were developed to assess the individual components of the classification operation. 

<br>

#### CNN Processor Unit Test

The <code>cnnprocessor_test.cpp</code> test file assesses the <code>CNNProcessor</code> class by loading a sample image and creating a sample scene from the image. This validation case consists of three test cases where the first case, "ProcessScene", determines whether the <code>CNNProcessor</code> can process a scene and check that the result is a valid pose where it then checks that the processed scene result is greater than the UNKNOWN pose value and less than the NUM_POSES value. The second & third test case "MakeBlob" tests whether the <code>CNNProcessor</code> can make a blob from a scene and checks that the resulting blob has the correct dimensions. It then checks that the resulting blob's width and height dimensions are equal to the input dimensions specified in the <code>CNNProcessor</code> settings.

<br>

#### Link Splitter Unit Test

The <code>linksplitter_test.cpp</code> test file assesses the <code>LinkSplitter</code> class by ensuring that the <code>LinkSplitter</code> object correctly calls the registered ,call backs for each scene that it processes. This test begins by creating a mock <code>SceneCallback</code> class that tracks how many times the <code>NextScene</code> function is called. From here, it creates a <code>ConcreteLinkSplitter</code> object, which is an implementation of the <code>LinkSplitter</code> class. The test itself creates two <code>MockSceneCallback</code> objects where it then registers them with the splitter object as the primary and secondary call backs. After that, a Scene object is created with a black 100x100 pixel image where it is then passed through the splitter object's <code>NextScene</code> function. The test checks that the <code>NextScene</code> function was called exactly once for both the primary and secondary call backs using the <code>"EXPECT_EQ"</code> macro.

<br>

#### Pipeline Link Unit Test

The <code>pipelinelink_test.cpp</code> test file assesses the <code>PipelineLink</code> class by ensuring that the <code>PipelineLink</code> object correctly calls the registered call backs when scenes are passed through it and that it does not call unregistered call backs. The test suite consists of two test cases which begins by defining a <code>MockSceneCallback</code> class that inherits it's properties from the <code>SceneCallback</code> class and overrides the <code>NextScene</code> method using the Google Mock library. The first test case, <code>TestNextSceneCallsRegisteredCallback</code>, creates a <code>PipelineLink</code> object and a <code>MockSceneCallback</code> object. The <code>MockSceneCallback</code> object is registered with the <code>PipelineLink</code> object using the <code>RegisterCallback</code> method. The test then uses the Google Mock library to expect that the <code>NextScene</code> method of the <code>MockSceneCallback</code> object will be called exactly once with a scene object when the <code>NextScene</code> method of the <code>PipelineLink</code> object is called with a scene object. The second test case, <code>TestNextSceneDoesNotCallUnregisteredCallback</code> is similar to the first test case, however the <code>MockSceneCallback</code> object is not registered with the <code>PipelineLink</code> object. The test expects that the <code>NextScene</code> method of the <code>MockSceneCallback</code> object will not be called when the <code>NextScene</code> method of the <code>PipelineLink</code> object is called with a scene object.


<br>

#### Pre-processor Unit Test

The <code>preprocessor_test.cpp</code> test file assesses the <code>PreProcessor</code> class by ensuring the <code>ProcessScene</code> method operates as intended. The test creates a sample input image and a corresponding Scene object where an instance of the <code>PreProcessor</code> class is then created with default settings. The <code>BoundingBox</code> class is then utilised to set to cover the entire input scene where the <code>NextScene</code> method of the <code>PreProcessor</code> class is then called with the input scene set as the input. The processed scene is obtained and observed to see if it has a green rectangle sketched on it. The presence of the green rectangle confirms that the <code>ProcessScene</code> method operates as intended.

<br>

#### Scene Unit Test

And finally, the <code>scene_test.cpp</code> test file assesses the constructor & the frame member of the Scene class as well as the <code>BoundingBox</code> class. The constructor test checks that when a Scene object is created, its result member variable is initialised to an empty string, and its <code>regionOfInterest</code> member variable is initialised to (0,0) for the upper left corner and (0,0) for the lower right corner. The frame member test sets a test matrix where it then checks that when assigned to the frame member variable of a Scene object, the dimensions and type of the frame member variable are correct. The bounding box test verifies if the <code>BoundingBox</code> class can be constructed with either four integer arguments or two Point objects. It then tests that the member variables of the <code>BoundingBox</code> object are initialised correctly for both cases.

<br>

## Additional Information 

For more information regarding the steps of creating our unit testing process, check out the <code>README.md</code> under our [unitTesting](https://github.com/patrickbrawley/gymBuddi/tree/main/unitTesting) directory. 


