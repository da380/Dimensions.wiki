# Installation

**Dimensions** is a header-only library, which makes it very easy to integrate into your projects. You can choose from a couple of different methods depending on your project's structure and build system.

---
## Option 1: Header-Only (The Simple Way)

Since the library is header-only, the simplest way to use it is to just copy the `include/Dimensions` directory into your project's source tree or a dedicated `lib` folder.

1.  Download the latest release from the [repository's releases page](https://github.com/da380/Dimensions/releases).
2.  Copy the `include/Dimensions` folder into your project.
3.  Include the main header in your C++ source files:

```cpp
#include "Dimensions/Dimensions.h"
#include <iostream>

int main() {
    auto length = 10.0 * Dimensions::Length;
    auto time = 2.0 * Dimensions::Time;
    auto speed = length / time;

    std::cout << "Speed is: " << speed << std::endl;

    return 0;
}
```

### Compile your project, making sure your compiler is set to C++17 or later (e.g., ```g++ -std=c++17 your_file.cpp```).

## Option 2: CMake Integration

If your project uses CMake, you can integrate Dimensions more cleanly using either ```add_subdirectory``` or ```FetchContent```.

### Using ```add_subdirectory```

1. Clone the repository into your project, for example into a ```libs/``` directory.

```bash
git clone https://github.com/da380/Dimensions.git libs/Dimensions
```

2.In your main ```CMakeLists.txt```, add the library's directory and link it to your executable target.

```cmake

cmake_minimum_required(VERSION 3.11)
project(MyAwesomeProject)

# Add the Dimensions library from the subdirectory
add_subdirectory(libs/Dimensions)

# Add your executable
add_executable(MyAwesomeProject main.cpp)

# Link Dimensions to your target
# This makes the headers available to your project
target_link_libraries(MyAwesomeProject PRIVATE Dimensions::Dimensions)
```

### Using ```FetchContent```

For a more modern CMake approach that automatically downloads the library, you can use ```FetchContent```. This avoids having to manually clone the repository.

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

Both CMake methods will handle the include paths for you, so you can simply use ```#include "Dimensions/Dimensions.h"``` in your code.
