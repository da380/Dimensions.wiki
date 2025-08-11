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

###Using ```add_subdirectory```

Clone the repository into your project, for example into a ```libs/``` directory.

```bash
git clone [https://github.com/da380/Dimensions.git](https://github.com/da380/Dimensions.git) libs/Dimensions
```