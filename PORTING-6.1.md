# memcomp 移植到 Linux 6.1.157（SM8650）

**当前公开移植基线是 [Pulse2 #95 Batch8 实验性 Pre-release](https://github.com/ltcdz5/gt5pro-pulse-kernel/releases/tag/pulse2-r95-batch8)。** 下文保留早期移植记录，旧补丁编号对应[历史快照](https://github.com/ltcdz5/memcomp/tree/5e3c8c5/patches/6.1)。

当前源码按[补丁说明](patches/6.1/README.md)中的四个补丁从匹配的厂商基线重建。`0005-6.1-batch8-execution.patch` 已包含 zsmalloc 直写、同步执行路径、原生主动回收控制器及相关修复；不要再把历史 #90/#91/#95 增量重复套用。`#95` 的 ThinLTO 与 ThinLTO + AutoFDO 只是编译方式不同，不改变本补丁序列。配套用户态模块不放进本 memcomp 源码 fork。

## batch8 / R2 / R3 进度

- **执行方式与批次深度。** 默认逐页同步（`exec_mode=page`）。两个发布 boot 的 `memcomp.sync_batch_pages=8` 只指定批次上限，不会开启批量。推荐在 Addon 中手动切换到同步批量（`exec_mode=batch`）试用。一个批次共享一个回收上下文，先解除映射，再由请求线程压缩并存入内存；不足 8 页的尾批也要处理。
- **软件异步（当前 port）。** 本分支的 batch8 补丁仍保留软件 workqueue 异步的旧配置兼容和实验入口，默认关闭。当前逐页与同步批量路径都不依赖异步池、worker 或 `fill/busy` 生命周期；不要把旧 #90/#91 的混合异步实验数据当作当前推荐策略。
- **R2-A（独立实验）。** R2-A 验证了删除软件 workqueue 后的逐页/同步批量路径，已完成构建和 QEMU 功能验证。它仍是独立实验树，不是本分支的发布实现。
- **R2-B（独立实验，下一步候选）。** R2-B 最终独立 KUnit 诊断镜像为 460 通过、0 失败、17 跳过；原始 KUnit 日志曾有 panic、坏页和失败，不能把最终诊断镜像结果写成首次即通过。R2-B 删除软件 workqueue 异步、异步 KUnit 和不可达的硬件 acomp 池；兼容节点表现为 `async_enabled=unavailable`、写 1 返回 `EOPNOTSUPP`、`async_proactive` 固定 0、`exec_mode=async` 返回 `EOPNOTSUPP`。R2-B 尚未进入本 port 补丁，不能写成已发布实现。
- **R2-B 的 acomp 边界。** R2-B 只移除 `mm/Kconfig` 里 Memcomp 对 `CRYPTO_ACOMP2` 的直接 `select`；最终配置仍由 `CRYPTO_MANAGER2` 保留 `CONFIG_CRYPTO_ACOMP2=y`。因此不能声称 R2-B 移除了整个 acomp 子系统，也不能把离线结果写成手机性能结论。
- **R3 静态审计。** 已复核 MGLRU/传统 vmscan 的冷热选择边界、压缩准入与净收益、zsmalloc drain/defrag、逐页/批量公共路径、CPU/PSI 预算及普通 swap fallback。未发现需要新增第二套冷热策略、额外水位或状态机的明确依据；当前不改生产回收路径。
- **状态与生命周期。** batch8 的同步批次和异步 `fill/busy` 状态共用联合体，目标构建中每次扫描的 `memcomp_deferred` 从 384 B 缩至 344 B；R2-B 实验树进一步缩减到 208 B。`ctxfix` 在提前归还共享上下文前先处理已解除映射的待存储页，避免它们滞留在 PENDING 状态。`PGSTEAL` 补记只针对常规扫描记账后才完成回收的页，区分 direct/kswapd 和匿名页/文件页。
- **验证范围。** #95 Batch8 的 AutoFDO 版完成真机 5 GiB 回收和并发读测试，8 页批量的后台回收 CPU 成本下降；PSI 和慢读率尚未观察到稳定的改善或退化。非 AutoFDO 版完成离线启动、批次深度和完整性验证。R2-B 目前只有离线构建、QEMU 和 KUnit 结论，长期帧时间、功耗、温升与保活仍待测量。详见[发布验证](https://github.com/ltcdz5/gt5pro-pulse-kernel/blob/pulse2-r95-batch8/VERIFY-pulse2-r95-batch8.md)。

## 6.1 与 6.12 RFC 的差异

原实现来自 [nakixii/memcomp](https://github.com/nakixii/memcomp) 的 Linux 6.12.23 RFC（见 [`patches/v1/`](patches/v1/)）。本分支针对 6.1.157 厂商树重新接入内存管理路径，保留原作者署名与 GPL-2.0 许可。

| 路径 | 6.1 移植处理 |
| --- | --- |
| folio 与 THP | 6.1 没有具名的 `folio->swap`，通过兼容层使用 private 存储，区分普通 swapcache 与 memcomp reservation。按基页及传统 PMD THP 的约束接线，不照搬 6.12 的 mTHP 和批量 unmap/回读后拆分路径；拒绝拆分已预留的匿名 folio，避免 token span 与页数不一致。shmem 的 memcomp store 只收 order-0。 |
| 回收与 PTE | `shrink_folio_list()` 按 6.1 流程重写接线，保留厂商钩子；无 `__GFP_IO` 的回收不进入压缩路径。`memory.c` 的 zap 按单 PTE 推进，逐条释放 token 引用与更新 RSS；fork、fault、shmem、swapoff 等路径按 6.1 接口处理特殊条目。历史 #91 曾让 `memory.reclaim` 的 `PROACTIVE` 来源复用持久批次和异步压缩；batch8 当前推荐路径是同步执行，`async_proactive` 只保留旧配置兼容/实验入口，不再作为当前推荐控制方式。 |
| API | `compat_6_1.h` 适配 PTE 安装、rmap、MMU cache、shrinker 和 memcg 等接口；不能把 `set_ptes()`、`swap_pte_batch()` 或 6.12 的动态 shrinker 调用原样带入。 |
| 压缩 | `zstd` 默认，`ZRAM=n`、`ZSWAP=n`。batch8 默认逐页同步，可手动启用 8 页同步批量；同步批量在请求线程内完成，不申请软件 workqueue worker、异步池或 `fill/busy` 双缓冲。本 port 的 batch8 补丁仍保留软件异步的兼容/实验入口；R2-B 实验树已删除软件 workqueue 异步、异步 KUnit 和不可达硬件 acomp 池，但尚未进入本 port 补丁。R2-B 只移除 `mm/Kconfig` 里 Memcomp 对 `CRYPTO_ACOMP2` 的直接 `select`，最终 `CONFIG_CRYPTO_ACOMP2=y` 仍由 `CRYPTO_MANAGER2` 保留，不等于移除整个 acomp 子系统。direct reclaim 和 `MADV_PAGEOUT` 仍同步，缺页解压不随执行模式改变。旧 #78/#90 的持久批次、提前归还、部分收割及 #91 主动回收异步属于历史实验背景。 |

## 早期故障与 kABI

- **匿名回收接线已修复。** 早期 `mm/rmap.c` 的 `try_to_unmap_one()` 漏了五类 reserved 适配：TLB flush、token 条目构造、swapbacked/swapcache 与 lazyfree 分流、获取 token 引用、失败时撤销引用并恢复 PTE。此前预留后的匿名页仍可能落入普通 swap 检查或引用路径，导致回收被跳过。缺失接线已补齐；这个结论不把所有早期黑屏和复位归为同一根因。关 shmem 或只改 zap 步长都未消除当时的异常；大 folio 拆分是排查假说，不是已证实的黑屏根因。
- **swap 编号与结构布局。** `SWP_MEMCOMP` 占一个特殊类型；普通 swap 类型上限减一，PTE marker 与 swap-in error 的编号随之调整。给 `struct swap_info_struct` 加字段曾使无关导出（如 `__i2c_transfer`）的 modversions CRC 漂移，最终为按 swap type 索引的 `swap_memcomp_maps[]`。给 `mm/internal.h` 引入 `<linux/swap.h>` 也曾改变 `list_lru`／`slab_common` CRC；相关 inline helper 放在 `include/linux/memcomp.h`。
- **历史 #90 发布构建验收。** `.config` 与 `vmlinux.symvers` 均和 #73 逐字节相同（`6cb65070…` / `d5d991e9…`）。相对厂商基线的 10 个 `zstd_*` CRC 变化来自 #52 的 Zstd 1.6.0 升级，#90 未新增。三套模块闸门（vendor_boot 490、vendor_dlkm 439、system_dlkm 60）CRC 不匹配均为 0；既有缺失为 28／28／0。两份 OEM 公钥均进入内核信任列表；`uname -r` 保持 `6.1.157-android14-11-o-gdb34703cc893`，与厂商模块目录一致。模块信任不等于通过原厂 AVB 验证。

## 验证结果与负结果

- **历史 #91 真机记录**：完整重启后 `sys.boot_completed=1`，`uname -v` 为 `#91 SMP PREEMPT Sat Dec 5 04:05:06 CST 2026`。观察到 `compressor=zstd`、`async_enabled=1`、`async_proactive=1`、`boot_compressor=locked`、无 swap；`lsmod` 628，Wi-Fi、蓝牙、移动数据（NR_SA）正常。Pulse Kernel Addon v1.7.0 已生效。`mincore` 仍将压缩页报告为 resident，不能把它当作实际驻留页数。
- **历史 #91 主动回收异步**：ARM64 QEMU TCG，单 memcg 三对中位回收延迟 `1.183 s → 0.939 s`（−20.6%），请求线程 CPU `1.155 s → 0.833 s`（−27.9%），全系统忙碌 CPU `1.17 s → 0.95 s`（−18.8%），实际净减少量 `37.49 → 37.22 MB`（−0.7%）；双 memcg 并发延迟约 −21%、请求 CPU 约 −27%，两个 memcg 各释放约 37 MB。异步组 `pending_pages=0`，数据回读校验通过。QEMU 数据不代表手机功耗或帧时间。
- **回归**：#90 发布前 KUnit（KASAN + Lockdep）44 通过、2 跳过、0 失败；#68 的历史 KUnit 为 131 项（126 通过、5 跳过）。#90 的 W3 对照见下。
- **历史 #69 QEMU A/B**：ARM64 TCG、2 vCPU、1 GiB、4 KiB 页；两档均有 512 MiB 目标匿名页，另施加 448 MiB 匿名压力加 64 MiB 文件工作集，或 512 MiB 纯匿名压力。每档做两对反向顺序冷启动。所有轮次逐页校验通过；共同非驻留样本的 P99 降低约 12–30%，P99.9 降低约 17–42%；候选四轮 `async_batches` 均为 0，对照为 2,015–2,244。按验证表计算，忙碌 CPU 时间约增加 0.2–5.9%。这是 QEMU 中的缺页尾延迟与 CPU 时间取舍，不是手机功耗。
- **#90 W3 对照**：ARM64 TCG，三组冷启动各一次，512 MiB 目标加 512 MiB 独立压力，压力存活期间随机回读；目标页各校验 131,072 页。有效压缩比：原厂 ZRAM LZ4 1.98×、#73 LZ4 2.41×、#90 Zstd 混合 3.48×。#90 相对 #73：PSI full −49.4%、direct 扫描 −32.3%、全周期 CPU +3.5%、缺页 P99.9 +31.5%。单轮 QEMU 数据，不是手机功耗或帧时间结论；原厂组接纳页更多，池内净节省仍比 #90 高 75.66 MiB。
- **未采用/已重验**：`WQ_UNBOUND` 的重复实验方向不一致；`refault-once` 改善部分压力用例，却使顺序回读 P99 退化 23–25%；`MADV_COLD`、`swappiness=20` 与较轻压力未得到稳定收益，或未触发有效回收。提前归还批内已完成页在 #69 的 512 MiB 匿名用例曾反向退化；#78 改成跨 `shrink_folio_list()` 的持久批次后，#90 以新的收割协议重新验证并采用。
- **仍未覆盖**：应用保活与启动/退出卡顿的 Perfetto 验证、长时间深睡、蓝牙配对、独立移动数据流量、相机/游戏长跑、长期稳定性、真机功耗及温度、原厂 AVB 签名验证；配套主动回收模块的高压 A/B 和长期功耗仍未专项验证。当前版本仅对上述用例作结论。

## 配套模块与下一阶段

Pulse Kernel Addon 1.9.3 可选「内核控制」或「模块控制」。前者由 `0005` 中的内核控制器发起回收，需启用 `CONFIG_MEMCOMP_PROACTIVE_CONTROLLER`；后者由模块守护进程写入 cgroup v2 的 `memory.reclaim`。`proactive_owner` 指定谁发起回收，`exec_mode` 指定如何执行压缩。选择模块控制不等于开启软件异步。

下一步以 #95 Batch8 为当前 port 基线、#90/#91 为异步历史对照，在独立实验里验证逐页与 8 页同步批量的前后台协同，并对前台切换时的回收让步、压缩预算和直接回读延迟作联合测量。用固定工作集与反向顺序 A/B 分开比较后台留存、前台切换 P99/P99.9、回收进度、CPU 时间、真机功耗和温度；同时检查 LMKD 行为、逐页数据完整性和 kABI。R2-B 是下一步候选，尚未进入 port 补丁、尚未发布；不要把 R2-B 的离线结果提升为手机性能或发布结论。
