> [!NOTE]
> This page applies to the [in-development new build system](https://github.com/ares-emulator/ares/pull/1686/). For current build instructions, see [here](https://github.com/ares-emulator/ares/blob/master/README.md).

### Prerequisites

* macOS 10.15 or higher
* Xcode 12.4 or higher
* CMake 3.28 or higher

### Configuration

First, clone the ares repository:
```
git clone https://github.com/ares-emulator/ares
cd ares
```
macOS builds can be setup by using the `macos` CMake preset:
```
cmake --preset macos
```
This generates an Xcode project in the `build_macos` folder that builds all `ares` targets including subprojects. By default, a single-architecture project with the host architecture is generated. To build universal binaries or cross-compile, the `-DCMAKE_OSX_ARCHITECTURES="x86_64;arm64"` option can be specified in addition to the preset.

You may also build with other generators such as Make or Ninja. To do this, invoke CMake as normal:
```
mkdir my_build && cd my_build
cmake .. -G "GNU Makefiles"

```
After configuration, build ares:
```
make desktop-ui -j8
```
For further configuration options, see the [Build Options](../ares-Build-Options) page.