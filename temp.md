Need testing

```
NETCORE=$HOME/netcore
CORECLR=$NETCORE/coreclr
COREFX=$NETCORE/corefx
COREFXB=$COREFX/bin

# build coreclr/corefx
LLVM_ARM_HOME=/home/maxwell/xp_seanrpi2/llvm/install-38.arm \
ROOTFS_DIRFX=/home/maxwell/zarm-rootfs-wily/ \
ROOTFS_DIRCLR=/home/maxwell/zarm-rootfs-wily/ \
BASE_PATH=$NETCORE \
TEST_SET=Windows_NT.x64.Debug \
./bin/dotnet-build-arm.sh clean debug coreclr corefx --skip-build-tests

# prepare overlay ?
$CORECLR/tests/runtest.sh \
--testRootDir=$NETCORE/Windows_NT.x64.Debug \
--testNativeBinDir=$CORECLR/bin/obj/Linux.arm.Debug/tests \
--coreClrBinDir=$CORECLR/bin/Product/Linux.arm.Debug \
--mscorlibDir=$CORECLR/bin/Product/Linux.arm.Debug \
--coreFxBinDir="$COREFXB/Linux.arm.Debug;$COREFXB/Linux.AnyCPU.Debug;$COREFXB/Unix.AnyCPU.Debug;$COREFXB/AnyOS.AnyCPU.Debug" \
--coreFxNativeBinDir=$COREFXB/Linux.arm.Debug
```