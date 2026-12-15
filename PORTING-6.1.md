# memcomp 移植到 OKI 6.1.157 / SM8650

## 基线与定位

本手册对应分支 `port/6.1-sm8650`，目标基线为 **Pulse Stable 1215** 公开实现。

当前移植验证范围限定为 OnePlusOSS / Oplus **OKI 6.1.157 / SM8650** 厂商内核树。补丁把 Oplus 专属 KMI 兼容内容独立为 `0006`，目的是降低 Memcomp 核心与厂商实现的耦合、方便后续独立评估和迁移；这不表示已经验证其他厂商内核、其他 SoC 或原生 GKI，因此不能称作通用 Linux 6.1 移植。

Memcomp 原实现来自 [nakixii/memcomp](https://github.com/nakixii/memcomp)。移植保留上游署名、GPL-2.0 许可和第三方贡献记录，不包含私有调度实现、设备专用二进制或非公开源码。

## 补丁序列

从匹配的 OKI 6.1.157 厂商 `kernel/common` 干净基线开始，按以下顺序应用：

| 顺序 | 补丁 | 所属层 | 作用 |
|---|---|---|---|
| 1 | `0002-6.1-swap-entry-type.patch` | Memcomp 核心移植 | 增加特殊 swap entry 类型与编号 |
| 2 | `0003-6.1-memcomp-port.patch` | Memcomp 核心移植 | Memcomp 核心及 6.1 MM 路径适配 |
| 3 | `0004-6.1-kunit-compat.patch` | Memcomp 核心移植 | 6.1 KUnit 兼容层 |
| 4 | `0005-6.1-sync-batch-execution.patch` | 执行架构优化 | 同步批量执行、共享回收上下文、尾批/部分批、失败回滚、PGSTEAL 补记、主动回收控制器，以及软件异步路径移除 |
| 5 | `0006-oplus-6.1-kmi-compat.patch` | Oplus 专属 KMI 兼容层 | `scan_control` 布局、回收/MGLRU tracepoint、`isolate_folio` 与 `ufshcd_dealloc_host` 导出 |

`0006` 只服务当前 Oplus 厂商树。迁移到其他厂商 6.1 内核或原生 GKI 时，应保留 `0002`–`0005` 的 Memcomp 部分，并依据目标树的 vendor hook、KMI 和内存管理路径重做或省略对应兼容项。

## Stable 1215 实现要点

- **执行方式**：默认逐页同步（`exec_mode=page`），可通过配套 Addon 手动切换到 8 页同步批量（`exec_mode=batch`）。`memcomp.sync_batch_pages=8` 仅设置批次上限，不会自动开启批量。
- **同步批量**：一个批次共享一个 reclaim context；批次结束时处理尾批与部分批，异常退出、入口切换和失败路径先处理已解除映射的待存储页，再释放共享上下文。失败路径保留回滚能力，不把失败页留成 PENDING。
- **回收记账**：对在常规扫描记账后由延迟批次完成回收的页补记 PGSTEAL，覆盖匿名页与文件页，并避免同步路径重复计数。
- **主动回收**：保留内核原生主动回收控制器，由 `CONFIG_MEMCOMP_PROACTIVE_CONTROLLER` 控制；执行方式与控制器归属解耦。
- **软件异步移除**：删除软件 workqueue 异步池、异步请求/异步 KUnit 和不可达硬件 acomp 池。兼容节点保持 `async_enabled=unavailable`、`exec_mode=async` 返回 `EOPNOTSUPP`、`async_proactive` 固定 `0`。
- **精简布局**：`memcomp_deferred` 缩减至 208 B；`0006` 恢复当前 Oplus 树依赖的原厂 `scan_control` 128 B 布局与相关导出。

## 6.1 适配边界

原实现面向 Linux 6.12 RFC。本分支针对 6.1.157 厂商树重新接入内存管理路径，不改写上游的设计说明和测试资料。

| 路径 | 6.1 移植处理 |
|---|---|
| folio / THP | 6.1 没有具名的 `folio->swap`，通过兼容层使用 private 存储并区分普通 swapcache 与 memcomp reservation；按基页及传统 PMD THP 约束接线，不照搬 6.12 的 mTHP 与批量 unmap/回读后拆分路径；拒绝拆分已预留匿名 folio。shmem store 仅接受 order-0。 |
| 回收与 PTE | `shrink_folio_list()` 按 6.1 流程接入，保留厂商钩子，无 `__GFP_IO` 的回收不进入压缩路径；`memory.c` 按单 PTE 推进并更新 token 引用与 RSS；fork、fault、shmem、swapoff 等按 6.1 接口处理特殊条目。 |
| API 兼容 | `compat_6_1.h` 适配 PTE 安装、rmap、MMU cache、shrinker 和 memcg 等接口；不照搬 6.12 的 `set_ptes()`、`swap_pte_batch()` 或动态 shrinker 调用。 |
| 压缩与配置 | Zstd 为默认压缩器，要求 `CONFIG_MEMCOMP=y`、`CONFIG_SWAP=y`，并避免与 ZRAM/ZSWAP 同时启用；缺页解压不随页级或批量执行方式改变。 |
| 厂商适配 | `0006` 恢复原厂 `scan_control` 布局和导出项，避免影响现有模块 KMI；该层只依据当前 SM8650 OKI 6.1.157 树验证。 |

## 补丁重放与源码一致性

从干净前像依次执行 `git apply --check` 与 `git apply`，`0002`–`0006` 均能独立顺序重放。

将重放结果与 Stable 1215 发布源码树比较：

- 排除原发布源码包中残留的 `mm/vmscan.c.pre-*` 备份文件，以及不相关的 `tools/testing/kunit/test_data` 样例文件后，两棵树的文件内容比较结果为无差异。
- Memcomp 相关源码、执行架构补丁以及 Oplus KMI 兼容层均与 Stable 1215 一致。
- 旧版 `0005-6.1-batch8-execution.patch` 已移除，不再与新的同步批量补丁叠加。

## 离线验证结果

使用与本发布一致的 Android Clang 17.0.2、ThinLTO、AFDO profile 和配置重新构建：

| 项目 | 结果 |
|---|---|
| AFDO 构建 | 通过；`.config` SHA-256 `53a9cc4a55fa04d1a8448ac8935f5d314006c70cd5e007159eee3d9098ed84d0` |
| ThinLTO 构建 | 通过；`.config` SHA-256 `c5592c4e15add82540bb05ae186f33b2060a2d7aa94dac0c74eeeb4362fc4d95` |
| `vmlinux.symvers` | AFDO / ThinLTO 均为 `b4143ec09766b96023dfcf7b47f9fede4bef7bb0b7dd4cd7a39e71f5bf1c6c42` |
| KUnit | 460 通过，0 失败，17 跳过；无 panic、Bad page、nonzero mapcount 或失败项 |
| QEMU 功能回归 | 逐页同步、8 页批量、8 页尾批、32 页回归、page↔batch 切换全部通过回读校验；ThinLTO 复核 page 与 batch8 通过 |

KUnit 仅有两条既有的 `kthread_use_mm` / `kthread_unuse_mm` 警告，单独列为已知观察项。QEMU 回归中，8 页完整批为 304 批 / 2432 页，8 页尾批为 312 批 / 2490 页，32 页回归为 76 批 / 2432 页；page↔batch 切换均满足 `pending=0`、`owner=0`、`lease_ok=1`。离线结果仅用于功能与一致性验证，不代表手机长期吞吐、功耗或帧时间。

## 限制

- 只验证 OKI 6.1.157 / SM8650 厂商树，不承诺其他厂商内核或原生 GKI 可直接使用。
- `0006` 是设备/厂商专属 KMI 兼容层，不是通用移植层。
- 本次任务未重新进行全量真机测试，也未把 QEMU/KUnit 结果外推为手机性能收益。
- 32 页批量仅作为 QEMU 回归覆盖，Stable 1215 默认与配套 Addon 推荐仍为逐页同步和 8 页同步批量。

## 许可与来源

Memcomp 原始设计与 Linux 6.12 RFC 来自 [nakixii/memcomp](https://github.com/nakixii/memcomp)。本仓库按 GPL-2.0 保留许可证和上游说明；补丁描述的是 Linux 与厂商内核上的源码差异，不包含内核成品、厂商模块、签名材料或设备备份。
