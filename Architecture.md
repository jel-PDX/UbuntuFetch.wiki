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

# Methods

The ubuntuFetch class implements five methods, three of which are the methods outlined in the assignment requirements, and two of which are private helper methods that the public methods use to pull in data using libcurl.

## `string fetchUbuntuCloudImage()`

This helper method uses libcurl to pull from the cloud image URL, and then writes this data to the string `read_cloud_img`, which it finally returns.

## `void parseUbuntuCloudImageJSON(std::function<...> parse_lambda, vector<string> &strings)`

This helper method calls `fetchUbuntuCloudImage()`, storing the returned string into `image_JSON`, and then calls `parse_lambda`, the first argument into the function, passing in `image_JSON` and `strings`. It is set up for `parse_lamba` to perform parsing on `image_JSON`, storing however many strings of parsed data it finds into the vector `strings`, which is passed by reference and need not be returned from the method.

## `vector<string> getSupportedReleases()`

Implements a lambda to parse the cloud image for the current supported releases, and passes that lambda along with the empty string vector `supported_releases` to `parseUbuntuCloudImageJSON()`. Once that call completes, it returns `supported_releases`, which is now populated with strings containing the current supported releases.

Loops through all releases, collecting those that are supported and contain the substring "amd64".

## `string getCurrentLTSVersion()`

Implements a lambda to parse the cloud image for the current LTS version, and passes that lambda along with the empty string vector `current_lts_version` to `parseUbuntuCloudImageJSON()`. Once that call completes, it returns `current_lts_version.back()`, which now contains a string representing the current LTS version.

The parsing functionality exploits the fact that keys are stored in alphanumeric order in nlohmann json objects. Looping through the releases is guaranteed to be a relatively fast operation in terms of speed, because it loops from the most recent release down-- meaning that it will quickly reach the current LTS version, and only loop through a small sliver of the whole list of releases.

## `string getSHA256(string release_number)`

This method takes in the `release_number` parameter, which represents the release number that the method must retrieve the sha256 for.

Implements a lambda to parse the cloud image for the sha256 of a given release, and passes that lambda along with the empty string vector `sha256` to `parseUbuntuCloudImageJSON()`. Once that call completes, it returns `sha.back()`, which now contains a string representing the sha256 of the release.

The parsing lambda assumes the most recent version of the release to pull the sha256 value from.

The parsing functionality exploits the fact that keys are stored in alphanumeric order in nlohmann json objects. Instead of looping through each version of a release to find the largest one, it simply pulls the version from the back of the object, which is guaranteed to be the largest due to this sorting.