# Linux 6.1.157 / SM8650 补丁顺序

从与历史 #95 序列匹配的 OnePlusOSS Nord 5 厂商基线开始，依次应用本目录的四个补丁。前三个提供特殊 swap entry、Memcomp 核心和 KUnit 兼容层。`0005-6.1-batch8-execution.patch` 从前三个补丁完成后的状态直接更新到 batch8，包含 zsmalloc 直写、原生主动回收控制器和同步执行改动。已经使用旧系列的工作树请先保存设备改动，从原基线重新应用。

```sh
set -e
for patch in "$PORT_PATCHES"/000*.patch; do
    git apply --check "$patch"
    git apply "$patch"
done
```

`PORT_PATCHES` 指向本目录，在内核 `common` 根目录执行。详细的前置依赖（包括 Zstd 接口）和历史基线说明见[原序列说明](https://github.com/ltcdz5/memcomp/blob/5e3c8c5/patches/6.1/README.md)。厂商源码版本相同也可能含有不同的钩子和补丁。

本次在 #95 源码上逆向重建前像，再正向应用四个补丁。涉及的 140 个路径内容均与 batch8 发布源码逐字节一致。8 页由发布 boot 的 `memcomp.sync_batch_pages=8` 指定。原生回收控制器由 `CONFIG_MEMCOMP_PROACTIVE_CONTROLLER` 单独控制。构建及运行验证范围见[发布验证](https://github.com/ltcdz5/gt5pro-pulse-kernel/blob/main/VERIFY-pulse2-r95-batch8.md)。
