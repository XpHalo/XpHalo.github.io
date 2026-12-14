在更新 AMD 或 Intel 架构服务器 BIOS 固件时，若底层 ABL 初始化（如 `ABL General ABL Complete Completed`）通过后系统卡死在 DXE 阶段并输出如下断言：

```text
[PcdDxe]: ASSERT: (GetSize == DxePcdGetSize (TokenNumber + 1)) || (GetSize == 0)
```

## 核心原因分析

1. **NVRAM 变量偏移冲突**：SPI Flash 中的 NVRAM 区域残留了旧版固件变量，新版本 BIOS 的 PCD 数据结构与旧变量发生偏移冲突，导致 DXE 驱动断言失败。
2. **刷机参数未清除配置**：使用刷写工具时勾选了“保留 NVRAM（Preserve NVRAM）”导致旧参数未被擦除。

## 自救与恢复方法

* **整机完全断电冷重启**：执行整机完全掉电（如 OpenBMC 下的 `wedge_power.sh reset -s` 或拔掉电源线放电），短接主板 `CLR_CMOS` 跳线。
* **强制覆盖重刷 BIOS**：通过 BMC 带外工具（如 `flashrom` 或带外升级接口）重刷完整 BIOS 镜像，刷写时务必取消勾选保留配置选项。
