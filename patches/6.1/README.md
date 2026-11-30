# Linux 6.1.157 厂商树补丁

本目录提供 Pulse2 #69 的 memcomp 源码差分与测试说明。移植状态、验证结果和限制见 [PORTING-6.1.md](../../PORTING-6.1.md)。memcomp 原实现来自 [nakixii](https://github.com/nakixii/memcomp)；内核源码的 SPDX、原作者署名和 GPL-2.0 许可保留。`../v1/` 是原始 Linux 6.12.23 RFC 系列，不属于以下应用顺序。

## 基线与顺序

基线是本地 `gt5pro157-base/common`（Linux 6.1.157，源自 [OnePlusOSS android_kernel_common_oneplus_sm8635](https://github.com/OnePlusOSS/android_kernel_common_oneplus_sm8635) 的 `oneplus/sm8635_b_16.0.0_nord_5`）。比较目标是 Pulse2 #69 发布源码中的 `kernel/common`。两份输入是源码快照，没有可直接引用的 Git 提交。新补丁由实际文件差分生成，`index` 行带有完整的旧、新 blob ID。上游同名分支、AOSP common、其他同为 6.1.157 的厂商树均不保证与此基线一致。

| 顺序 | 补丁 | 来源与范围 |
| --- | --- | --- |
| 1 | `0002-6.1-swap-entry-type.patch` | 保留的独立补丁：分配 `SWP_MEMCOMP`，校正 `MAX_SWAPFILES`、PTE marker 和 swap-in error 的编号。 |
| 2 | `0003-6.1-memcomp-port.patch` | 厂商基线应用 `0002` 后，对照 #69 源码逆向撤下 `urgent-sync.patch` 的快照。含 `mm/memcomp.c`、`mm/memcomp/`（含测试）、公共接口和 Kconfig/Kbuild；含 `vmscan`、`rmap`、`memory`、`shmem`、`swapfile`、memcg、workingset 和其他 PTE 使用方的集成。 |
| 3 | `0004-6.1-kunit-compat.patch` | 同一厂商基线到 #69 的 KUnit 差分：静态 stub、测试资源及临时用户地址空间支持。它与 `0003` 不改同一文件，但启用 `CONFIG_MEMCOMP_KUNIT_TEST` 时应合用。 |
| 4 | `0005-6.1-r69-urgent-sync.patch` | 以 `0003` 所得的 `mm/vmscan.c` 为前像，重新应用与发布源码说明所附增量字节相同的 `urgent-sync.patch` 后生成。只改 `kswapd` 紧急回收的异步提交门控。 |

在与基线匹配的独立 Git 工作区内，从内核 `common` 根目录依次检查并应用。下面的路径指向本 fork 的补丁目录，不是内核树里的相对路径：

```sh
set -e
patch_dir=/path/to/memcomp/patches/6.1
for patch in "$patch_dir"/000[2-5]-6.1-*.patch; do
    git apply --check --index "$patch"
    git apply --index "$patch"
done
```

验证时仅将涉及的源码放入临时 Git 索引，逐个 `git apply --check --index` 后实套；所得 133 个文件与 #69 中对应文件逐字节相同。该文件集的基线 Git tree ID 为 `83fcf5a6ba245a92070d66c2b04b860ae6f50a2b`，应用后为 `cba5c05803cb6ddf14523b57a1ad8953531d934a`；两者都不是整棵内核树的 ID。上下文不匹配时应按目标树检查回收顺序、厂商钩子和 token 生命周期，不用 fuzz 强套。不要把发布包另附的 #68/#69 增量再套到本系列上。

本系列不含整棵内核树、原厂模块、设备配置、签名材料或构建产物。#69 发布构建另含 #52 的 Zstd 1.6.0 升级、`crypto/zstd.c` 的压缩级别调优以及其他设备补丁，均未导入此处。因此通过 `git apply` 不等于复刻发布二进制、性能或 kABI；从另一棵树应用或使用不同压缩库版本时需重新验收。

## 测试说明

1. **编译及开关。** 用厂商树支持的工具链生成独立构建配置；发布验证用 Android Clang/LLD 17.0.2。启用 `CONFIG_MEMCOMP=y` 和内建 `CONFIG_CRYPTO_ZSTD=y`，关闭 ZRAM/ZSWAP，保留 `CONFIG_SWAP=y`。也应编译 `CONFIG_MEMCOMP=n`，确认通常的回收路径未被条件编译破坏。运行时 A/B 可用 `memcomp.disabled=1`、`memcomp.async=0` 或 `memcomp.shmem=0`，每轮只改一个变量。
2. **KUnit 及数据完整性。** 以 `mm/memcomp/tests/.kunitconfig` 为片段，配合架构及厂商构建选项运行 KUnit。运行时测试应对匿名页写入可复现数据，确认实际压出，再做全量和稀疏回读、逐页校验；分别覆盖 shmem 回读、部分截断及打洞，检查 memcg 记账、token 释放。配置真 swap 的测试另查 transport 回写和 swapoff；不能用匿名压出/回读代替。
3. **紧急回收 A/B。** 对照组和实验组只差 `0005`，固定 QEMU 环境、内存和输入，按反向顺序冷启动。两档均对 512 MiB 目标匿名页做回读：一档另施加 448 MiB 匿名压力和 64 MiB 文件工作集，另一档另施加 512 MiB 纯匿名压力。对共同非驻留样本报告 P99/P99.9，同时记录 `async_batches`、CPU 时间和校验结果。QEMU CPU 时间不是手机功耗。
4. **真机验收。** 在部署前先比对 `vmlinux.symvers`、三套厂商模块的符号 CRC、模块目录对应的 `uname -r` 和模块签名所需的两份 OEM 公钥；保留已验证的回退版本。启动后确认 Wi-Fi 和移动网络接口、模块加载、压缩算法及异步状态，再跑 128 MiB 匿名压出/回读。完整用例、真机覆盖与未覆盖项应分别记录。
