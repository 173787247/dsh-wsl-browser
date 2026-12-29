# dsh-wsl-browser

> **DSH 0.4.1-alpha.1：** 已适配 DeepSeek Harness `0.4.1-alpha.1`（`engines.dsh: ^0.4.1-alpha.1`）。
> **套件安装：** 见 [dsh-wsl-kit](https://github.com/173787247/dsh-wsl-kit)。推荐 `KIT_SET=daily` | `llm` | `github` | `full`。故障树：[TROUBLESHOOTING.zh.md](https://github.com/173787247/dsh-wsl-kit/blob/master/docs/TROUBLESHOOTING.zh.md)。


DeepSeek Harness 工具：**`win_open_url`** — 从 WSL 用 **Windows 默认浏览器** 打开 `http` / `https` URL。

属于 **[dsh-wsl-kit](https://github.com/173787247/dsh-wsl-kit)**。

[English → README.md](./README.md)

## 在套件里的位置

用 Windows 默认浏览器打开 http(s) 链接。不在 WSL 里把页面抓下来。

```mermaid
flowchart LR
  agent["WSL 里的 dsh"] --> tool["win_open_url"] --> win["Windows 默认浏览器"]
```

整套关系图和版本快照：[dsh-wsl-kit 中文说明](https://github.com/173787247/dsh-wsl-kit/blob/master/README.zh.md)。本插件是 **0.1.0**（daily，也在 llm）。不要把那份总表抄进本 README。


---
## 兼容性

| 项 | 值 |
|----|----|
| **插件** | `dsh-wsl-browser` **0.1.0** |
| **最低 dsh** | ≥ **0.4.1-alpha.1**（Windows 中继 `:3081` 一次性 `?token=`） |
| **最新验证** | 以 [dsh-wsl-kit 兼容性](https://github.com/173787247/dsh-wsl-kit#compatibility-2026-09) 为准（当前 **`0.4.1-alpha.1`**）— 套件唯一真源 |
| **套件档位** | `daily`（亦含于 `github` / `full`；fetch+net 亦在 `llm`） |
| **云端 Flash** | settings / `llm-deepseek` 使用 **`deepseek-flash`**（V4.1 Flash）；本插件不配置模型 id |
| **Agent Teams** | dsh rc.2 由核心支持（具名子代理 + 共享任务板）；旧实验 profile 已退役。本插件不依赖 |

套件版本地板：[`check-plugin-versions.sh`](https://github.com/173787247/dsh-wsl-kit/blob/master/scripts/check-plugin-versions.sh)。故障树：[TROUBLESHOOTING.zh.md](https://github.com/173787247/dsh-wsl-kit/blob/master/docs/TROUBLESHOOTING.zh.md)。

## 为什么需要

在 WSL 起的服务（`http://127.0.0.1:3080`、文档站点等）应在你已经工作的 Windows 侧打开。仅允许 `http`/`https`（不允许 `file:`）。

若 localhost 转发失败，结果里可能提示改用当前 WSL IP；更深诊断见 [dsh-wsl-port](https://github.com/173787247/dsh-wsl-port)。

## 工具

| 参数 | 是否必填 | 含义 |
|------|----------|------|
| `url` | 是 | `http://` 或 `https://` URL |

## 安装

```sh
dsh plugin --profile web add github:173787247/dsh-wsl-browser
```

## 配置

```yaml
- id: dsh-wsl-browser
  name: dsh-wsl-browser
  config:
    timeoutMs: 15000
```

## 测试

```sh
npm test
```

## 许可

MIT
