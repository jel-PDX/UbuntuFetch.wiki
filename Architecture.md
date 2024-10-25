# Initial Technology Proposal

As per the requirements, we must make CMake the build system.

The assignment documentation also suggests using JSON parser or HTTP downloader libraries. I agree with this suggestion, as implementing these functionalities myself distracts from the goals of this assignment.

My initial choices for this will be [nlohmann json](https://github.com/nlohmann/json) for the JSON library, and [libcurl](https://github.com/curl/curl) for the HTTP library.

# Initial Architecture Proposal

Sketch of classes

![UbuntuFetchClassSketch](https://github.com/user-attachments/assets/fba0cf0d-1c69-4553-9785-459013f173c9)
