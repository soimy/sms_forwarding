# ESP-IDF 6.0 / MbedTLS 4 兼容

## Overview

本仓库 CI 与文档主推 **ESP-IDF 5.5**；本机可用 **ESP-IDF 6.0.x** 编译烧录，但需适配 **MbedTLS 4** 破坏性变更。  
兼容层用 `ESP_IDF_VERSION` 分支，保留 5.x 路径，避免只服务 6.x。

**Core principle:** IDF 6 上 crypto/TLS 以 **PSA** 为准；不要再依赖已 private 的 `ctr_drbg` / 公开 `mbedtls/sha256.h`。

## When to Use

- 编译错误：`mbedtls/ctr_drbg.h: No such file or directory`
- 编译错误：`mbedtls/sha256.h` 找不到（仅 private 路径）
- `sdkconfig.defaults` 出现 unknown kconfig（如 `FREERTOS_PLACE_FUNCTIONS_INTO_FLASH`）— 多为警告，可后处理
- 环境：EIM 安装的 v6.0.1，激活脚本 `~/.espressif/tools/activate_idf_v6.0.1.sh`
- 对比：IDF 5.3.x 过旧会缺 `WIFI_REASON_DISASSOC_DUE_TO_INACTIVITY` / `ESP_NETIF_CAPTIVEPORTAL_URI` 等（工程面向 ≥5.5）

## Version Matrix

| IDF | MbedTLS | 本工程 |
|-----|---------|--------|
| 5.5.x（CI `release-v5.5`） | 3.x | 官方目标 |
| 6.0.x | 4.x + PSA | 可构建（需本文兼容补丁） |
| 5.3.x | 3.x | 部分 API 过旧，不推荐 |

## Changes (code)

### 1. SMTP STARTTLS — `components/idf_push/idf_push.cpp`

| IDF 5.x | IDF 6.x |
|---------|---------|
| `mbedtls_ctr_drbg_*` + `mbedtls_entropy_*` | 删除本地 DRBG；PSA 全局 RNG |
| `mbedtls_ssl_conf_rng(...)` | **已移除**；勿调用 |

用 `#if ESP_IDF_VERSION < ESP_IDF_VERSION_VAL(6, 0, 0)` 包住 5.x 路径。

### 2. OTA SHA-256 — `components/idf_web/idf_web.cpp`

- 原：`mbedtls/sha256.h` + `mbedtls_sha256_*` 流式 API  
- 现：`mbedtls/md.h` + `mbedtls_md_*`（`MBEDTLS_MD_SHA256`）  
- 两边版本通用，避免 private header

### 3. Config — `components/idf_config/idf_config.cpp`

- 补 `#include <cstring>`（`timing_safe_equals` 用 `strlen`）

## Build / Flash (macOS + EIM 6.0.1)

```bash
source ~/.espressif/tools/activate_idf_v6.0.1.sh
cd <repo>
idf.py -B build/idf -D "SDKCONFIG=build/sdkconfig" set-target esp32c3
idf.py -B build/idf -D "SDKCONFIG=build/sdkconfig" build
idf.py -B build/idf -D "SDKCONFIG=build/sdkconfig" -p /dev/cu.usbmodemXXXX flash monitor
```

不要用系统 `python3` 直接 `source $IDF_PATH/export.sh` 若 venv 指向未安装的 `idf6.0_py3.14_env`；EIM 的 activate 脚本已绑好  
`IDF_PYTHON_ENV_PATH=~/.espressif/tools/python/v6.0.1/venv`。

## Verified

- 目标：ESP32-C3，App ~1.2MB，OTA 双槽余量约 27%
- 启动：WiFi / HTTP / 模组 AT / 短信 PDU 正常
- 分支参考：`fix/esp-idf-v6-mbedtls` / `dev`（提交信息 conventional：`fix(idf): support ESP-IDF 6.0 / MbedTLS 4...`）

## Common Mistakes

| 误判 | 现实 |
|------|------|
| 只装 6.0 却对齐 5.3 文档 | 工程要 5.5+ API；6.0 另有 MbedTLS 4 |
| 强行 include private `ctr_drbg.h` | 升级即碎；走 PSA / 版本分支 |
| 忽略 STARTTLS 仍用 conf_rng | 6.0 链接/编译失败或行为未定义 |
| 手改 `code/web_assets.*` | 应改 `code/web_src/` 后跑 `build_web_assets.py` |

## Keywords

`ESP-IDF` `v6.0.1` `MbedTLS 4` `PSA` `ctr_drbg` `mbedtls_ssl_conf_rng` `sha256` `mbedtls_md` `STARTTLS` `OTA` `esp32c3` `EIM` `activate_idf_v6.0.1`
