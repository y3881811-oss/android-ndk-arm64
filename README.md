# android-ndk-arm64

把 Termux 的 aarch64 clang/lld + Android sysroot 打包成可直接使用的 NDK，供 arm64 设备（含 proot）编译原生程序。

**每次构建都会发一个独立 Release**，产物：`ndk-arm64-<日期>.tar.gz`

```bash
tar -xzf ndk-arm64-*.tar.gz
export PATH=$PWD/ndk-arm64/bin:$PATH
ndk-clang --version
```
