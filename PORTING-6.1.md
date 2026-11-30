# memcomp 移植到 Linux 6.1.157（SM8650）

**状态（2026-11-30）：P1–P5 已完成，Pulse2 #69 已发布并在真我 GT5 Pro（RMX3888，ColorOS 17）真机重启通过。128 MiB 匿名数据压出、完整回读和稀疏回读校验通过。** 这是本轮移植验收，不是长期稳定性或功耗结论。源码补丁、基线和测试方法见 [补丁说明](patches/6.1/README.md)。

## 6.1 与 6.12 RFC 的差异

原实现来自 [nakixii/memcomp](https://github.com/nakixii/memcomp) 的 Linux 6.12.23 RFC（见 [`patches/v1/`](patches/v1/)）。本分支针对 6.1.157 厂商树重新接入内存管理路径，保留原作者署名与 GPL-2.0 许可。

| 路径 | 6.1 移植处理 |
| --- | --- |
| folio 与 THP | 6.1 没有具名的 `folio->swap`，通过兼容层使用 private 存储，区分普通 swapcache 与 memcomp reservation。按基页及传统 PMD THP 的约束接线，不照搬 6.12 的 mTHP 和批量 unmap/回读后拆分路径；拒绝拆分已预留的匿名 folio，避免 token span 与页数不一致。shmem 的 memcomp store 只收 order-0。 |
| 回收与 PTE | `shrink_folio_list()` 按 6.1 流程重写接线，保留厂商钩子；无 `__GFP_IO` 的回收不进入压缩路径。`memory.c` 的 zap 按单 PTE 推进，逐条释放 token 引用与更新 RSS；fork、fault、shmem、swapoff 等路径按 6.1 接口处理特殊条目。 |
| API | `compat_6_1.h` 适配 PTE 安装、rmap、MMU cache、shrinker 和 memcg 等接口；不能把 `set_ptes()`、`swap_pte_batch()` 或 6.12 的动态 shrinker 调用原样带入。 |
| 压缩 | `zstd` 默认，`ZRAM=n`、`ZSWAP=n`。此树没有可用的 Zstd 异步 `acomp` 驱动；软件异步由私有 workqueue 调用同步 `crypto_comp`，并隔离各批次的压缩上下文。普通后台 `kswapd` 保留异步资格；`sc->priority < DEF_PRIORITY - 2` 时改为同步 store。direct reclaim 和 `MADV_PAGEOUT` 原本就是同步；缺页解压不随门控改变。 |

## 早期故障与 kABI

- **匿名回收接线已修复。** 早期 `mm/rmap.c` 的 `try_to_unmap_one()` 漏了五类 reserved 适配：TLB flush、token 条目构造、swapbacked/swapcache 与 lazyfree 分流、获取 token 引用、失败时撤销引用并恢复 PTE。此前预留后的匿名页仍可能落入普通 swap 检查或引用路径，导致回收被跳过。缺失接线已补齐；这个结论不把所有早期黑屏和复位归为同一根因。关 shmem 或只改 zap 步长都未消除当时的异常；大 folio 拆分是排查假说，不是已证实的黑屏根因。
- **swap 编号与结构布局。** `SWP_MEMCOMP` 占一个特殊类型；普通 swap 类型上限减一，PTE marker 与 swap-in error 的编号随之调整。给 `struct swap_info_struct` 加字段曾使无关导出（如 `__i2c_transfer`）的 modversions CRC 漂移，最终为按 swap type 索引的 `swap_memcomp_maps[]`。给 `mm/internal.h` 引入 `<linux/swap.h>` 也曾改变 `list_lru`／`slab_common` CRC；相关 inline helper 放在 `include/linux/memcomp.h`。
- **#69 发布构建验收。** `.config` 与 `vmlinux.symvers` 均和 #68 逐字节相同。相对厂商基线的 10 个 `zstd_*` CRC 变化来自 #52 的 Zstd 1.6.0 升级，#69 未新增。三套模块闸门（vendor_boot 490、vendor_dlkm 439、system_dlkm 60）CRC 不匹配均为 0；既有缺失为 28／28／0。两份 OEM 公钥均进入内核信任列表；`uname -r` 保持 `6.1.157-android14-11-o-gdb34703cc893`，与厂商模块目录一致。模块信任不等于通过原厂 AVB 验证。

## 验证结果与负结果

- **真机**：完整重启后 `boot_completed=1`，Wi-Fi 和移动数据接口正常、629 个模块已加载，观察到 `compressor=zstd`、`async_enabled=1`。128 MiB 匿名页先确认实际压出，再做完整及稀疏回读；两项校验通过。该用例的 `mincore` 仍将压缩页报告为 resident，不能拿它当作实际驻留页数。
- **回归**：#68 的 KUnit 为 131 项（126 通过、5 跳过、0 失败）；#69 新增的回收门控由独立的 QEMU A/B 覆盖，不将 #68 数字记为 #69 的独立重跑。
- **QEMU A/B**：ARM64 TCG、2 vCPU、1 GiB、4 KiB 页；两档均有 512 MiB 目标匿名页，另施加 448 MiB 匿名压力加 64 MiB 文件工作集，或 512 MiB 纯匿名压力。每档做两对反向顺序冷启动。所有轮次逐页校验通过；共同非驻留样本的 P99 降低约 12–30%，P99.9 降低约 17–42%；候选四轮 `async_batches` 均为 0，对照为 2,015–2,244。按验证表计算，忙碌 CPU 时间约增加 0.2–5.9%。这是 QEMU 中的缺页尾延迟与 CPU 时间取舍，不是手机功耗。
- **未采用**：提前归还批内已完成页在 512 MiB 匿名用例有反向退化；`WQ_UNBOUND` 的重复实验方向不一致；`refault-once` 改善部分压力用例，却使顺序回读 P99 退化 23–25%。`MADV_COLD`、`swappiness=20` 与较轻压力未得到稳定收益，或未触发有效回收。
- **仍未覆盖**：应用保活与启动/退出卡顿的 Perfetto 验证、长时间深睡、蓝牙配对、独立移动数据流量、相机/游戏长跑、长期稳定性、真机功耗及温度、原厂 AVB 签名验证。当前版本仅对上述用例作结论。

## 下一阶段：主动回收与前后台协同

这部分尚未实现或验收。先保留 #69 为对照，在独立实验里验证按应用状态和 memcg 选择冷匿名页的主动回收，并对前台切换时的回收让步、压缩预算和直接回读延迟作联合测量。用固定工作集与反向顺序 A/B 分开比较后台留存、前台切换 P99/P99.9、回收进度、CPU 时间、真机功耗和温度；同时检查 LMKD 行为、逐页数据完整性和 kABI，达标后再考虑调整默认策略。
