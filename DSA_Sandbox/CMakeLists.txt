# CMakeList.txt : CMake project for DSA_Sandbox, include source and define
# project specific logic here.
#

# Add source to this project's executable.
add_executable (DSA_Sandbox "DSA_Sandbox.c" "DSA_Sandbox.h")

if (CMAKE_VERSION VERSION_GREATER 3.12)
  set_property(TARGET DSA_Sandbox PROPERTY CXX_STANDARD 20)
endif()

# TODO: Add tests and install targets if needed.
