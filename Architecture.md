# Initial Technology Proposal

As per the requirements, we must make CMake the build system.

The assignment documentation also suggests using JSON parser or HTTP downloader libraries. I agree with this suggestion, as implementing these functionalities myself distracts from the goals of this assignment.

My initial choices for this will be [nlohmann json](https://github.com/nlohmann/json) for the JSON library, and [libcurl](https://github.com/curl/curl) for the HTTP library.

In addition to these technologies, I have made the decision to also do unit testing. I have decided I will pull in the [catch2](https://github.com/catchorg/Catch2) framework for that.

# Initial Architecture Proposal

Sketch of classes

![UbuntuFetchClassSketch](https://github.com/user-attachments/assets/fba0cf0d-1c69-4553-9785-459013f173c9)

# Class Diagram

Current class diagram

![image](https://github.com/user-attachments/assets/72af4e15-7d45-4596-bbf4-afc47b31f2c5)
