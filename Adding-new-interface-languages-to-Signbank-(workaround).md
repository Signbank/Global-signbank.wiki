# Background

When multiple interface languages were introduced to this codebase, we did not foresee that one day this same code base would be installed on multiple other servers, with users that might be interested in other interface languages. As a result, the interface languages at the moment are not configurable, but hardcoded in several places:

* asdf
* asdf
* asdf

Obviously, the best solution to fix this situation would be to actually make interface languages configurable. One of our colleagues had indeed made a start with this, combining this refactor with another related refactor of field choices. Unfortunately, this colleague has become temporarily unavailable, and since we do not have the capacity to replace him, this project is now on halt. 

# Goal of this document

As long as the big refactor leading to configurable interface languages is not available, the only way to add interface languages is by editing the Python source code. This document explains how to do this.

# The process

# Keep in mind

