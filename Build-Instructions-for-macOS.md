> [!NOTE]
> This page applies to the [in-development new build system](https://github.com/ares-emulator/ares/pull/1686/). For current build instructions, see [here](https://github.com/ares-emulator/ares/blob/master/README.md).

### Prerequisites

* macOS 10.15 or higher
* CMake 3.28 or higher
* Xcode 12.4 or higher

***Note:*** If you do not want to use Xcode, it is technically optional; however, the Xcode Command Line Tools are still required.

### Configuration

First, clone the ares repository:
```
git clone https://github.com/ares-emulator/ares
cd ares
```
### Xcode builds

The recommended build process involves setting up an Xcode project, which may be done by using the `macos` CMake preset:
```
cmake --preset macos
```
This generates an Xcode project in the `build_macos` folder capable of building all `ares` targets including subprojects.

To build ares from this project, select the `desktop-ui` target in the target dropdown and hit the build button.

By default, a single-architecture project with the host architecture is generated. To build universal binaries or cross-compile, the `-DCMAKE_OSX_ARCHITECTURES="x86_64;arm64"` option can be specified in addition to the preset.

### Non-Xcode builds

If you do not want to use Xcode, you may also build with other generators such as Make or Ninja. To do this, invoke CMake as normal:
```
mkdir my_build && cd my_build
cmake .. -G Ninja
```
After configuration, build ares. For example:
```
ninja desktop-ui
```
For further configuration options, see the [Build Options](ares-Build-Options) page.