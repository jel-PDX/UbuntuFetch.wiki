# Requirements

* Define an interface and create a derived class to
  * Return a list of all currently supported Ubuntu releases.
  * Return the current Ubuntu LTS version.
  * Return the sha256 of the disk1.img item of a given Ubuntu release.
* Use CMake
* Must build on Linux, macOS, and Windows

# Initial QA Proposal

To demonstrate cross platform capability, I should define a set of acceptance criteria over the requirements, and then manually run and document acceptance testing over these criteria in each OS.

Additionally, I will bring in a unit testing framework and do some light unit tests over my class methods, to provide additional documentation and help my workflow.

# Unit Testing

As of [commit aeea9dd](https://github.com/jel-PDX/UbuntuFetch/commit/aeea9ddd6c311b9e065e2878af7c7bdd06a0bb05), all unit tests pass.

# Acceptance Testing

Here are the definitions of the acceptance criteria, derived from the requirements:

* User can retrieve a list of all currently supported Ubuntu releases
* User can retrieve the current Ubuntu LTS version
* User can return the sha256 of the disk1.img item of a given Ubuntu release
* User can build the executable on Linux, macOS, and Windows, by using CMake and following the readme

As of [commit dca1084](https://github.com/jel-PDX/UbuntuFetch/commit/dca10842a6c3b6f9ac98d272460110f060a09be6), these acceptance criteria passes on:

- [x] Linux
- [x] macOS
- [x] Windows