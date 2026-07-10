# eSIM / Xesim X2 Pro / ML307 结论

## Overview

本固件「本地 eSIM 管理」走 **GSMA SGP.22 ES10c（ISD-R + StoreData）**。  
**Xesim X2 Pro** 的多号管理走 **卡内 STK（SIM Toolkit）+ App**，不暴露标准 ISD-R。  
两者协议不同：在 X2 Pro 上 ES10c 会稳定失败；设备应把该卡当**已启用的普通 USIM** 使用。

**Core principle:** 传输层通了 + `SELECT ISD-R → 6A82` = 卡侧无标准 LPA 接口，不是固件「选 profile 流程断了」。

## When to Use

读本文当出现：

- 网页 eSIM：打开 eUICC 逻辑通道失败 / 查询 eSIM 失败
- AT：`+CME ERROR: 3` / `operation not allowed`（`AT+CCHO`）
- AT：`+CME ERROR: 13` / SIM failure（卡未就绪时）
- APDU：`SW=6A82`（SELECT AID 找不到应用）
- 卡品牌 **Xesim** / 型号 **X2 / X2 Pro**；iPhone「SIM 卡应用程序」切号
- 模组 **ML307** 系列；`AT+CSIM` 能开通道但列 profile 失败

**不要**再为「多试几种 P2/Le」浪费时间，若手测 SELECT 已全是 `6A82`。

## Architecture: 两条互不兼容的路径

```text
本固件 eSIM 面板
  AT+CCHO("<ISD-R AID>")  或  CSIM MANAGE CHANNEL + SELECT ISD-R
  → AT+CGLA / CSIM 发 ES10c (BF2D list / BF31 enable …)
  → 网页 Profile 列表 / 切换

Xesim X2 Pro 官方路径
  手机 STK：设置 → 蜂窝网络 → SIM 卡 → SIM 卡应用程序 → Xesim
  或 Android Xesim App / SIM Toolkit
  → eSIM List → Enable/Disable eSIM
  → 不经过 GSMA ISD-R ES10c
```

| 能力 | 本固件 ES10c | Xesim STK/App |
|------|----------------|---------------|
| 列多 profile | 需要 ISD-R | STK「eSIM List」 |
| 切换 channel | ES10c Enable/Disable | STK Enable/Disable eSIM |
| 读 EID | ES10c GetEuiccData | STK「Xesim Info」 |
| ML307 + X2 Pro 实测 | SELECT → **6A82** | 手机上可用 |

## Diagnosis Decision Tree

```text
1. AT+CPIN? 是否 READY？
   否 → 卡未就绪 / 接触 / 无启用业务 profile（CME 13 常见）
   是 → 继续

2. AT+CSIM=10,"0070000001" 是否 +CSIM:…,"…9000"？
   否 → 模组 APDU 透传异常，查模组固件
   是 → 逻辑通道可用，继续

3. SELECT 标准 ISD-R：
   AT+CSIM=42,"01A4040010A0000005591010FFFFFFFF8900000100"
   SW=6A82 → 卡无标准 ISD-R（Xesim 类工具卡典型）
   SW=9000/61xx → 可走 ES10c，查固件解析/列表逻辑
   SW=6E00 → CLA/通道编码问题
   CME operation not allowed → 换 CSIM/CGLA 传输（见实现）

4. 普通短信/注册是否正常？
   是 → 当前启用的 USIM 可用；仅本地 ES10c 管理不可用
```

## Quick Reference: 错误码

| 码 / 现象 | 含义 | 下一步 |
|-----------|------|--------|
| CME **3** operation not allowed | 模组拒绝该 AT（常见：禁止 `CCHO+AID`） | 用 CSIM MANAGE CHANNEL + SELECT |
| CME **13** SIM failure | 卡故障/未就绪 | 等 CPIN READY；上电后再查 |
| CME Incorrect parameters | 部分 ML307 不接受 case4 CSIM（带 Le） | SELECT 不要加 Le=00 |
| SW **6A82** | 应用/文件不存在 | **停**；卡无 ISD-R，勿再改 P2 死磕 |
| SW **6E00** | CLA 不被接受 | 调整通道 CLA / CGLA vs CSIM |
| SW **6985** | 策略拒绝 | 卡策略 / 状态不允许 |
| SW **9000** / **61xx** | 成功 | 继续 ES10c |

标准 ISD-R AID（本固件常量）：

```text
A0000005591010FFFFFFFF8900000100
```

## ML307 实测要点

设备：ESP32-C3 + ML307；卡：Xesim X2 Pro（业务号示例 giffgaff IMSI 23410…）。

| 命令 | 结果 |
|------|------|
| `AT+CCHO=?` / `AT+CGLA=?` / `AT+CSIM=?` | 支持 |
| `AT+CCHO="A0000005591010FFFFFFFF8900000100"` | **CME operation not allowed**（CFUN=1/4 皆然） |
| `AT+CSIM=10,"0070000001"` | **`019000`** 通道 1 打开 |
| SELECT ISD-R（CSIM/CGLA，P2=00/0C） | **一律 `6A82`** |
| 关通道 `AT+CSIM=8,"00708001"` | 可能 ERROR（通道已关/状态），次要 |

结论拆分：

1. **模组**：禁止 CCHO 带 AID 选应用；**CSIM 开通道可用** → 固件需 CSIM 回退（已实现）。
2. **卡**：无标准 ISD-R → **ES10c 本地管理不可用**（产品边界，非 bug）。

## 固件实现位置

