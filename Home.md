### Status

* Running in RPi2 is OK.
* UnitTest build from Windows not used yet.

### Preparation

1. clone in linux
 * clone coreclr
 * clone corefx
2. clone in windows
 * clone coreclr
 * clone corefx
3. build for windows (may skip this for the moment...)
 * install prerequisites: [windows-instructions.md](https://github.com/dotnet/coreclr/blob/master/Documentation/building/windows-instructions.md)
      * cmake https://cmake.org/download/
      * python 2.7.x https://www.python.org/downloads/
 * build in `Developer Command Prompt`
  ```
  cd (to coreclr)
  build -rebuild
  ```
4. Zip tests binary for coreoverlay (also may skip this too...)
 * zip output in `coreclr\bin\tests\Windows_NT.x64.Debug` folder as `Windows_NT.x64.Debug.zip`


### Building CoreCLR/CoreFX for ARM RPi2(RPi3)

* Build host: Ubuntu 16.04 x86-64
* Build target: Ubuntu 15.10 Armv7l Raspberry Pi 2

#### Set environments in .profile something like this.
```
export NETCORE=$HOME/.../netcore
export NETCORE_ROOTFS_DIR=$HOME/.../arm-rootfs-xenial
export NETCORE_LLVM_38=$HOME/.../bin/llvm-3.8
```
where...
* `NETCORE` is home of netcore_bin, coreclr, corefx
* `NETCORE_ROOTFS_DIR` is RootFS if ARM Ubuntu xenial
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

#### build dotnet-overlay for RPi2

this will prepare all required programs and dll files for testing programs in `dotnet-overlay` folder.

run this in $NETCORE folder.
```
BASE_PATH=$NETCORE \
./netcore_bin/build-overlay.sh Linux.arm.Debug \
--coreClrBinDir=coreclr/bin/Product/Linux.arm.Debug \
--coreFxBinDir="corefx/bin/Linux.AnyCPU.Debug;corefx/bin/Unix.AnyCPU.Debug;corefx/bin/AnyOS.AnyCPU.Debug" \
--coreFxNativeBinDir=corefx/bin/Linux.arm.Debug
```

#### building test code in VS2015

* open https://www.microsoft.com/net/core#windows page and 
   * install `Visual Studio 2015 Update 3`
   * install `.NET Core 1.0.0 - VS 2015 Tooling Preview 2`
* run VS2015
* create new `Console Application(.NET Core)` project
* do some coding. this is my test code:
```
using System;
using System.Collections.Generic;

namespace ConsoleApp1
{
    public class Program
    {
        public static void Main(string[] args)
        {
            Dictionary<string, string> mapWords;
            mapWords = new Dictionary<string, string>();

            mapWords.Add("a", "Hello");
            mapWords.Add("b", "World!!!");

            Console.WriteLine(mapWords["a"] + " " + mapWords["b"]);
        }
    }
}
```

#### running in RPi2

there can be many ways but I use this:
* NFS export $NETCORE from host Ubuntu
* NFS mount in RPi2 target Ubuntu
* why?
   * don't have to copy files
   * but may be slow in loading programs from nfs
   * but I think it's fast while developing and testing(depends on what you do)
* build for Release if too slow

run in RPi2 console
* copy `ConsoleApp1.dll` to `netcore-overlay` folder and run
```
$ cd dotnet-overlay
$ ./corerun ConsoleApp1.dll
Hello World!!!
```