服务器 **SIT（System Integration Test，系统集成测试）** 的核心工作是验证整机在集成状态下（硬件 + BIOS + BMC + OS + 驱动）的功能完整性、性能基准以及长期压力稳定性。

## 一、 编程语言要求：Shell 与 Python 都要会吗？

**结论：两个都必须会，但分工和深度要求不同。**

* **Shell（必备基础，要求熟练）**：直接操作 Linux 底层命令、拉起压测工具、批量巡检、文本日志过滤（`grep` / `awk` / `sed`）及后台进程监控。需熟练掌握循环、条件判断、管道重定向及状态码（`$?`）捕获。
* **Python（自动化进阶，掌握常用库）**：对接自动化测试框架（如 `pytest`）、解析 YAML/JSON 配置、通过 SSH / Redfish / IPMI 并发控制多台测试机并自动生成报告。重点掌握 `subprocess`、`paramiko`、`requests` 和 `re` 模块。

## 二、 核心测试部件与 OS 下常用诊断压测工具

| 测试模块 | 重点关注指标与异常现象 | OS 下常用诊断与压测工具 |
| :--- | :--- | :--- |
| **CPU** | 核心/线程数、主频与睿频、功耗墙降频（Throttle）、MCE 硬件报错 | `lscpu`、`dmidecode -t processor`、`stress-ng`、`linpack`、`turbostat`、`rasdaemon` |
| **内存（Memory）** | 容量与插槽拓扑、运行频率/通道数、CE 与 UE ECC 错误 | `dmidecode -t memory`、`numactl --hardware`、`memtester`、`stream`、`edac-util` |
| **硬盘与存储** | 认盘数量、PCIe 协商速率/宽度（是否降速）、SMART 健康度、IOPS 带宽 | `lsblk`、`lspci -vvv`（查 `LnkSta`）、`nvme-cli`、`smartctl`、`storcli`、**`fio`** |
| **网卡与互联** | Link Up/Down 状态、协商速率（25G/100G/400G）、光模块温光功率 | `ethtool`（`-i` / `-m` / `-S`）、`ip link`、**`iperf3`** |
| **GPU / PCIe 卡** | PCIe 拓扑枚举、显存与算力稳定性、温度与 ECC 计数 | `lspci -t`、`nvidia-smi`（及 `dcgmi`）、`amd-smi` |
| **散热与电源** | 风扇调速策略（FSC）、进出风口温度、冗余电源切换与功耗 | `ipmitool sensor` / `sdr`、`sensors`（`lm-sensors`） |

## 三、 BIOS 与 BMC 必备知识

* **BIOS 关键设置**：UEFI/Legacy 启动模式、PXE 引导、Secure Boot 开关、超线程（HT/SMT）、虚拟化（VT-x / SR-IOV / IOMMU）、C-State/P-State 节能策略、PCIe 拆分（Bifurcation）、串口重定向（Console Redirection）以及开机自检 POST Code 排错。
* **BMC 带外管理**：熟练使用 `ipmitool` 进行远程上下电（`chassis power cycle`）、查看系统事件日志（`sel elist`）、传感器监控以及 SOL 串口重定向；了解现代服务器常用的 **Redfish API** 与固件带外升级流程。

## 四、 脚本编写核心实战场景

1. **整机组合烤机脚本（Burn-in）**：并发拉起 `stress-ng`（CPU/内存）+ `fio`（全盘读写）+ `iperf3`（网卡打流）运行 12~48 小时，定时采集温度、频率与硬件错误计数。
2. **重启压力测试（Reboot / AC / DC Cycle）**：循环重启 100~500 次，每次启动后自动比对 CPU 核数、内存容量、硬盘/网卡数量与 PCIe 协商速率，校验 `dmesg` 与 BMC SEL 是否存在新增报错。
3. **硬件配置与固件版本自动核对**：一键收集整机各部件型号、SN 及固件版本（BIOS / BMC / NIC / NVMe FW），与 BOM 清单比对并输出自动化测试报告。

> **学习路线建议**：先在 Linux 终端把上述基础查询与压测命令逐一敲熟；再用 Shell 写出硬件巡检与 Reboot 50 次循环比对脚本；最后进阶用 Python + pytest 实现多机远程自动化与报告输出。
