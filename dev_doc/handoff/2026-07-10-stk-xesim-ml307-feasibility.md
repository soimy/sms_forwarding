# Xesim STK 机内切号 / 列号 — ML307 可行性

## Overview

在 **ESP32-C3 + ML307 + Xesim X2 Pro** 上，**机内自动 STK 切号/列号目前不可立项为产品能力**。  
公开资料与架构约束下，推荐路径是：**半自动（手机 STK 切号 + 设备当普通 SIM）+ UX/文档**；仅在完成模组 STK AT 探测且结果为正时，才考虑有限原型。

**前置结论**（见 [2026-07-10-esim-xesim-x2pro-ml307.md](./2026-07-10-esim-xesim-x2pro-ml307.md)）：

- 本固件 eSIM 面板 = **SGP.22 ES10c / ISD-R**
- X2 Pro 多号管理 = **卡内 STK + App**，无标准 ISD-R（SELECT → `6A82`）
- **不要**再堆 ES10c 参数去碰 `6A82`

## When to Use

读本文当要决定：

- 是否做「网页里切换 Xesim channel」
- 是否立项 STK 原型 / 逆向 Xesim APDU
- 产品文案：eSIM 面板 vs Xesim 用户说明
- **「手机怎么切号 / 是不是 ML307 硬件限制」**

**不要**在未跑完下文「实验清单」前改 `idf_esim` / 新增 STK 业务组件。

## 背景：STK 与 ES10c 不是同一层

```text
ES10c（本固件已有）
  ME → 逻辑通道 → SELECT ISD-R → List/Enable Profile
  需要卡暴露 GSMA Consumer eUICC

STK / USAT（Xesim 路径）
  卡 → proactive（SET UP MENU / DISPLAY TEXT / SELECT ITEM / REFRESH…）
  ME → TERMINAL RESPONSE / ENVELOPE(MENU SELECTION)
  用户在「SIM 卡应用程序 → Xesim」里点 eSIM List → Enable
```

| 维度 | ES10c | Xesim STK |
|------|--------|-----------|
| 标准入口 | ISD-R AID | USAT 菜单（3GPP TS 31.111 / ETSI TS 102 223）|
| 主机角色 | 主动发管理 APDU | 响应 proactive + 回菜单选择 |
| 公开 AT | `CCHO`/`CGLA`/`CSIM`（3GPP） | **无 3GPP 标准 AT**；厂商私有 |
| X2 Pro 实测 | ISD-R `6A82` | 手机 STK 可用 |

