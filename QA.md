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