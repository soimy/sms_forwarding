# Handoff 文档

给后续开发者 / Agent 的**可检索结论**，不是会话流水账。

撰写约定（对齐 superpowers `writing-skills` 原则）：

- **触发优先**：开篇说明「什么症状该读这篇」
- **可扫读**：表格、决策步骤、红线；少叙事
- **关键词覆盖**：错误码、模组名、卡品牌、AT 命令
- **结论可执行**：写清「能做什么 / 不要再试什么」
- **禁止**：无复现价值的时间线故事

| 文档 | Use when… |
|------|-----------|
| [2026-07-10-esim-xesim-x2pro-ml307.md](./2026-07-10-esim-xesim-x2pro-ml307.md) | eSIM 面板失败、CCHO/CSIM、`6A82`、Xesim/X2 Pro、STK 切号、ML307 逻辑通道；手机为何能切/设备不能（摘要） |
| [2026-07-10-stk-xesim-ml307-feasibility.md](./2026-07-10-stk-xesim-ml307-feasibility.md) | 机内 Xesim STK 可行性、手机 ME-USAT 切号原理、是否 ML307 硬件限制、方案对比、AT 探测、红线 |
| [2026-07-10-esp-idf-v6-mbedtls.md](./2026-07-10-esp-idf-v6-mbedtls.md) | ESP-IDF 6 编译失败、MbedTLS 4、`ctr_drbg`、`sha256.h` missing、STARTTLS/OTA |

命名约定：`YYYY-MM-DD-<topic-slug>.md`（日期为结论落盘日）。