Xesim 官方菜单（[STK 使用说明](https://xesim.cc/pages/stk-guide)、[STK Tools](https://xesim.cc/pages/xesim-stk)）：

- eSIM List → 选号 → Enable / Disable / Delete / 改名
- Xesim Info（EID）
- Download（依赖卡内已激活流量；X2 Pro 有 SeedLink）

用户语境「channel」= 列表里一套 eSIM 方案，**不是** ISO 7816 逻辑通道号。

## 手机如何 STK 切 channel（iPhone / Android）

Xesim 切号在卡里是 **STK/CAT applet**，不是系统 LPA→ISD-R。手机整机充当完整 **ME（Mobile Equipment）**，跑标准 **USAT 会话**——不是多了一条神秘「切号 AT」。

```text
开机 / 插卡
  ME 发 TERMINAL PROFILE（声明：支持菜单、显示文本、选菜单项、REFRESH…）
  卡发 proactive：SET UP MENU
  → 系统出现「SIM 卡应用程序 / SIM Toolkit → Xesim」

用户：eSIM List → 某号 → Enable → Accept
  ME 用 ENVELOPE(MENU SELECTION) 和对 SELECT ITEM 的 TERMINAL RESPONSE
  把「用户选了第几项」回给卡
  卡改内部启用 profile，常再发 REFRESH
  基带重读 IMSI/文件 → 重新附着网络
```

| 层 | 手机里谁做 | 作用 |
|----|------------|------|
| UICC 物理 / ISO | 基带 / modem 固件 | 与卡交换 APDU |
| CAT / USAT 引擎 | 基带 + RIL / Telephony | FETCH proactive、TERMINAL RESPONSE、ENVELOPE |
| UI | 「SIM 卡应用程序」/ SIM Toolkit | 把 SET UP MENU 画成菜单；点击 → 菜单选择 |
| 网络恢复 | 基带协议栈 | REFRESH 后重注册 |

| 查找路径（官方） | |
|------------------|---|
| iPhone | 设置 → 蜂窝网络 → SIM 卡 → SIM 卡应用程序 → Xesim |
| 多数 Android | 桌面/工具 → SIM 卡应用；或厂商「USIM 卡应用」 |
| 也可 | Android **Xesim App**（非 ES10c LPA） |

**要点：** 手机能切 = **完整 ME-USAT + 菜单 UI + 与注册栈联调**。Xesim **不公开** 私有 ENVELOPE 表（对比部分 multi-IMSI 卡厂商会公开 `CSIM` 控制字）。

## 本机为何做不到：架构对比（不是「卡只认 iPhone」）

```text
手机：
  [系统 UI] ↔ [Telephony / USAT] ↔ [基带 CAT] ↔ [卡]
                    ↑ 同一台设备闭环

本设备：
  [ESP32 固件] ↔ UART AT ↔ [ML307 模组固件] ↔ [卡]
       ↑ 无系统 STK UI          ↑ 卡接口所有者是模组，不是 ESP32
```

| 能力 | 手机 | 本机（ESP32 + ML307） |
|------|------|------------------------|
| 谁拥有卡接口 | 本机基带 | **模组** |
| USAT 引擎 | 系统 / 基带标配 | 模组内部或有一部分；**极少完整暴露给 MCU** |
| 菜单 UI | 「SIM 卡应用程序」 | 无；Web eSIM 走 **ES10c**，不是 STK |
| 3GPP 标准 STK AT | 不需要（内嵌） | **规范无**标准 STK AT，仅厂商私有 |
| X2 Pro 上 ES10c | 本就不走这条 | 实测 ISD-R → `6A82` |

已证明 ML307 能做：`CSIM` 开逻辑通道、普通 USIM 收短信。  
未证明 / 公开资料未见：把 Xesim 整棵菜单交给主机操作的 STK AT/URC。

## 限制分层：是不是「ML307 硬件限制」？

**不完全是**「ML307 硅片焊死不能碰 STK」。更准确：

| 限制来源 | 卡死什么 | 说明 |
|----------|----------|------|
| **卡（X2 Pro）** | **ES10c 面板** | 无标准 ISD-R；管理面就是 STK/App |
| **模组（ML307 类）** | **机内 STK 产品化**（大概率） | Cat.1 物联网模组常不暴露完整 STK；公开 AT/流程无 STK 章 |
| **主机固件** | 当前无 ME-USAT | 无菜单状态机；eSIM 只做 ES10c |
| **厂商协议** | 「抄手机」捷径 | 无公开 Xesim ENVELOPE；无 3GPP 标准 STK AT |

| 误判 | 现实 |
|------|------|
| 「换支持 eSIM 的模组就能网页切 Xesim」 | Xesim 要的是 **STK ME**，不是更强 ES10c |
| 「Xesim 只认 iPhone 芯片」 | 任意完整 USAT 的 ME（Android STK 同样可） |
| 「CSIM 通了就能当手机 STK」 | 透传 ≠ 完整 ME-USAT；会话/proactive 常属模组 |
| 「纯硬件焊死」 | 卡仍是那张卡；瓶颈是 **产品架构 + 模组是否暴露 STK**，不是焊盘 |

**对外一句话：**  
手机自带 SIM 工具箱协议栈；短信转发器只有模组 AT、没有那套 ME-USAT，所以管不了 Xesim STK 菜单——**架构差异**，不是单纯换天线/改 SELECT 参数能解决。

**换件含义：**

- 换 **带文档化 STK AT 的模组** → 才可能走路径 A（仍要自研菜单 + REFRESH，且绑私有命令）
- 换 **真 Consumer eUICC（有 ISD-R）** → 才对口现有 ES10c 面板（另一类卡，不是 X2 Pro 同款管理模型）

## ML307 STK 能力边界（公开层）

### 已确认

| 项 | 结论 | 依据 |
|----|------|------|
| `AT+CSIM` / 逻辑通道 APDU | **有** | 本机实测：开通道 `019000` |
| `AT+CCHO="<AID>"` | 常 **CME 3** | handoff 已记 |
| ES10c / ISD-R | X2 Pro **无** | SELECT `6A82` |
| 公开「通信流程示例」 | 睡眠/驻网/短信/TCP/IPv6/硬件 | [ML307R 通信流程示例](https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1157/ML307R_ATCommands.pdf) **无 STK 章节** |
| 手册引用的正式文档 | 《AT Commands Reference Guide》《扩展 AT 用户手册》 | 示例 PDF 附录引用；**需向中移/代理商索取全文**，公开 HTML 检索未见 STK |

### 行业事实（非 ML307 专有）

- **GSM 规范没有标准 STK AT**；各家私有，例如：
  - 移远：`AT+QSTK*` 系列
  - SIMCom：`AT+STKTRS` / `AT+STKENVS` 等
  - 华为：`AT^STSF` 等
- 物联网模组常见策略：
  1. **不暴露 STK**（默认静默 TERMINAL PROFILE / 忽略菜单）→ 短信/注册优先  
  2. **私有 STK AT + URC**（适合做菜单代理）  
  3. 仅内部处理部分 proactive（如 REFRESH），**不**给 MCU 菜单

### 推断（待实验证伪）

| 推断 | 若为真的影响 |
|------|----------------|
| ML307 **无**公开/可用 STK AT | 完整机内菜单 **不可产品化** |
| 模组开机已自行完成 TERMINAL PROFILE | MCU 用 `CSIM` 抢 USAT 会话易冲突 |
| 切号后卡发 **REFRESH** | 需模组重读 USIM + 重新附着；本固件要挡 SMS 任务并重建注册 |

**在模组 AT 探测完成前：STK 能力 = 未知，业务代码不得假设存在。**

## 实现路径对比

### 路径 A：模组内置 STK AT（若存在）

```text
模组 CAT 栈 ←→ UICC
     ↕ 私有 AT/URC
ESP32 解析菜单 / 回 TERMINAL RESPONSE / 选菜单项
```

- **前提**：`AT+???` 能开 STK、收 proactive URC、回响应  
- **优点**：符合模组所有权模型，不抢底层 APDU  
- **缺点**：协议厂商私有；文档常 NDA；升级可能改命令  
- **与现有架构**：可挂在 `idf_modem` 互斥 + 专用 worker；切号期间需暂停 `idf_sms` 轮询

### 路径 B：CSIM 透传自建 ME-USAT

```text
ESP32 发 CSIM：TERMINAL PROFILE? / FETCH? / ENVELOPE(MENU SELECTION) / TERMINAL RESPONSE
```

- **理论**：3GPP 定义了 APDU；部分 multi-IMSI 卡厂商会 **公开** 私有 ENVELOPE（如 Super SIM 的 `80C200…`）  
- **Xesim 现实**：**无**公开 APDU/AID/ENVELOPE 表；菜单多级 + Accept 确认 + 可能 BIP/下载  
- **硬障碍**：
  1. 模组可能已占用 CAT，透传被拒或状态错乱  
  2. 逆向 applet = 卡版本敏感、法律/维护风险  
  3. 切号 `REFRESH` 后注册/短信全路径恢复，与「单 owner AT」强耦合  

### 路径 C：半自动（推荐默认）

```text
手机 STK/App 启用目标号 → 插设备 → 当普通 USIM 收短信
换号：拔卡 → 手机切 → 再插（或 CFUN 循环/软重启等注册）
```

- **零协议依赖**；与现有「普通 SIM」路径一致  
- 产品成本主要在 **文档 + eSIM 面板失败文案**

### 路径 D：完整机内切号（产品目标）

= 路径 A 或 B + Web 菜单 + 安全 REFRESH/重注册 + 保号任务联动  

工作量大、可维护性差；**默认不做**。

## 方案对比表

| 方案 | 工作量 | 风险 | 厂商/私有依赖 | 可维护性 | 建议 |
|------|--------|------|----------------|----------|------|
| **0. 不做**（eSIM 面板仅真 eUICC；Xesim 当普通 SIM，文案已有） | 极低 | 极低 | 无 | 高 | **默认基线** |
| **1. 半自动**（文档 + Web 明确「Xesim 请用手机 STK」+ 换号步骤） | 低（0.5–1d） | 极低 | 无 | 高 | **值得做** |
| **2. 有限 STK 探测**（仅 AT 实验脚本/清单，不并入业务） | 低–中（0.5–2d 实验） | 低（只读探测） | 探测是否暴露私有 AT | 中（结果入 handoff） | **值得做**（决策门禁） |
| **3. 原型：模组 STK AT 驱动菜单** | 高（≥2–4w，若 AT 存在） | 中高：URC 与 SMS 冲突、REFRESH 掉线 | **强**（私有 AT） | 低–中 | **仅探测通过后**再议 |
| **4. 完整机内切号 + 列号 + 保号联动** | 很高（月级） | 高：卡固件差异、逆向、注册抖动 | **极强**（Xesim+模组） | 低 | **不推荐** |
| **5. CSIM 逆向 Xesim applet** | 很高且开放式 | 高：SW 不确定、版本碎 | Xesim 非公开 | 极低 | **不做** |

## 与 `idf_modem` 单 owner / 短信的冲突

| 冲突点 | 说明 | 若做 STK 必须 |
|--------|------|----------------|
| `s_at_mutex` 单写 | 所有 AT 经 `idf_modem_send_at` | STK 会话与 CMGL/`CMT` 互斥排队 |
| 短信任务 | URC + 周期 `CMGL` | 切号窗口 **暂停** 读短信/发短信 |
| 长占用 | ES10c 已有后台 job；STK 多轮交互更长 | 必须 worker 化，禁止在 HTTP 处理里跑 |
| REFRESH / 重附着 | IMSI/文件变更 → 模组可能掉网 | 类 eSIM switch 后：等 CPIN/CEREG，必要时 `CFUN`/`MREBOOT` |
| URC 缓冲 4KB | proactive 若以未知 URC 上报 | 需识别并路由，避免冲掉 `+CMT`/`+CEREG` |
| 保号/eSIM 任务 | 现逻辑假设 ES10c profile | Xesim 切号 **不能** 复用 ES10c job 语义 |

结论：即使用路径 A，也是 **新子系统**，不是 `idf_esim` 小改。

## MVP（仅当探测有价值时）

### 建议默认产品 MVP = 方案 1（半自动）

**范围：**

1. 文档：`handoff` + 用户向说明（手机 STK 路径、插设备步骤）  
2. Web：eSIM 面板在 ISD-R/`6A82` 失败时文案指向「工具卡/STK 卡请用手机切换」（已有部分：`卡无标准ISD-R(6A82)...`）  
3. **不**新增切号 API、不逆向、不改 ES10c SELECT

**成功标准：** 用户不再误以为「网页 eSIM 能管 Xesim 多号」。

### 技术探测 MVP = 方案 2（决策门禁，设备仍插 X2 Pro）

**范围：** 仅 AT 终端 / 串口手工或临时诊断，**不合并业务代码**。

**通过标准（任一即可进入「是否立项原型」讨论）：**

- 存在可重复的 STK 使能/菜单查询 AT，且能看到类似 Xesim 菜单项；或  
- 官方《扩展 AT》书面写明 STK 命令集  

**失败标准（保持方案 0/1）：**

- 常见 STK 命令全 `ERROR` / `CME`；无相关 URC；厂商确认无 STK  

## 验证 AT / 实验步骤（设备插 X2 Pro）

> 经 Web **AT 终端** 或 `idf.ps1 monitor` 等价通道。  
> 实验时尽量减少并发：避免同时跑 eSIM 刷新 / 密集 CMGL。  
> **先备份**：确认当前号能收短信（基线）。

### 阶段 0 — 基线（应已通过）

```text
AT
AT+CPIN?
AT+CEREG?
AT+CIMI
AT+CNUM
AT+CSIM=?
AT+CCHO=?
AT+CGLA=?
```

期望：`CPIN READY`；IMSI 为当前启用号（如 giffgaff）；`CSIM` 支持。

### 阶段 1 — STK 相关 AT 探测（核心）

对下列命令逐条试 **test / read / 最小写**（不存在则 `ERROR` 亦为有效结论）：

```text
# 3GPP 无关；厂商私有名汇总探测
AT+STK=?
AT+STK?
AT+STIN=?
AT+STSF=?
AT+STGI=?
AT+STGR=?
AT+MSTK=?
AT+QSTK=?
AT+QSTK
AT^STSF=?
AT^STIN=?
AT+STKTRS=?
AT+STKENV=?
AT+STKENVS=?
AT+STKMENU?
AT+CAT=?
AT+USAT=?
```

若模组支持「命令列表」类扩展，可再试厂商文档中的 list 命令（以《扩展 AT》为准）。

记录表：

| 命令 | 响应 | 备注 |
|------|------|------|
| … | OK / ERROR / +CME | 完整原文 |

### 阶段 2 — 开机 URC 观察（无 STK AT 时仍有意义）

1. `AT+CFUN=0` → 等 OK → `AT+CFUN=1`（或软重启）  
2. 从 `+MATREADY` / `CPIN READY` 起 **抓 30–60s 全部 URC**  
3. 查找是否含 STK/SAT/CAT/`91xx` 相关上报  

| 现象 | 含义 |
|------|------|
| 无任何 toolkit URC | 模组可能静默处理或未实现对外 STK |
| 有 proactive URC 但无应答 AT | 半截能力，需手册 |
| 有完整 STK URC + 文档命令 | 可评估路径 A 原型 |

### 阶段 3 — 可选：CSIM 浅探（**低优先级**，易误导）

目的仅证明「透传仍活着」，**不是** Xesim 菜单逆向：

```text
# 开逻辑通道（已验证路径）
AT+CSIM=10,"0070000001"
# 读返回通道号后关闭（示例 ch=1）
AT+CSIM=8,"00708001"
```

**禁止**在本阶段：

- 再 SELECT 标准 ISD-R 期望非 `6A82`  
- 批量盲扫 AID / 随机 ENVELOPE（可能干扰现网会话）

若未来厂商提供 Xesim ENVELOPE 表，再单独立项。

### 阶段 4 — 对照：手机 STK 仍可用

拔卡 → 手机 STK 确认 eSIM List 仍正常 → 再插回设备。  
证明问题在 **模组/ME 工具链**，不是卡损坏。

### 实验输出应写入

本文件或新 handoff 一节「实测结果 YYYY-MM-DD」：固件版本（`AT+CGMR`）、模组型号（`AT+CGMM`）、命令表、结论（有/无 STK AT）。

## 不做清单（红线）

| 不要做 | 原因 |
|--------|------|
| 再改 ES10c SELECT P2/Le/AID 组合碰 `6A82` | 卡无 ISD-R，已证伪 |
| 把 Xesim「channel」当成 ES10c Profile 列表填进现有 UI | 数据源不存在 |
| 未确认模组 STK AT 前写 `idf_stk` / 改保号切卡逻辑 | 需求与实现双不确定 |
| 逆向 Xesim 私有 APDU 并写死进固件 | 无版本合同、不可维护 |
| 用 `CSIM` 在短信高峰抢占长会话 | 丢短信 / 互斥超时 |
| 假设 `AT+CSIM` 能替代完整 ME-USAT | 会话与 proactive 归属在模组；手机靠整机 USAT 栈，不是裸 CSIM |
| 把「做不到」简单归因为「ML307 硬件焊死」而停止分层排查 | 应分卡/模组暴露/主机栈/协议四层；探测 STK AT 仍有价值 |
| 假设「换 eSIM 模组 = 能切 Xesim」 | Xesim 要 STK ME；真 eUICC 才对口 ES10c |
| 为 X2 Pro 承诺「网页一键切号」 | 公开路径不成立 |
| 把 SeedLink/STK 下载当成设备侧必须能力 | 依赖卡内数据流量 + BIP/浏览器，远超短信转发器范围 |

## 决策建议（可直接勾选）

```text
[ ] A. 放弃机内 Xesim 切号
       → 保持方案 0；可选方案 1 文案

[ ] B. 只做文档 + UX（推荐默认）
       → 方案 1；实验可做可不做

[ ] C. 先做 STK 探测再决定
       → 方案 2 实验清单；通过后再议方案 3

[ ] D. 立项完整机内切号
       → 需：探测通过 + 厂商 STK 文档 + 接受 REFRESH/掉线风险
       → 当前公开信息下 **不建议**
```

**作者建议：** 选 **B**，并行可选 **C** 作为 1 次实验关闭未知项。  
**D 在公开 ML307 资料无 STK、Xesim 无 APDU 规范时，ROI 为负。**

## 相关代码锚点（只读参考，本结论不要求改）

| 区域 | 路径 | 关系 |
|------|------|------|
| ES10c / CSIM 回退 | `components/idf_esim/idf_esim.cpp` | 已有 `6A82` 友好失败；**勿**扩成 STK |
| AT 单 owner | `components/idf_modem/idf_modem.cpp` | `s_at_mutex`；STK 必须经此 |
| eSIM Web job | `components/idf_web/idf_web.cpp` | 异步 job 模式可参考，不可直接复用语义 |
| eSIM 面板 | `code/web_src/panels/sim.html` / `app.js` | 半自动文案落点 |
| ES10c 卡结论 | `dev_doc/handoff/2026-07-10-esim-xesim-x2pro-ml307.md` | 姊妹文档 |

## Keywords

`STK` `USAT` `SAT` `SIM Toolkit` `SIM卡应用程序` `ME` `Mobile Equipment` `TERMINAL PROFILE` `proactive` `SET UP MENU` `TERMINAL RESPONSE` `ENVELOPE` `MENU SELECTION` `REFRESH` `iPhone` `Android` `Telephony` `RIL` `Xesim` `X2 Pro` `ML307` `AT+CSIM` `无标准STK AT` `半自动切号` `架构差异` `不是硬件焊死` `可行性` `idf_modem` `单owner` `6A82` `不做ES10c`
