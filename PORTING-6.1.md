# memcomp 移植到 Linux 6.1.157（SM8650）

当前 batch8 的应用顺序及复核结果见[补丁说明](patches/6.1/README.md)。下文保留 #95 及以前的移植与测试记录，文中的旧补丁编号对应[历史快照](https://github.com/ltcdz5/memcomp/tree/5e3c8c5/patches/6.1)。

**状态（2026-12-07）：P1–P5 已完成，并已把 #70、#73、#78、#79、#90、#91、#92、#95 的源码增量同步到 Pulse2 #95；#95 的 AutoFDO 构建已在真我 GT5 Pro（RMX3888，ColorOS 17）真机 `boot_a` 启动通过。** 128 MiB 匿名数据压出、完整回读和稀疏回读校验通过。这是移植验收，不是长期稳定性或功耗结论。源码补丁、基线和测试方法见 [补丁说明](patches/6.1/README.md)。

本次同步的增量是 `patches/6.1/0007-6.1-r91-delta.patch` 和 `patches/6.1/0008-6.1-r95-zsmalloc-direct-write.patch`。`0007` 从 #90 发布源码（已含 `0006`）到 #91，覆盖 `memory.reclaim` 主动回收复用持久批次与混合异步、目标收割、`async_proactive` sysfs 开关，以及 `READ_ONCE`/`WRITE_ONCE` 并发修复。`0008` 从 #91 到 #95，只增加 zsmalloc 跨页对象的 `zs_obj_write()` 直接写入路径；#93 的 freelist/object-copy kmap 迁移经独立验证没有稳定收益，本分支不采用。`0006` 保留为 #69→#90 的历史增量；#90 仍是本分支的稳定历史对照。`#95` 的 ThinLTO 与 ThinLTO + AutoFDO 只是编译方式不同，不改变本补丁序列。配套用户态模块 `Pulse Kernel Addon v1.7.0` 在 `ltcdz5/gt5pro-pulse-kernel` 的 #95 Release，不放进本 memcomp 源码 fork。

## 6.1 与 6.12 RFC 的差异

