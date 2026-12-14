在现代数据中心服务器底层架构中，**PFR（Platform Firmware Resilience，平台固件弹性）** 相当于整台服务器的**“安检总闸与硬件保镖”**，它位于 **BMC** 和 **BIOS** 的最前端。

## 一、 PFR、BMC 和 BIOS 的层级与控制关系

三者构成了服务器启动与安全防护的**信任根（Root of Trust, RoT）链条**：

| 组件 | 硬件载体与定位 | 启动顺序与职责 |
| :--- | :--- | :--- |
| **PFR（信任根）** | 独立的安全芯片或板载 **CPLD / FPGA**（内置不可篡改的硬件级密钥与状态机） | **第 1 顺位上电运行**。在主板上电瞬间最先接管控制权，拦截并校验 BMC 和 BIOS 的 SPI Flash 镜像签名，同时在运行期过滤非法总线写入。 |
| **BMC（带外管家）** | 独立的管理处理器（如 ASPEED AST2600）及其专属 SPI Flash | **第 2 顺位释放复位**。只有当 PFR 校验 BMC 镜像签名通过后，PFR 才会释放 BMC 的复位信号（Reset），允许 BMC 启动并接管风扇、电源及带外管理。 |
| **BIOS / UEFI（主机固件）** | 主板 PCH/CPU 挂载的 BIOS SPI Flash | **第 3 顺位释放复位**。当 BMC 就绪且 PFR 校验 BIOS 镜像完整无篡改后，PFR 才会允许 CPU 上电并从 BIOS Flash 读取指令开始自检（POST）。 |

> **物理连线机制（SPI Mux 多路复用）**：在硬件电路上，BMC Flash 和 BIOS Flash 的 SPI 总线并不是直接连给 BMC 或 CPU 的，而是**先经过 PFR 芯片内部的多路开关（Mux）**。PFR 没点头之前，CPU 和 BMC 根本摸不到自己的 Flash 芯片。

## 二、 为什么说“PFR 锁住，机器就起不来了”？

在服务器 SIT 测试、固件研发或产线刷机时，遇到“PFR 锁住（Lockdown / Auth Fail / Recovery Exhausted）”导致整机不开机或黑屏无串口输出，主要由以下 **4 个硬件级阻断机制**导致：

1. **硬件级复位信号被死锁（Hold in Reset）**：PFR 检测到当前 Active（活动区）的 BIOS 或 BMC 镜像**签名校验失败**（如刷了未签名的 Debug 版固件、签名密钥不匹配或刷写中途断电），且 Recovery（备份恢复区）也校验失败或禁止回滚时，PFR 状态机会进入 **Lockdown**，死死拉住 BMC 或 CPU 的 `Reset` 引脚不放。
2. **SPI 总线写保护与指令过滤（SPI Filtering）**：在未解锁或未进入制造模式的情况下，强行用 `flashrom` 直接擦写受保护的 PFM 签名清单区，PFR 会立刻拦截写入并触发安全告警锁定。
3. **SVN（安全版本号）防回滚机制触发**：PFR 内部有一个只增不减的非易失计数器（SVN）。若试图将 BIOS 或 BMC **降级刷回旧版本**且低于当前 SVN，PFR 会判定为降级攻击并直接锁死启动。
4. **Provisioning（密钥烧录）状态不一致**：已完成正式密钥烧录的主板若刷入带测试密钥（Test Key）的固件，两者密钥链无法对齐，PFR 会永久拒绝引导该固件。

## 三、 遇到“PFR 锁住”的常规排查与恢复思路

* **读取 PFR 状态码 / 观察 LED**：通过主板调试接口或 BMC 读取 PFR 状态寄存器（`Major/Minor Error Code`），确认具体是 BMC 还是 BIOS 校验失败。
* **物理编程器全片烧录**：断电后使用外部 SPI 烧录器（如 Dediprog）夹住对应 Flash 芯片，刷入**签名完整且包含正确 PFM 与 Recovery 分区的全片镜像（Full Image）**。
* **检查制造模式跳线**：部分研发阶段的主板提供硬件跳线（如 `PFR_BYPASS` 或 `MFG_MODE`），短接后可临时绕过签名校验以恢复刷机。
