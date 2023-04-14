# Unit Testing Overview

This overview expands on the concept of unit testing and how it was integrated within our development process. 


## Purpose

For programming-based projects, Test-Driven Development (TDD) is essential for progressing through the design/development phase. Unit testing is a design tool which enforces TDD and was applied to increase the robustness of our programming project, and to assess how our code performed when further design alterations were added.

Unit tests aim to verify individual sections of code to ensure that singular function operates as intended. These tests are generally simplistic in nature however they are crucial for solidifying the components of our coding structure. The intention is that you provide the unit test with a specific series of inputs to obtain the anticipated output value or behaviour. The unit test is then deemed successful if the desired output has been achieved.  


## Strategy 

TDD may be enforced via unit testing measures which follow the Test Anything Protocol (TAP). This procedure is the industry approach for developing unit tests & producing bug reports and was used to establish our unit tests. Unit tests are created by writing **expectations** & **assertions** which are macros that resemble function calls. It is irrelevant whether you desire the program to run. Unit tests are about whether or not you want the test suite to continue running or not. 

Expectations, represented as "EXPECT_", are used when the condition is expected to hold while assertions, represented as "ASSERT_", are used when the condition **must** hold. An EXPECT failure indicates that the code being tested is defective while an ASSERT failure indicates that the test suite itself is defective. 


## The GymBuddi's Unit Tests

The unit tests for the GymBuddi were developed where applicable. Unit tests where created to assess both the development of the classification model and the GUI. 

While unit testing for the GUI appeared counter-intuitive, test cases were developed to assess the functionality of the count-up timer and the camera operation. 

The <code>countuptimer_test.cpp</code> test file 



## Implementation of Unit Tests
## GoogleTest


