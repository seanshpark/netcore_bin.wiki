### Steps

1. clone in linux
 * clone coreclr
 * clone corefx
2. clone windows
 * clone coreclr
 * clone corefx
3. build windows test

    ```
    cd (to coreclr)
    build -rebuild
    ```
4. Zip it
 * zip output in `coreclr\bin\tests\Windows_NT.x64.Debug` folder as `Windows_NT.x64.Debug.zip`