原实现来自 [nakixii/memcomp](https://github.com/nakixii/memcomp) 的 Linux 6.12.23 RFC（见 [`patches/v1/`](patches/v1/)）。本分支针对 6.1.157 厂商树重新接入内存管理路径，保留原作者署名与 GPL-2.0 许可。

| 路径 | 6.1 移植处理 |
| --- | --- |
| folio 与 THP | 6.1 没有具名的 `folio->swap`，通过兼容层使用 private 存储，区分普通 swapcache 与 memcomp reservation。按基页及传统 PMD THP 的约束接线，不照搬 6.12 的 mTHP 和批量 unmap/回读后拆分路径；拒绝拆分已预留的匿名 folio，避免 token span 与页数不一致。shmem 的 memcomp store 只收 order-0。 |
| 回收与 PTE | `shrink_folio_list()` 按 6.1 流程重写接线，保留厂商钩子；无 `__GFP_IO` 的回收不进入压缩路径。`memory.c` 的 zap 按单 PTE 推进，逐条释放 token 引用与更新 RSS；fork、fault、shmem、swapoff 等路径按 6.1 接口处理特殊条目。#91 让 `memory.reclaim` 的 `PROACTIVE` 来源复用持久批次和异步压缩，并在 `async_proactive=0` 时保持原有同步行为。 |
| API | `compat_6_1.h` 适配 PTE 安装、rmap、MMU cache、shrinker 和 memcg 等接口；不能把 `set_ptes()`、`swap_pte_batch()` 或 6.12 的动态 shrinker 调用原样带入。 |
| 压缩 | `zstd` 默认，`ZRAM=n`、`ZSWAP=n`。此树没有可用的 Zstd 异步 `acomp` 驱动；软件异步由私有 workqueue 调用同步 `crypto_comp`，并隔离各批次的压缩上下文。普通后台 `kswapd` 保留异步资格；`sc->priority < DEF_PRIORITY - 2` 的门控保留。`#79` 增加 `memcomp.async_urgent=1`，允许紧急 `kswapd` 也走异步；`#90` 默认开启。`#78/#90` 使用跨 `shrink_folio_list()` 调用的持久批次、提交前提前归还和部分收割。direct reclaim 和 `MADV_PAGEOUT` 仍同步；缺页解压不随门控改变。 |

## 早期故障与 kABI

- **匿名回收接线已修复。** 早期 `mm/rmap.c` 的 `try_to_unmap_one()` 漏了五类 reserved 适配：TLB flush、token 条目构造、swapbacked/swapcache 与 lazyfree 分流、获取 token 引用、失败时撤销引用并恢复 PTE。此前预留后的匿名页仍可能落入普通 swap 检查或引用路径，导致回收被跳过。缺失接线已补齐；这个结论不把所有早期黑屏和复位归为同一根因。关 shmem 或只改 zap 步长都未消除当时的异常；大 folio 拆分是排查假说，不是已证实的黑屏根因。
- **swap 编号与结构布局。** `SWP_MEMCOMP` 占一个特殊类型；普通 swap 类型上限减一，PTE marker 与 swap-in error 的编号随之调整。给 `struct swap_info_struct` 加字段曾使无关导出（如 `__i2c_transfer`）的 modversions CRC 漂移，最终为按 swap type 索引的 `swap_memcomp_maps[]`。给 `mm/internal.h` 引入 `<linux/swap.h>` 也曾改变 `list_lru`／`slab_common` CRC；相关 inline helper 放在 `include/linux/memcomp.h`。
- **#90 发布构建验收。** `.config` 与 `vmlinux.symvers` 均和 #73 逐字节相同（`6cb65070…` / `d5d991e9…`）。相对厂商基线的 10 个 `zstd_*` CRC 变化来自 #52 的 Zstd 1.6.0 升级，#90 未新增。三套模块闸门（vendor_boot 490、vendor_dlkm 439、system_dlkm 60）CRC 不匹配均为 0；既有缺失为 28／28／0。两份 OEM 公钥均进入内核信任列表；`uname -r` 保持 `6.1.157-android14-11-o-gdb34703cc893`，与厂商模块目录一致。模块信任不等于通过原厂 AVB 验证。

## 验证结果与负结果

- **真机 #91**：完整重启后 `sys.boot_completed=1`，`uname -v` 为 `#91 SMP PREEMPT Sat Dec 5 04:05:06 CST 2026`。观察到 `compressor=zstd`、`async_enabled=1`、`async_proactive=1`、`boot_compressor=locked`、无 swap；`lsmod` 628，Wi-Fi、蓝牙、移动数据（NR_SA）正常。Pulse Kernel Addon v1.7.0 已生效。`mincore` 仍将压缩页报告为 resident，不能把它当作实际驻留页数。
- **#91 主动回收异步**：ARM64 QEMU TCG，单 memcg 三对中位回收延迟 `1.183 s → 0.939 s`（−20.6%），请求线程 CPU `1.155 s → 0.833 s`（−27.9%），全系统忙碌 CPU `1.17 s → 0.95 s`（−18.8%），实际净减少量 `37.49 → 37.22 MB`（−0.7%）；双 memcg 并发延迟约 −21%、请求 CPU 约 −27%，两个 memcg 各释放约 37 MB。异步组 `pending_pages=0`，数据回读校验通过。QEMU 数据不代表手机功耗或帧时间。
- **回归**：#90 发布前 KUnit（KASAN + Lockdep）44 通过、2 跳过、0 失败；#68 的历史 KUnit 为 131 项（126 通过、5 跳过）。#90 的 W3 对照见下。
- **历史 #69 QEMU A/B**：ARM64 TCG、2 vCPU、1 GiB、4 KiB 页；两档均有 512 MiB 目标匿名页，另施加 448 MiB 匿名压力加 64 MiB 文件工作集，或 512 MiB 纯匿名压力。每档做两对反向顺序冷启动。所有轮次逐页校验通过；共同非驻留样本的 P99 降低约 12–30%，P99.9 降低约 17–42%；候选四轮 `async_batches` 均为 0，对照为 2,015–2,244。按验证表计算，忙碌 CPU 时间约增加 0.2–5.9%。这是 QEMU 中的缺页尾延迟与 CPU 时间取舍，不是手机功耗。
- **#90 W3 对照**：ARM64 TCG，三组冷启动各一次，512 MiB 目标加 512 MiB 独立压力，压力存活期间随机回读；目标页各校验 131,072 页。有效压缩比：原厂 ZRAM LZ4 1.98×、#73 LZ4 2.41×、#90 Zstd 混合 3.48×。#90 相对 #73：PSI full −49.4%、direct 扫描 −32.3%、全周期 CPU +3.5%、缺页 P99.9 +31.5%。单轮 QEMU 数据，不是手机功耗或帧时间结论；原厂组接纳页更多，池内净节省仍比 #90 高 75.66 MiB。
- **未采用/已重验**：`WQ_UNBOUND` 的重复实验方向不一致；`refault-once` 改善部分压力用例，却使顺序回读 P99 退化 23–25%；`MADV_COLD`、`swappiness=20` 与较轻压力未得到稳定收益，或未触发有效回收。提前归还批内已完成页在 #69 的 512 MiB 匿名用例曾反向退化；#78 改成跨 `shrink_folio_list()` 的持久批次后，#90 以新的收割协议重新验证并采用。
- **仍未覆盖**：应用保活与启动/退出卡顿的 Perfetto 验证、长时间深睡、蓝牙配对、独立移动数据流量、相机/游戏长跑、长期稳定性、真机功耗及温度、原厂 AVB 签名验证；配套主动回收模块的高压 A/B 和长期功耗仍未专项验证。当前版本仅对上述用例作结论。

## 配套模块与下一阶段

主动回收控制器现在位于 `ltcdz5/gt5pro-pulse-kernel` 的 `addon-v1.7.0/`，通过 cgroup v2 `memory.reclaim` 实现，并在 #91 内核下自动复用 memcomp 异步批次；不修改本源码 fork 的 memcomp 核心。它已经在 #91 真机启用，但高压收益、长期功耗、保活和帧时间仍未验证。

下一步以 #91 为当前基线、#90 为稳定历史对照，在独立实验里验证主动回收和前后台协同，并对前台切换时的回收让步、压缩预算和直接回读延迟作联合测量。用固定工作集与反向顺序 A/B 分开比较后台留存、前台切换 P99/P99.9、回收进度、CPU 时间、真机功耗和温度；同时检查 LMKD 行为、逐页数据完整性和 kABI。达标后再考虑调整默认策略。
