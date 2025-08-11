# Installation

**Dimensions** is a header-only library, which makes it very easy to integrate into your projects. The file [```Dimensions.hpp```](https://github.com/da380/Dimensions/blob/main/include/Dimensions/Dimensions.hpp) could simply be copied into your own project. Preferably, however, you should use CMake via the ```FetchContent``` method:

1. Add the following to your ```CMakeLists.txt```:

```cmake
cmake_minimum_required(VERSION 3.11)
project(MyAwesomeProject)

include(FetchContent)

# Declare the dependency
FetchContent_Declare(
  Dimensions
  GIT_REPOSITORY [https://github.com/da380/Dimensions.git](https://github.com/da380/Dimensions.git)
  GIT_TAG        main # Or a specific release tag like v1.0.0
)

# Make the content available
FetchContent_MakeAvailable(Dimensions)

# Add your executable
add_executable(MyAwesomeProject main.cpp)

# Link Dimensions to your target
target_link_libraries(MyAwesomeProject PRIVATE Dimensions::Dimensions)
```

CMake will handle the include paths for you, so you can simply use ```#include "Dimensions/Dimensions.h"``` in your code.
