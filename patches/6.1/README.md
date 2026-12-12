# Linux 6.1.157 / SM8650 补丁顺序

从与历史 #95 序列匹配的 OnePlusOSS Nord 5 厂商基线开始，依次应用本目录的四个补丁。前三个提供特殊 swap entry、Memcomp 核心和 KUnit 兼容层。`0005-6.1-batch8-execution.patch` 从前三个补丁完成后的状态直接更新到 batch8，包含 zsmalloc 直写、原生主动回收控制器和同步执行改动。已经使用旧系列的工作树请先保存设备改动，从原基线重新应用。

**当前发布实现仍是 #95 Batch8。** R2-A 和 R2-B 是独立实验记录，不包含在本目录补丁中。不要把 R2-B 的删除异步行为当作当前补丁行为，也不要把 R2-B 的离线结果写成已发布或手机性能结论。

## 当前实现与 R2 实验边界

- **batch8 / #95。** 本目录的 `0002`–`0005` 对应 batch8 发布实现，默认逐页同步，可手动启用 8 页同步批量。当前补丁仍保留软件 workqueue 异步的旧配置兼容和实验入口，默认关闭。
- **R2-A。** 独立实验树，验证删除软件 workqueue 后的逐页/同步批量路径，已完成构建和 QEMU 功能验证；不是本目录的发布补丁。
- **R2-B。** 独立实验树，最终 KUnit 诊断镜像为 460 通过、0 失败、17 跳过；原始 KUnit 日志曾有 panic、坏页和失败。它删除软件 workqueue 异步、异步 KUnit 和不可达硬件 acomp 池；兼容节点表现为 `async_enabled=unavailable`、写 1 返回 `EOPNOTSUPP`、`async_proactive` 固定 0、`exec_mode=async` 返回 `EOPNOTSUPP`。R2-B 尚未进入本目录补丁，是下一步候选，不是已发布实现。
- **acomp 边界。** R2-B 只移除 `mm/Kconfig` 里 Memcomp 对 `CRYPTO_ACOMP2` 的直接 `select`；最终 `CONFIG_CRYPTO_ACOMP2=y` 仍由 `CRYPTO_MANAGER2` 保留，不等于移除整个 acomp 子系统。
- **R3 审计。** 已复核 MGLRU 冷热边界、压缩准入、zsmalloc drain/defrag、公共执行路径、CPU/PSI 预算和普通 swap fallback；没有发现需要在本补丁序列中新增策略层的明确问题。
- **历史实验提交。** #69、#90、#91、#95 的提交用途见仓库根 [README](../../README.md) 的历史提交表；这些记录用于追溯，不代表当前补丁需要叠加旧增量。

```sh
set -e
for patch in "$PORT_PATCHES"/000*.patch; do
    git apply --check "$patch"
    git apply "$patch"
done
```

`PORT_PATCHES` 指向本目录，在内核 `common` 根目录执行。详细的前置依赖（包括 Zstd 接口）和历史基线说明见[原序列说明](https://github.com/ltcdz5/memcomp/blob/5e3c8c5/patches/6.1/README.md)。当前 `0005-6.1-batch8-execution.patch` 不是 format-patch，不能依赖邮件头或完整 Git 提交元数据；其中的 `index` 行仅作辅助校验，不代表完整提交历史。厂商源码版本相同也可能含有不同的钩子和补丁。

本次在 #95 源码上逆向重建前像，再正向应用四个补丁。涉及的 140 个路径内容均与 batch8 发布源码逐字节一致；这是“补丁涉及路径集合”的重建一致，不是整棵厂商树 Git tree 的逐字节证明。发布 boot 的 `memcomp.sync_batch_pages=8` 只指定批次上限，不会自动开启批量；进入同步批量还需要 `memcomp.sync_batch=1` 或手动设置 `exec_mode=batch`。原生回收控制器由 `CONFIG_MEMCOMP_PROACTIVE_CONTROLLER` 单独控制。构建及运行验证范围见[发布验证](https://github.com/ltcdz5/gt5pro-pulse-kernel/blob/main/VERIFY-pulse2-r95-batch8.md)。
