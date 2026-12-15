# Linux 6.1.157 / SM8650 补丁顺序

本目录对应 **Pulse Stable 1215** 的 OKI 6.1.157 / SM8650 移植实现。验证范围仅限该厂商内核树，不宣称兼容其他厂商内核或原生 GKI。

## 补丁列表与分层

| 补丁 | 所属层 | 内容 |
|---|---|---|
| `0002-6.1-swap-entry-type.patch` | Memcomp 核心移植 | 特殊 swap entry 类型与编号 |
| `0003-6.1-memcomp-port.patch` | Memcomp 核心移植 | Memcomp 核心及 6.1 MM 路径接线 |
| `0004-6.1-kunit-compat.patch` | Memcomp 核心移植 | 6.1 KUnit 兼容层 |
| `0005-6.1-sync-batch-execution.patch` | 执行架构优化 | 同步批量执行、共享 reclaim context、尾批/部分批、失败回滚、PGSTEAL 补记、主动回收控制器；移除软件 workqueue 异步、异步 KUnit 与不可达硬件 acomp 池 |
| `0006-oplus-6.1-kmi-compat.patch` | Oplus 专属 KMI 兼容层 | 恢复 `scan_control` 128 B 布局、回收/MGLRU tracepoint、`isolate_folio` 和 `ufshcd_dealloc_host` 导出 |

拆分 `0006` 的目的是把 Oplus 厂商适配与 Memcomp 核心移植分开，降低耦合、便于后续审查和评估迁移；当前没有完成其他厂商树或原生 GKI 的验证，不要把它当作通用层直接套用。

## 应用方式

从匹配的 OKI 6.1.157 厂商 `kernel/common` 干净树开始，在本目录执行：

```sh
set -e
for patch in 0002-*.patch 0003-*.patch 0004-*.patch 0005-*.patch 0006-*.patch; do
    git apply --check "$patch"
    git apply "$patch"
done
```

如果仓库使用 Windows `core.autocrlf`，先确认补丁为 LF 或去除 CR 后再应用，避免误报行尾不匹配。旧 `0005-6.1-batch8-execution.patch` 已移除，不能与新补丁叠加。

## 最终行为

- 默认逐页同步；可在配套 Addon 中手动切换 8 页同步批量，启动参数 `memcomp.sync_batch_pages=8` 仅设置上限。
- `0005` 统一页级与批量路径的共享回收上下文、尾批/部分批、失败回滚与 PGSTEAL 补记，并保留原生主动回收控制器。
- 兼容节点表现为 `async_enabled=unavailable`、`exec_mode=async` 返回 `EOPNOTSUPP`、`async_proactive` 固定 `0`。
- `memcomp_deferred` 为 208 B；`scan_control` 保持 128 B，避免破坏当前厂商树 KMI。

## 验证摘要

在干净基线上顺序重放 `0002`–`0006` 均通过。重放后除原发布包中已有的 `mm/vmscan.c.pre-*` 备份文件及不相关 KUnit `test_data` 样例文件外，源码与 Stable 1215 一致。AFDO 与 ThinLTO 编译通过；KUnit 为 460 通过、0 失败、17 跳过；QEMU 覆盖逐页同步、8 页批量、8 页尾批、32 页回归和 page↔batch 切换，回读全部通过。

详细说明、构建校验和限制见仓库根目录 [`PORTING-6.1.md`](../../PORTING-6.1.md) 与 [`README.md`](../../README.md)。