- 组件：`components/idf_esim/idf_esim.cpp`
- 会话：`EsimApduSession`
  - 优先 `CCHO+AID`
  - 回退：裸 `CCHO` + SELECT
  - 再回退：`CSIM MANAGE CHANNEL` + 多组合 SELECT + `CGLA`/`CSIM` 发 APDU
- 友好失败文案（全 6A82 时）：卡无标准 ISD-R，可作普通 SIM，不支持本机 ES10c 列号/切号
- Web 任务：`components/idf_web/idf_web.cpp`（`/esim` 异步 job）
- 日志环单行上限 **192**（`idf_logbuf`）：错误串必须短单行，否则 UI 日志截断

## Xesim X2 Pro 产品事实

官方（[xesim.cc](https://xesim.cc/)）：

- 实体卡存多套 eSIM 方案（标准约 15 / 大容量约 30）
- **X2 Pro**：无限下载次数 + 预装 **SeedLink**（方便 iPhone 卡内下号）
- iPhone 管理：**设置 → 蜂窝网络 → SIM 卡 → SIM 卡应用程序 → Xesim**
- STK：eSIM List / Enable-Disable / 改名 / 删除 / Info(EID) / Download
- 文档：[STK 使用说明](https://xesim.cc/pages/stk-guide)、[STK Tools](https://xesim.cc/pages/xesim-stk)

「channel」在用户语境 = STK 列表里的一套 eSIM 方案，**不是** ISO 7816 逻辑通道号（逻辑通道只是 APDU 传输层）。

## 手机为何能切号、设备为何不能（摘要）

手机（iPhone/Android）整机是完整 **ME-USAT**：

```text
TERMINAL PROFILE → 卡 SET UP MENU → 「SIM 卡应用程序 → Xesim」
用户点 eSIM List / Enable → ME 回 ENVELOPE / TERMINAL RESPONSE
卡改启用 profile → 常 REFRESH → 基带重注册
```

本设备是 **ESP32 ↔ AT ↔ ML307(拥有卡) ↔ UICC**，没有系统 STK UI，Web 面板只做 **ES10c**。

| 限制层 | 卡死什么 |
|--------|----------|
| 卡 X2 Pro | ES10c（无 ISD-R → `6A82`） |
| 模组 ML307 类 | 大概率不暴露主机侧 STK AT（待探测；非「焊死不能 APDU」） |
| 主机固件 | 无 ME-USAT 菜单栈 |
| 协议 | Xesim 无公开 ENVELOPE；3GPP 无标准 STK AT |

**不是**「Xesim 只认 iPhone」。**也不等于**「换 eSIM 模组就能网页切 Xesim」。  
完整架构对比、方案表、探测清单 → [STK 可行性](./2026-07-10-stk-xesim-ml307-feasibility.md)。

## 推荐使用方式（短信转发器）

```text
1. 在 iPhone/Android 用 STK 或 Xesim App 启用目标 eSIM
2. 将卡插入设备，等待 CPIN READY / 注册 / 短信
3. 本机当普通 SIM：收发短信、转发、保号均可
4. 需要换号：拔卡 → 手机 STK 切换 → 再插回（或模组软重启后重注册）
```

**不要期望** 网页 eSIM 面板列出/切换 Xesim 多号。

## Common Mistakes

| 误判 | 现实 |
|------|------|
| 「CCHO 失败所以模组不支持 eSIM」 | 可能只是禁止 CCHO+AID；先测 CSIM 开通道 |
| 「再改 P2/Le 就能过 6A82」 | 6A82 是 AID 不存在，不是参数微调问题 |
| 「固件缺 profile 选择 UI」 | UI 有；卡无 ES10c 数据源 |
| 「Xesim 和 SGP.22 Consumer eUICC 一样」 | 管理面是 STK/App，不是手机系统 LPA→ISD-R |
| 「做不到只因 ML307 硬件焊死」 | 主因是无 ME-USAT 架构 + 模组常不暴露 STK；CSIM 仍可透传 |
| 「换 eSIM 模组 = 能切 Xesim」 | Xesim 要 STK ME；真 eUICC 才对口 ES10c |
| 在 ML307 上实现完整 STK 菜单自动化 | 无公开标准、依赖模组 STK 能力；见 STK 可行性 handoff |

## Red Flags — 停止无效尝试

- SELECT 手测已全 `6A82`，仍在改固件 SELECT 组合
- 未确认 `CPIN? READY` 就断定 eSIM 坏了
- 把「能收短信」等同于「能 ES10c 列号」
- 日志被截成 `SELECT ISD-` 却不跑 AT 终端取完整 SW

## 若未来要支持 Xesim 机内切号

另立需求，**不要**继续堆 ES10c。完整可行性、方案对比、实验清单与红线见：

→ [2026-07-10-stk-xesim-ml307-feasibility.md](./2026-07-10-stk-xesim-ml307-feasibility.md)

摘要：手机靠完整 ME-USAT 菜单切号；本机无该栈。公开 ML307 资料未见 STK AT；默认可行性 **不支持机内切号**；推荐半自动（手机 STK）+ 可选 AT 探测；真·Consumer eUICC 才是本面板目标卡型。

## Keywords

`eSIM` `eUICC` `ES10c` `ISD-R` `A0000005591010` `AT+CCHO` `AT+CCHC` `AT+CGLA` `AT+CSIM` `MANAGE CHANNEL` `6A82` `CME ERROR 3` `operation not allowed` `CME ERROR 13` `ML307` `Xesim` `X2 Pro` `SeedLink` `STK` `USAT` `ME` `SIM Toolkit` `SIM卡应用程序` `eSIM List` `profile` `channel` `架构差异` `giffgaff` `idf_esim`
