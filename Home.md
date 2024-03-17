# Date: 2024-03-17

# Today's Goals:

* Set up a ROS 2 C++ package for publishing messages.
* Write a basic publisher node.
* Implement initial tests using Google Test.
* Enable coverage testing for the package.
* Generate and review coverage reports to identify untested code.

## Achievements:

- Created publisher class and talker node for publishing simple messages.
- Setup Google Test framework for testing the publisher functionality.
- Initial setup for coverage testing failed due to incorrect linker options and missing initialization for the coverage library.
- Correctly configured CMakeLists.txt for coverage compilation and linking.
- Ensured that the ROS 2 context is properly managed in test setups.

## Challenges:

- Encountered an issue with guard conditions during testing. The ROS 2 context wasn't initialized, leading to a failure in creating a guard condition.
- Initial setup for coverage testing failed due to incorrect linker options and missing initialization for the coverage library.

## Solutions:

- Initialized the ROS 2 system in the test setup by calling rclcpp::init(argc, argv); before running tests.
- Correctly configured CMakeLists.txt for coverage compilation and linking.
- Ensured that the ROS 2 context is properly managed in test setups.

## Learned:

- The importance of initializing and shutting down the ROS 2 context properly in tests.
- Basics of writing unit tests with Google Test in a ROS 2 
- How to configure a ROS 2 C++ project for coverage testing.
- The process of generating and interpreting code coverage reports.
- Setting up a docker dev environment with vscode.

## Next Steps

- Understand why coverage reports doesn't take in count publisher.cpp.
- Learn how to integrate ROS project in a CI/CD pipeline.
- Learn how to integrate gazebo with ROS. 