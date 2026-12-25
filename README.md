# tbaricault::packages

[![License: MIT](https://img.shields.io/badge/license-MIT-green?style=for-the-badge&logo=opensourceinitiative&logoColor=white)](LICENSE)
![C++23](https://img.shields.io/badge/C%2B%2B-23-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-3.20%2B-064F8C?style=for-the-badge&logo=cmake&logoColor=white)

## Description

This is a C++23 library providing classes for packages managment tools.

## Table of Contents

- [Description](#description)
- [Features](#features)
- [Requirements](#requirements)
- [Usage](#usage)
    - [Download and install](#download-and-install)
    - [Uninstall](#uninstall)
    - [Add to your project](#add-to-your-project)
        - [Statically](#statically)
        - [Dynamically](#dynamically)
    - [Include](#include)
    - [Environment](#environment)
- [Documentation](#documentation)
- [Examples](#examples)
    - [Version demonstration](#version-demonstration)
- [Roadmap](#roadmap)
- [License](#license)

## Features

- Version class

## Requirements

- C++23 or later
- CMake 3.20 or later
- [Thomas-Baricault/str](https://github.com/Thomas-Baricault/str)
- [Thomas-Baricault/uniconvert](https://github.com/Thomas-Baricault/uniconvert)

## Usage

### Download and install

```bash
git clone https://github.com/Thomas-Baricault/packages.git
cd packages
make install
```

### Uninstall

```bash
make uninstall
```

### Add to your project

#### Statically

```cmake
find_package(tbaricault_packages REQUIRED)

target_link_libraries(
    my_target
    PRIVATE
        tbaricault::packages
)
```

#### Dynamically

```cmake
find_package(tbaricault_packages REQUIRED)

target_link_libraries(
    my_target
    PRIVATE
        tbaricault::packages_shared
)
```

### Include

```cpp
#include <tbaricault/packages.hpp>
```

### Environment

If you have a custom C++ installation, you can specify where you want the library to be installed using the `INSTALL_PREFIX` variable.

Example on Windows with MSYS2/MinGW64:

```bash
make install INSTALL_PREFIX="C:/msys64/mingw64"
```

You can also use the classic `CMake` method:

```bash
cmake -S . -B build -DCMAKE_INSTALL_PREFIX="C:/msys64/mingw64"
cmake --build build --parallel
cmake --install build
```

## Documentation

Read the complete documentation at [https://docs.thomas-baricault.fr/packages](https://docs.thomas-baricault.fr/packages).

## Examples

### Version demonstration

```cpp
#include <iostream>
#include <tbaricault/packages.hpp>


int main()
{
    tbaricault::packages::Version a(1, 73);
    tbaricault::packages::Version b(1, 42);

    std::cout << (a < b) << std::endl;
    std::cout << (a > b) << std::endl;

    return 0;
}
```

Output:

```text
0
1
```

## Roadmap

- Package class
- Topological sort for packages

## License

This project is licensed under the MIT License.

See [LICENSE](LICENSE) for details.
