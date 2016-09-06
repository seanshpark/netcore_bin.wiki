### Steps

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