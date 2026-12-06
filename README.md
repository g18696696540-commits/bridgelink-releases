# BridgeLink OPC Gateway（桥联） · Windows 工业协议数采与 OPC UA 商业网关

[![Release](https://img.shields.io/github/v/release/g18696696540-commits/bridgelink-releases?label=最新版本&color=d97706)](../../releases/latest)
[![Downloads](https://img.shields.io/github/downloads/g18696696540-commits/bridgelink-releases/total?label=累计下载&color=16a34a)](../../releases)
![Platform](https://img.shields.io/badge/平台-Windows%2010%2F11%2FServer%20x64-0284c7)
![Protocols](https://img.shields.io/badge/工业驱动-151%20种全内置-f59e0b)
![License](https://img.shields.io/badge/软件性质-商业专有闭源%20·%20商用须付费-dc2626)

> ### ⚠️ 商业专有软件与付费授权重要声明（Commercial License Notice）
>
> 1. **非开源闭源软件**：**BridgeLink OPC Gateway** 为重庆乾端科技有限公司享有完整自主知识产权的**商业专有闭源软件**。本仓库仅作为官方二进制安装包分发渠道，**不开源、不上传源代码**。
> 2. **评估试用边界**：未导入授权文件时提供自首次运行起 **30 天** 的评估测试期，**仅限非商业性质的技术评估、实验室验证与现场选型打样**。
> 3. **商用必须支付费用**：**任何用于工业生产现场运行、商业集成项目交付、OEM 设备出厂预装或经营性服务的行为，均必须支付许可费用购买正式商业授权**。
> 4. **统一买断定价**：正式商业授权全国统一含税买断价为 **¥5,000 / 套**（单机机器码绑定 · 永久有效 · 零后续年费 · 151 种协议全开 · OPC UA 并发会话不限制）。
> 5. **商务与授权签发**：复制 Studio 内「关于 → 授权许可」中的 16 位机器码，致电或添加同号微信 **`186-9669-6540`**（重庆乾端科技有限公司），付款后 5 分钟内即时签发纯离线激活码或 RSA-SHA256 签名 `.lic` 授权文件。
>
> *Commercial Notice: BridgeLink OPC Gateway is proprietary closed-source software owned by Chongqing Qianduan Technology Co., Ltd. Source code is NOT published. The 30-day unactivated trial is strictly for non-commercial evaluation and testing only. Any production deployment, commercial project delivery, or OEM pre-installation requires purchasing a paid Commercial License (¥5,000 CNY / machine, perpetual buyout, tax included).*

---

## 产品概述

**BridgeLink OPC Gateway（桥联工业网关）** 是一款运行于 Windows 平台的企业级工业数据采集与北向标准发布平台：内置 **151 种工业与 IT 通讯驱动**，将西门子、汇川、三菱、欧姆龙、罗克韦尔 AB、倍福等主流 PLC、电力规约仪表及时序数据库统一汇聚为高性能内存快照，对外发布标准 **OPC UA Server**（默认端点 `opc.tcp://<主机IP>:4840/BridgeLink/Server`，固定锁定 `ns=2`）。

- **BridgeLink Studio**：纯中文桌面可视化组态、5 万点秒开实时监控、通道/设备在线联调与一键脱敏诊断包导出工具。
- **BridgeLink Runtime**：7×24 小时无人值守 Windows 系统服务（开机自启），内置 **DeviceWorker 设备进程隔离沙箱** 与 **90 秒扫描停滞看门狗自愈**。
- **零外部依赖**：安装包自包含 .NET 8 运行时与全部 151 种协议驱动，纯内网隔离车间双击即装即用。

---

## 核心技术特性（v1.5.42 零点位直连与安全加固发行版）

### 1. 全量 151 种工业与 IT 协议驱动（一次买断全开，不拆包收费）

- **主流 PLC 家族**：Siemens S7（200 Smart / 300 / 400 / 1200 / 1500）、S7-200 PPI、汇川全系（H5U / H3U / AM400 / AM600 / AM800 / Easy）、三菱 MELSEC（MC 1E/3E/4E / FX 串口与网口）、欧姆龙（FINS TCP/UDP/Serial · HostLink · NX/NJ CIP）、罗克韦尔 Allen-Bradley（ControlLogix / CompactLogix EtherNet/IP CIP · DF1）、倍福 Beckhoff TwinCAT ADS、LS XGT、松下 Mewtocol、永宏 Fatek、信捷、GE SRTP、基恩士、横河、安川、发那科机器人等；
- **通用现场总线**：Modbus TCP / RTU / ASCII 及 RTU-over-TCP / ASCII-over-TCP / Modbus Slave（完整支持 `ABCD` / `CDAB` / `BADC` / `DCBA` 字序与 `big` / `little` 字符串字节序，位写内置「读-改-写」防误清保护）；
- **电力能源与楼宇**：IEC 60870-5-101 / 104、IEC 61850 MMS、国标 DL/T 645（1997/2007 电能表）、DNP3、BACnet/IP、SNMP v2c/v3；
- **IT 消息与数据库南向采集**：OPC UA Client、MQTT 3.1.1、AMQP、STOMP、HTTP/JSON、WebSocket、CoAP、MTConnect、Prometheus、MySQL、PostgreSQL、MongoDB、Redis、InfluxDB、TDengine，以及内置离线虚拟波形/内存仿真器。

### 2. 独创「零点位（免建点）物理直连」+ 标准工程标签双引擎

- **免建点直连模式**：仅需建立通道与设备，无需在网关重复录入成千上万条标签，MES / SCADA / 上位机即可通过 `ns=2;s=通道名.设备名.PLC原生地址`（同时兼容 `通道名.地址`、`唯一设备名.地址`、旧版 `ns=1;s=...`、`RegisterNodes` 与 `TranslateBrowsePathsToNodeIds`）直接双向读写与周期订阅；针对汇川（H5U/H3U/AM/Easy）等单连接/空闲自动断连 PLC 内置单连接保护与双缓存失效强制重连，零点位长期静默后首帧直读依然秒回；
- **多语法自动识别**：全面支持 `HR:4055@Float`、`HR:4068,REAL`、`HR:4005,STRING29`、`HR:4005@String(29)`、`DB811,STRING36.30`、`D100@Float` 等动态类型后缀；
- **Kepware 平滑迁移**：支持导入 `.opf` 工程与 CSV 批量点表导入导出，命名空间固定锁定 `ns=2`。

### 3. 单机 5 万点高并发与工业级高可靠守护

- **Scale-2 分片引擎**：O(1) 节点反向索引、批量建订合并与 512 点微批低锁推送，千点扫描 P99 低至 `12.2 ms`；Studio 全量监控采用 80 行可见视口切片刷新，5 万点秒开不卡顿；
- **读写通道物理隔离**：扫描轮询、实时监控与北向下发写值采用独立 I/O 通道调度，高频写值不阻塞周期数采；
- **三重防损与自愈**：工程保存采用原子写 + `.bak` 自动备份 + 大工程（>100 KB）防空覆盖硬锁；内置 90 秒扫描停滞看门狗自动重启恢复。

---

## 评估版与正式商业授权对比

| 授权维度 | Evaluation 评估测试版（未激活） | Commercial 正式商业授权 |
| --- | --- | --- |
| **软件费用** | **¥0**（首次运行起连续 30 天） | **¥5,000 / 套**（全国统一含税买断价，零年费） |
| **商业 / 生产使用许可** | ❌ **严禁商用**（仅限选型测试与售前打样） | ✅ **合法生产车间运行、商业项目交付与 OEM 预装** |
| **授权有效期** | 30 天（重启不续期，期满停止采集） | **永久有效**（单台工控机机器码绑定） |
| **驱动协议范围** | 151 种开放评估 | **151 种全量永久解锁（无拆包收费）** |
| **Tag 与会话容量** | 5,000 Tag · 最多 10 个 OPC UA 会话 | **500 万 Tag 设计上限 · OPC UA 并发会话不限制** |
| **激活方式** | 安装即开启评估计时 | **纯离线激活码** 或 **RSA-SHA256 签名 `.lic` 文件** |
| **发票与原厂支持** | 随包文档与选型咨询 | **增值税发票 · 原厂研发级优先排障与 12 个月缺陷修复** |

---

## 下载与校验说明

请前往 [**Releases 页面**](../../releases/latest) 下载最新发行版二进制包：

| 发布文件 | 用途说明 |
| --- | --- |
| `BridgeLink-Setup-<版本>.exe` | **推荐**：Windows x64 一体化安装程序（含 Studio + Runtime Windows 服务 + DeviceWorker + 托盘程序 + 自包含 .NET 8 运行时），支持直接覆盖旧版平滑升级 |
| `BridgeLink-Setup-<版本>.zip` | ZIP 压缩归档包（内含上述安装程序及商业许可安装说明 `Install.txt`，供企业防火墙或浏览器拦截 `.exe` 下载时使用） |
| `*.sha256` | 对应安装包的 SHA-256 完整性校验值文件 |

下载后可在 PowerShell 中核对 SHA-256 哈希值：

```powershell
Get-FileHash .\BridgeLink-Setup-1.5.42.exe -Algorithm SHA256
```

---

## 运行环境要求

- **操作系统**：Windows 10 / Windows 11 / Windows Server 2016 / 2019 / 2022（64 位 `x64`）；
- **运行依赖**：**无**（自包含发布，无需在目标工控机安装 .NET 运行时）；
- **安装权限**：注册 `BridgeLinkRuntime` 系统服务需管理员权限；支持静默部署参数 `/VERYSILENT /SUPPRESSMSGBOXES /NORESTART`。

---

## 版权与商务联系

- **著作权人**：重庆乾端科技有限公司（Chongqing Qianduan Technology Co., Ltd.）
- **许可协议**：详见随包附带的 [最终用户许可协议（LICENSE-EULA.txt）](./LICENSE-EULA.txt)
- **商业授权采购 / 全国区域代理招商（电话同微信）**：**`186-9669-6540`**

© 重庆乾端科技有限公司 保留所有权利。未经书面商业授权，严禁将本软件用于生产经营或商业交付，严禁反向工程、反编译或规避授权机制。
