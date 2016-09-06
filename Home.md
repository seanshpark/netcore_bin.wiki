### Status

I'm working on this and may not build correctly yet.

### Preparation

1. clone in linux
 * clone coreclr
 * clone corefx
2. clone in windows
 * clone coreclr
 * clone corefx
3. build for windows
 * install prerequisites: [windows-instructions.md](https://github.com/dotnet/coreclr/blob/master/Documentation/building/windows-instructions.md)
      * cmake https://cmake.org/download/
      * python 2.7.x https://www.python.org/downloads/
 * build in `Developer Command Prompt`
  ```
  cd (to coreclr)
  build -rebuild
  ```
4. Zip tests binary for coreoverlay
 * zip output in `coreclr\bin\tests\Windows_NT.x64.Debug` folder as `Windows_NT.x64.Debug.zip`

Build CoreCLR, CoreFX

### Building CoreCLR/CoreFX for ARM RPi2(RPi3)

#### Set environments in .profile something like this.
```
export NETCORE=$HOME/.../netcore
export NETCORE_ROOTFS_DIR=$HOME/.../arm-rootfs-wily
export NETCORE_LLVM_38=$HOME/.../bin/llvm-3.8
```
where...
* `NETCORE` is home of netcore_bin, coreclr, corefx
* `NETCORE_ROOTFS_DIR` is RootFS if ARM Ubuntu wily 
    * how to get this? https://github.com/seanshpark/help/wiki/dotnet
* `NETCORE_LLVM_38` is LLVM-3.8.1 build for ARMv7l
    * how to get this? https://github.com/seanshpark/help/wiki/LLDB

#### build CoreCLR, CoreFX

```
cd $NETCORE
BASE_PATH=$NETCORE \
ROOTFS_DIR=$NETCORE_ROOTFS_DIR \
LLVM_ARM_HOME=$NETCORE_LLVM_38 \
./netcore_bin/dotnet-build-arm.sh clean debug coreclr corefx
```
ommit `clean` if no need to clean build