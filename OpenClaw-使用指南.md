# OpenClaw 使用指南

> 整理日期：2026-02-15
> OpenClaw 版本：2026.2.14
> 官方文档：https://docs.openclaw.ai

---

## 目录

- [一、OpenClaw 是什么](#一openclaw-是什么)
- [二、会话管理](#二会话管理)
- [三、斜杠命令](#三斜杠命令)
- [四、Skills 技能系统](#四skills-技能系统)
- [五、API 服务配置](#五api-服务配置)
- [六、图片分析配置](#六图片分析配置)
- [七、MCP 支持说明](#七mcp-支持说明)
- [八、配置文件完整示例](#八配置文件完整示例)
- [九、常见问题](#九常见问题)
- [十、理解工具与模型的关系](#十理解工具与模型的关系)
- [十一、定时任务（Cron）](#十一定时任务cron)
- [十二、OpenClaw 内置能力全览](#十二openclaw-内置能力全览)

---

## 一、OpenClaw 是什么

### 1.1 本质

OpenClaw 是一个 **AI 网关/代理**，它的作用是：

1. **桥梁作用**：连接聊天平台（飞书、WhatsApp、Telegram 等）和 AI 模型
2. **统一接口**：让你可以通过日常聊天工具与 AI 对话
3. **会话管理**：维护对话上下文、用户配对、权限控制等

### 1.2 工作原理

```
用户 (飞书/WhatsApp/Telegram)
        ↓ 发送消息
    OpenClaw Gateway
        ↓ 转发请求
    AI 模型 (Claude/GPT/MiniMax 等)
        ↓ 返回回复
    OpenClaw Gateway
        ↓ 转发回复
用户 (飞书/WhatsApp/Telegram)
```

**重要理解**：OpenClaw 本身不是 AI，它只是一个"网关"。你在飞书中对话的实际上是你配置的 AI 模型。

### 1.3 两套命令体系

| 类型 | 使用场景 | 示例 |
|------|----------|------|
| **斜杠命令** (`/xxx`) | 在聊天中直接使用 | `/reset`, `/model`, `/help` |
| **终端命令** (`openclaw xxx`) | 在服务器终端使用 | `openclaw skills list`, `openclaw configure` |

---

## 二、会话管理

### 2.1 对话上下文

OpenClaw 的对话**是有上下文的**，不是每次都是新对话。与同一个用户的私聊会保持上下文连续性。

### 2.2 开始新对话

在聊天中发送：

```
/reset
```

或者带模型参数：

```
/new claude-opus-4-5
```

### 2.3 自动重置策略

在配置文件中设置：

```json
{
  "session": {
    "dmScope": "per-channel-peer",
    "reset": {
      "mode": "daily",
      "atHour": 4,
      "idleMinutes": 120
    }
  }
}
```

| 参数 | 说明 | 可选值 |
|------|------|--------|
| `mode` | 重置模式 | `daily`（每日）/ `idle`（闲置后）/ `manual`（手动） |
| `atHour` | 每日重置时间 | 0-23（小时） |
| `idleMinutes` | 闲置多久后重置 | 分钟数 |

---

## 三、斜杠命令

### 3.1 常用命令一览

#### 基础命令

| 命令 | 功能 |
|------|------|
| `/help` | 显示帮助信息 |
| `/commands` | 列出所有可用命令 |
| `/status` | 显示当前状态（模型、用量等） |
| `/whoami` 或 `/id` | 显示你的用户ID |

#### 会话控制

| 命令 | 功能 |
|------|------|
| `/reset` 或 `/new` | 重置对话，开始新会话 |
| `/new <模型名>` | 重置并切换到指定模型 |
| `/stop` | 停止当前正在生成的回复 |
| `/compact` | 压缩上下文（对话太长时使用） |

#### 模型切换

| 命令 | 功能 |
|------|------|
| `/model` | 显示当前模型 |
| `/model list` | 列出所有可用模型 |
| `/model <名称>` | 切换到指定模型 |
| `/model status` | 显示模型详细状态 |

#### Skill 相关

| 命令 | 功能 |
|------|------|
| `/skill <名称>` | 运行指定的 skill |
| `/skill <名称> <输入>` | 运行 skill 并传入参数 |

### 3.2 指令（Directives）

指令可以内嵌在消息中，用于控制模型行为：

| 指令 | 功能 | 示例 |
|------|------|------|
| `/think <级别>` | 控制思考深度 | `/think high 帮我分析这个问题` |
| `/verbose on\|off` | 详细输出模式 | `/verbose on` |
| `/reasoning on\|off` | 显示推理过程 | `/reasoning on` |

思考级别：`off` / `minimal` / `low` / `medium` / `high` / `xhigh`

### 3.3 需要启用的高级命令

这些命令默认禁用，需要在配置文件中启用：

```json
{
  "commands": {
    "config": true,
    "debug": true,
    "bash": true,
    "restart": true
  }
}
```

| 命令 | 功能 | 需要配置 |
|------|------|----------|
| `/config show` | 查看配置 | `commands.config: true` |
| `/config set <路径>=<值>` | 修改配置 | `commands.config: true` |
| `/debug show\|set\|reset` | 运行时调试 | `commands.debug: true` |
| `/bash <命令>` | 执行服务器 shell 命令 | `commands.bash: true` |
| `/restart` | 重启网关 | `commands.restart: true` |

#### 配置命令示例

```
/config show                                    # 查看全部配置
/config show agents.defaults.model              # 查看模型配置
/config set agents.defaults.model.primary="openai/gpt-4o"   # 修改模型
```

#### 调试命令示例

```
/debug show                                     # 查看运行时覆盖
/debug set messages.responsePrefix="[AI]"       # 临时设置前缀
/debug reset                                    # 清除所有临时覆盖
```

### 3.4 操作位置对照表

| 操作 | 聊天中 | 服务器终端 |
|------|--------|------------|
| 重置对话 | `/reset` | - |
| 查看状态 | `/status` | `openclaw status` |
| 切换模型 | `/model <名称>` | 编辑配置文件 |
| 查看 skill 列表 | - | `openclaw skills list` |
| 安装 skill | - | `clawhub install <名称>` |
| 编辑配置 | `/config set`（需启用） | `nano ~/.openclaw/openclaw.json` |
| 重启服务 | `/restart`（需启用） | `openclaw gateway restart` |

---

## 四、Skills 技能系统

### 4.1 什么是 Skill

Skill 是用来"教" agent 如何使用工具的指令文件。每个 skill 是一个目录，包含一个 `SKILL.md` 文件。

### 4.2 Skill 存放位置

| 位置 | 优先级 | 说明 |
|------|--------|------|
| `<workspace>/skills` | 最高 | 工作目录级别（多 agent 时使用） |
| `~/.openclaw/skills` | 中 | 用户级别（推荐单 agent 使用） |
| 内置 skills | 最低 | 随 OpenClaw 安装 |

**建议**：如果只是通过飞书聊天，把 skill 放在 `~/.openclaw/skills` 即可。

### 4.3 安装现成的 Skill

OpenClaw 有官方 skill 市场 **ClawHub**（https://clawhub.com）：

```bash
# 搜索 skill
clawhub search <关键词>

# 安装 skill
clawhub install <skill-name>

# 更新所有已安装的 skill
clawhub update --all

# 列出已安装的 skill
openclaw skills list
```

### 4.4 手动创建 Skill

#### 1. 创建目录结构

```bash
mkdir -p ~/.openclaw/skills/my-skill
```

#### 2. 创建 SKILL.md

```bash
nano ~/.openclaw/skills/my-skill/SKILL.md
```

#### 3. SKILL.md 格式

```markdown
---
name: my-skill
description: "这个技能的描述"
metadata: {"openclaw": {"requires": {"env": ["SOME_API_KEY"]}}}
---

# 技能使用说明

这里写具体的指令，告诉 agent 如何使用这个技能...

## 使用方法

1. 步骤一
2. 步骤二

## 示例

...
```

### 4.5 在配置文件中管理 Skill

```json
{
  "skills": {
    "entries": {
      "my-skill": {
        "enabled": true,
        "env": {
          "SOME_API_KEY": "你的API密钥"
        }
      },
      "another-skill": {
        "enabled": false
      }
    }
  }
}
```

| 字段 | 说明 |
|------|------|
| `enabled` | 是否启用该 skill |
| `env` | 注入的环境变量 |
| `apiKey` | 主要 API Key（如果 skill 声明了 `primaryEnv`） |

### 4.6 在聊天中使用 Skill

```
/skill <skill名称>
/skill <skill名称> <输入内容>
```

---

## 五、API 服务配置

### 5.1 配置结构

```json
{
  "models": {
    "providers": {
      "服务商名称": {
        "baseUrl": "API地址",
        "apiKey": "你的API Key",
        "api": "接口类型",
        "models": [...]
      }
    }
  }
}
```

### 5.2 必需参数说明

| 参数 | 必填 | 说明 | 示例 |
|------|------|------|------|
| `baseUrl` | ✅ | API 服务地址（不带 `/v1`） | `"https://api.example.com"` |
| `apiKey` | ✅ | API 密钥 | `"sk-xxx"` |
| `api` | ✅ | 接口协议类型 | 见下表 |
| `models` | ⚠️ | 可用模型列表（部分服务需要） | 数组 |

### 5.3 接口类型 (`api`)

| 值 | 适用于 |
|------|------|
| `"anthropic-messages"` | Claude 官方、Claude 兼容的中转服务、MiniMax |
| `"openai-completions"` | OpenAI 兼容接口（阿里云百炼、智谱AI、OpenRouter 等） |

⚠️ **重要**：不要使用 `"openai"` 或 `"anthropic"`，OpenClaw 不识别这些简写值！

### 5.4 模型列表参数

```json
{
  "models": [
    {
      "id": "claude-opus-4-5-20251101",
      "name": "Claude Opus 4.5",
      "input": ["text", "image"],
      "contextWindow": 200000,
      "maxTokens": 8192,
      "reasoning": true
    }
  ]
}
```

| 参数 | 必填 | 说明 | 示例 |
|------|------|------|------|
| `id` | ✅ | 模型 ID（API 调用时用） | `"claude-opus-4-5-20251101"` |
| `name` | ❌ | 显示名称 | `"Claude Opus 4.5"` |
| `input` | ❌ | 支持的输入类型 | `["text", "image"]` |
| `contextWindow` | ❌ | 上下文窗口大小 | `200000` |
| `maxTokens` | ❌ | 最大输出 token | `8192` |
| `reasoning` | ❌ | 是否支持推理模式 | `true` |

### 5.5 常见服务商配置示例

#### Claude 官方

```json
{
  "models": {
    "providers": {
      "anthropic": {
        "apiKey": "sk-ant-xxx"
      }
    }
  }
}
```

#### OpenAI 官方

```json
{
  "models": {
    "providers": {
      "openai": {
        "apiKey": "sk-xxx"
      }
    }
  }
}
```

#### 第三方中转（Claude 兼容）

```json
{
  "models": {
    "providers": {
      "my-proxy": {
        "baseUrl": "https://www.example.com",
        "apiKey": "sk-xxx",
        "api": "anthropic",
        "models": [
          {
            "id": "claude-opus-4-5-20251101",
            "name": "Claude Opus 4.5",
            "input": ["text", "image"]
          }
        ]
      }
    }
  }
}
```

#### OpenRouter

```json
{
  "models": {
    "providers": {
      "openrouter": {
        "baseUrl": "https://openrouter.ai/api/v1",
        "apiKey": "sk-or-xxx",
        "api": "openai",
        "models": [
          {
            "id": "anthropic/claude-sonnet-4-5",
            "name": "Claude Sonnet 4.5",
            "input": ["text", "image"]
          }
        ]
      }
    }
  }
}
```

#### MiniMax（国内）

```json
{
  "models": {
    "providers": {
      "minimax-cn": {
        "baseUrl": "https://api.minimaxi.com/anthropic",
        "apiKey": "你的MiniMax Key"
      }
    }
  }
}
```

### 5.6 设置默认模型

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "服务商名称/模型ID"
      }
    }
  }
}
```

### 5.7 设置备用模型（Fallback）

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "packyapi/claude-opus-4-5-20251101",
        "fallbacks": [
          "minimax-cn/MiniMax-M2.5",
          "openai/gpt-4o"
        ]
      }
    }
  }
}
```

当主模型不可用时，会按顺序尝试备用模型。

### 5.8 配置速查模板

换服务商时复制修改：

```json
{
  "models": {
    "providers": {
      "【1.服务商名称】": {
        "baseUrl": "【2.API地址】",
        "apiKey": "【3.API Key】",
        "api": "【4.接口类型: anthropic/openai】",
        "models": [
          {
            "id": "【5.模型ID】",
            "name": "【6.显示名称】",
            "input": ["text", "image"]
          }
        ]
      }
    }
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "【1.服务商名称】/【5.模型ID】"
      }
    }
  }
}
```

### 5.9 需要从服务商获取的信息

| 需要获取 | 在哪里找 | 填到哪里 |
|----------|----------|----------|
| API 地址 | 服务商文档 | `baseUrl` |
| API Key | 服务商控制台 | `apiKey` |
| 接口类型 | 服务商文档 | `api` |
| 模型名称/ID | 服务商模型列表 | `models[].id` |

---

## 六、图片分析配置（实战指南）

### 6.1 问题说明

某些模型（如 MiniMax M2.5）不支持图片输入。如果你发送图片让它分析，可能会得到完全错误的结果（模型会"编造"内容）。

**真实案例**：发送一张人物肖像照片，让机器人分析，结果返回的是"产品功能更新的演示PPT"——完全是编造的内容。

### 6.2 解决方案概述

| 方案 | 说明 | 适用场景 |
|------|------|----------|
| 方案一 | 主模型换成支持图片的 | 预算充足，对话和图片都用同一个模型 |
| 方案二 | 配置专门的 imageModel | **推荐**：文字用便宜模型，图片用多模态模型 |

### 6.3 支持图片的模型列表

| 模型 | 提供商 | 图片支持 | 国内可用 | 价格 |
|------|--------|----------|----------|------|
| Claude Sonnet/Opus 4.5 | Anthropic | ✅ | 需中转 | 较贵 |
| GPT-4o / GPT-4o-mini | OpenAI | ✅ | 需中转 | 中等 |
| Gemini 2.0 Flash/Pro | Google | ✅ | 需中转 | 中等 |
| **Qwen-VL** | 阿里云百炼 | ✅ | ✅ 直连 | **便宜** |
| 智谱 GLM-4V | 智谱AI | ✅ | ✅ 直连 | 便宜 |
| MiniMax M2.5 | MiniMax | ❌ | ✅ 直连 | 便宜 |

**推荐**：国内用户使用 **阿里云百炼 Qwen-VL**，速度快、价格便宜、有免费额度。

### 6.4 实战：添加阿里云百炼图片模型

#### 第一步：获取 API Key

1. 访问 https://bailian.console.aliyun.com/
2. 登录/注册阿里云账号
3. 开通百炼服务（免费）
4. 在「API-KEY 管理」中创建 API Key

#### 第二步：SSH 连接服务器

```bash
ssh tx  # 或你的服务器连接命令
```

#### 第三步：编辑配置文件

```bash
nano ~/.openclaw/openclaw.json
```

#### 第四步：添加 Provider 配置

在 `models.providers` 中添加阿里云百炼：

```json
"aliyun-bailian": {
  "baseUrl": "https://dashscope.aliyuncs.com/compatible-mode/v1",
  "apiKey": "你的API Key",
  "api": "openai-completions",
  "models": [
    {
      "id": "qwen-vl-plus",
      "name": "通义千问VL Plus",
      "input": ["text", "image"]
    }
  ]
}
```

**完整位置示例**：

```json
{
  "models": {
    "providers": {
      "minimax-cn": {
        // ... 原有配置
      },
      "aliyun-bailian": {
        "baseUrl": "https://dashscope.aliyuncs.com/compatible-mode/v1",
        "apiKey": "sk-xxxxxxxx",
        "api": "openai-completions",
        "models": [
          {
            "id": "qwen-vl-plus",
            "name": "通义千问VL Plus",
            "input": ["text", "image"]
          }
        ]
      }
    }
  }
}
```

#### 第五步：配置 imageModel

在 `agents.defaults` 中添加 `imageModel`：

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "minimax-cn/MiniMax-M2.5"
      },
      "imageModel": {
        "primary": "aliyun-bailian/qwen-vl-plus"
      },
      // ... 其他配置
    }
  }
}
```

⚠️ **重要**：`imageModel` 必须是**对象格式**，不能是字符串！

```json
// ❌ 错误写法
"imageModel": "aliyun-bailian/qwen-vl-plus"

// ✅ 正确写法
"imageModel": {
  "primary": "aliyun-bailian/qwen-vl-plus"
}
```

#### 第六步：保存并重启

```bash
# 保存：Ctrl+O，回车确认
# 退出：Ctrl+X
# 重启网关
openclaw gateway restart
```

#### 第七步：测试

在飞书中发送一张图片，附上文字"请描述这张图片的内容"，验证是否能正确识别。

### 6.5 配置参数详解

#### Provider 配置参数

| 参数 | 必填 | 说明 | 示例 |
|------|------|------|------|
| `baseUrl` | ✅ | API 服务地址 | `"https://dashscope.aliyuncs.com/compatible-mode/v1"` |
| `apiKey` | ✅ | API 密钥 | `"sk-xxxxxxxx"` |
| `api` | ✅ | 接口协议类型 | 见下表 |
| `models` | ✅ | 可用模型列表 | 数组 |

#### OpenClaw 支持的 `api` 类型

| 值 | 适用于 |
|------|------|
| `"anthropic-messages"` | Claude 官方、Claude 兼容的中转服务、MiniMax |
| `"openai-completions"` | OpenAI 兼容接口（阿里云百炼、智谱AI等） |

⚠️ **注意**：不要用 `"openai"` 或 `"anthropic"`，OpenClaw 不识别这些值！

#### imageModel 配置格式

```json
"imageModel": {
  "primary": "服务商名称/模型ID"
}
```

### 6.6 常见问题与解决方案

#### 问题 1：`api: Invalid input`

**错误信息**：
```
models.providers.xxx.api: Invalid input
```

**原因**：`api` 值不正确

**解决**：
- 使用 `"anthropic-messages"` 或 `"openai-completions"`
- 不要用 `"openai"`、`"anthropic"`、`"openai-chat"` 等

#### 问题 2：`imageModel: expected object, received string`

**错误信息**：
```
agents.defaults.imageModel: Invalid input: expected object, received string
```

**原因**：`imageModel` 写成了字符串

**解决**：改成对象格式
```json
// ❌ 错误
"imageModel": "xxx/yyy"

// ✅ 正确
"imageModel": {
  "primary": "xxx/yyy"
}
```

#### 问题 3：第三方服务拒绝请求（403 错误）

**错误信息**（在日志中）：
```
403 {"error":{"message":"This API endpoint is only accessible via the official Claude CLI"}}
```

**原因**：第三方中转服务（如 packyapi）限制了调用来源，只允许 Claude CLI 调用

**解决**：
1. 联系服务商询问是否能解除限制
2. 换用其他服务商（如阿里云百炼、OpenRouter）
3. 使用官方 API

#### 问题 4：图片分析返回完全错误的内容

**原因**：模型不支持图片，但仍然"编造"了回答

**排查**：查看日志确认实际使用的模型
```bash
journalctl --user -u openclaw-gateway.service --since "5 minutes ago" | grep -i "image\|model"
```

**解决**：确保 `imageModel` 配置正确，且该模型支持图片输入

### 6.7 问题排查方法

#### 查看实时日志

```bash
journalctl --user -u openclaw-gateway.service -f
```

#### 查看最近的图片处理日志

```bash
journalctl --user -u openclaw-gateway.service --since "10 minutes ago" | grep -i "image"
```

#### 检查配置是否生效

```bash
cat ~/.openclaw/openclaw.json | grep -A 10 "imageModel"
```

#### 日志关键信息解读

| 日志内容 | 含义 |
|----------|------|
| `downloaded image media, saved to...` | 图片已下载成功 |
| `image failed: Image model failed` | 图片模型调用失败 |
| `403` | API 访问被拒绝（权限问题） |
| `Invalid input` | 配置格式错误 |

### 6.8 后续更换图片模型

如果想换一个图片模型，只需修改两处：

#### 1. 添加新的 Provider（如果是新服务商）

```json
"providers": {
  // ... 原有配置
  "新服务商名称": {
    "baseUrl": "新的API地址",
    "apiKey": "新的API Key",
    "api": "openai-completions 或 anthropic-messages",
    "models": [
      {
        "id": "新模型ID",
        "name": "显示名称",
        "input": ["text", "image"]
      }
    ]
  }
}
```

#### 2. 修改 imageModel 指向

```json
"imageModel": {
  "primary": "新服务商名称/新模型ID"
}
```

#### 3. 重启生效

```bash
openclaw gateway restart
```

### 6.9 国内推荐图片模型配置

#### 阿里云百炼（推荐）

```json
"aliyun-bailian": {
  "baseUrl": "https://dashscope.aliyuncs.com/compatible-mode/v1",
  "apiKey": "你的API Key",
  "api": "openai-completions",
  "models": [
    {
      "id": "qwen-vl-plus",
      "name": "通义千问VL Plus",
      "input": ["text", "image"]
    },
    {
      "id": "qwen-vl-max",
      "name": "通义千问VL Max",
      "input": ["text", "image"]
    }
  ]
}
```

#### 智谱AI

```json
"zhipu": {
  "baseUrl": "https://open.bigmodel.cn/api/paas/v4",
  "apiKey": "你的API Key",
  "api": "openai-completions",
  "models": [
    {
      "id": "glm-4v-plus",
      "name": "GLM-4V Plus",
      "input": ["text", "image"]
    }
  ]
}
```

---

## 七、MCP 支持说明

### 7.1 OpenClaw 不直接支持 MCP

OpenClaw 有自己的工具系统（Tools），不是基于 MCP 的。这意味着：

- **不能**直接使用 MCP Server
- **不能**使用模型提供商的 MCP 工具（如 MiniMax 的图片识别 MCP）

### 7.2 OpenClaw 内置的工具

| 工具 | 功能 |
|------|------|
| `exec` | 执行 shell 命令 |
| `browser` | 浏览器控制 |
| `web_search` | 网络搜索 |
| `web_fetch` | 抓取网页内容 |
| `canvas` | 画布渲染 |
| `image` | 图像分析 |
| `message` | 消息发送 |
| `cron` | 定时任务 |

### 7.3 替代方案

如果需要某个 MCP 提供的功能：

1. **检查 OpenClaw 是否有内置工具**支持该功能
2. **寻找或创建 Skill** 来实现类似功能
3. **使用支持该功能的模型**（如图片识别用支持多模态的模型）

---

## 八、配置文件完整示例

### 8.1 配置文件位置

```
~/.openclaw/openclaw.json
```

### 8.2 完整配置示例

```json
{
  "channels": {
    "feishu": {
      "appId": "你的飞书AppID",
      "appSecret": "你的飞书AppSecret"
    }
  },
  "models": {
    "mode": "merge",
    "providers": {
      "minimax-cn": {
        "baseUrl": "https://api.minimaxi.com/anthropic",
        "apiKey": "你的MiniMax Key",
        "api": "anthropic-messages",
        "models": [
          {
            "id": "MiniMax-M2.5",
            "name": "MiniMax M2.5",
            "input": ["text"],
            "contextWindow": 200000,
            "maxTokens": 8192
          }
        ]
      },
      "aliyun-bailian": {
        "baseUrl": "https://dashscope.aliyuncs.com/compatible-mode/v1",
        "apiKey": "你的阿里云百炼 API Key",
        "api": "openai-completions",
        "models": [
          {
            "id": "qwen-vl-plus",
            "name": "通义千问VL Plus",
            "input": ["text", "image"]
          }
        ]
      }
    }
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "minimax-cn/MiniMax-M2.5"
      },
      "imageModel": {
        "primary": "aliyun-bailian/qwen-vl-plus"
      },
      "workspace": "/home/ubuntu/.openclaw/workspace"
    }
  },
  "session": {
    "dmScope": "per-channel-peer",
    "reset": {
      "mode": "idle",
      "idleMinutes": 120
    }
  },
  "commands": {
    "config": true,
    "debug": true,
    "bash": false,
    "restart": true
  },
  "gateway": {
    "port": 18789,
    "bind": "loopback",
    "auth": {
      "mode": "token"
    }
  }
}
```

**配置说明**：

| 配置项 | 作用 |
|--------|------|
| `minimax-cn` | 主对话模型（文字对话，便宜） |
| `aliyun-bailian` | 图片分析模型（多模态，国内直连快） |
| `model.primary` | 普通对话使用 MiniMax |
| `imageModel.primary` | 图片分析使用阿里云百炼 |

---

## 九、常见问题

### Q1: 图片分析返回完全错误的内容？

**原因**：使用的模型不支持图片输入，模型会"编造"内容。

**解决**：
1. 换成支持图片的模型（如 Qwen-VL、GPT-4o）
2. 或配置单独的 `imageModel`（见第六章）

### Q2: 配置报错 `api: Invalid input`？

**原因**：`api` 值写错了

**解决**：只能用这两个值：
- `"anthropic-messages"`
- `"openai-completions"`

不要用 `"openai"`、`"anthropic"` 等简写。

### Q3: 配置报错 `imageModel: expected object`？

**原因**：`imageModel` 必须是对象格式

**解决**：
```json
// ❌ 错误
"imageModel": "xxx/yyy"

// ✅ 正确
"imageModel": {
  "primary": "xxx/yyy"
}
```

### Q4: 第三方 API 返回 403 错误？

**原因**：服务商限制了调用来源

**解决**：
1. 联系服务商解除限制
2. 换用其他服务商（如阿里云百炼）

### Q5: 如何开始新对话？

在聊天中发送 `/reset` 或 `/new`

### Q6: 如何查看当前使用的模型？

发送 `/status` 或 `/model`

### Q7: 如何切换模型？

发送 `/model list` 查看可用模型，然后 `/model <名称>` 切换

### Q8: 如何在聊天中修改配置？

1. 先在配置文件中启用：`"commands": { "config": true }`
2. 重启：`openclaw gateway restart`
3. 然后可以使用 `/config set xxx=xxx`

### Q9: Skill 放在哪里？

推荐放在 `~/.openclaw/skills/` 目录下

### Q10: 如何安装现成的 Skill？

```bash
clawhub install <skill名称>
```

### Q11: 配置修改后不生效？

重启网关：`openclaw gateway restart`

### Q12: 如何查看日志排查问题？

```bash
# 实时查看日志
journalctl --user -u openclaw-gateway.service -f

# 查看最近10分钟的图片相关日志
journalctl --user -u openclaw-gateway.service --since "10 minutes ago" | grep -i "image"

# 查看模型调用日志
journalctl --user -u openclaw-gateway.service --since "5 minutes ago" | grep -i "model"
```

### Q13: 如何确认 imageModel 是否生效？

发送图片后查看日志：
```bash
journalctl --user -u openclaw-gateway.service --since "2 minutes ago" | grep -i "image"
```

如果看到 `Image model failed` 说明在尝试使用 imageModel，只是调用失败了。
如果没有相关日志，说明配置可能没有正确加载。

---

## 附录：常用命令速查

### 服务管理

```bash
openclaw gateway start      # 启动
openclaw gateway stop       # 停止
openclaw gateway restart    # 重启
openclaw gateway --verbose  # 前台运行（调试）
```

### Skill 管理

```bash
openclaw skills list        # 列出已加载的 skill
clawhub search <关键词>     # 搜索 skill
clawhub install <名称>      # 安装 skill
clawhub update --all        # 更新所有 skill
```

### 配置管理

```bash
openclaw configure          # 交互式配置
openclaw config get <路径>  # 获取配置值
openclaw config set <路径> <值>  # 设置配置值
nano ~/.openclaw/openclaw.json   # 直接编辑
```

### 状态查看

```bash
openclaw status             # 查看状态
openclaw status --usage     # 查看用量
systemctl --user status openclaw-gateway.service  # 服务状态
```

### 聊天中常用命令

```
/help        # 帮助
/status      # 状态
/reset       # 重置对话
/model list  # 模型列表
/model <名>  # 切换模型
/stop        # 停止生成
/compact     # 压缩上下文
```

---

## 十、理解工具与模型的关系

### 10.1 核心概念：工具只是通道，模型才是大脑

**Claude Code、OpenClaw 都只是工具**，它们本身不是 AI，不会"思考"。你真正在对话的，是背后的 **AI 模型**（如 Claude、GPT、MiniMax 等）。

```
┌─────────────────────────────────────────────────────────────┐
│                        AI 模型                              │
│         （Claude、GPT、MiniMax 等 - 真正的"大脑"）          │
└─────────────────────────────────────────────────────────────┘
                              ↑
            ┌─────────────────┴─────────────────┐
            │                                   │
     ┌──────┴──────┐                   ┌────────┴────────┐
     │ Claude Code │                   │    OpenClaw     │
     │  (开发工具)  │                   │   (聊天网关)    │
     └──────┬──────┘                   └────────┬────────┘
            │                                   │
     ┌──────┴──────┐              ┌─────────────┼─────────────┐
     │   终端/IDE   │              │             │             │
     └─────────────┘              飞书      WhatsApp     Telegram
```

**类比理解**：
- 模型 = 大脑（负责思考和回答）
- 工具 = 电话/对讲机（负责传递信息）
- 你换一个电话，接听的人（大脑）还是同一个

### 10.2 三种使用 Claude 的方式对比

| 维度 | Claude Code | OpenClaw + 官方 API | OpenClaw + 第三方中转 |
|------|-------------|---------------------|----------------------|
| **请求路径** | 你 → Anthropic API | 你 → OpenClaw → Anthropic API | 你 → OpenClaw → 第三方 → Anthropic API |
| **使用场景** | 终端/IDE，编程开发 | 飞书/WhatsApp 等聊天软件 | 同左 |
| **工具能力** | 强大（Read/Write/Edit/Bash/MCP） | 内置工具（exec/browser/web_search） | 同左 |
| **MCP 支持** | ✅ 完整支持 | ❌ 不支持 | ❌ 不支持 |
| **Skills** | ✅ 支持 | ✅ 支持 | ✅ 支持 |
| **定价** | 官方价格 | 官方价格 | 第三方定价（通常更便宜） |
| **数据安全** | 直接到 Anthropic | 经过 OpenClaw（本地部署） | 经过第三方服务器 |

### 10.3 Claude Code vs OpenClaw 的区别

#### Claude Code

专为开发者设计的 AI 编程助手：

- 可以读写文件、执行命令、操作 Git
- 有 agentic 能力，能自主完成多步任务
- 支持 MCP 扩展无限能力
- 运行在终端/IDE 中

#### OpenClaw

一个 AI 网关/代理：

- 让你在日常聊天工具中使用 AI
- 更像一个通用聊天助手
- 功能相对简化，但更便于随时对话
- 可以接入飞书、WhatsApp、Telegram 等

### 10.4 官方 API vs 第三方中转的区别

#### 官方 API

```
你 → Anthropic 服务器
```

- 直连 Anthropic 服务器
- 数据只经过你和 Anthropic
- 官方定价，稳定可靠

#### 第三方中转（如 packyapi、OpenRouter）

```
你 → 第三方服务器 → Anthropic 服务器
```

- 你的请求先到第三方，再转发到 Anthropic
- **优点**：可能更便宜、可能绕过地区限制
- **风险**：数据经过第三方、稳定性取决于中转服务
- 功能上与官方 API 相同（如果中转服务兼容性好）

### 10.5 如何选择？

| 场景 | 推荐方案 |
|------|----------|
| 编程开发、需要操作文件 | Claude Code |
| 随时聊天、移动端使用 | OpenClaw + 飞书等 |
| 追求稳定和数据安全 | 官方 API |
| 追求性价比 | 第三方中转（注意选择信誉好的服务商） |

### 10.6 总结

```
Claude Code = 开发专用的 AI 工具箱（功能最强，适合编程）
OpenClaw = 让 AI 进入聊天软件的桥梁（更便捷，适合日常）
第三方中转 = 更便宜的通道（需权衡风险）

无论用哪种工具，你对话的都是同一个 AI 模型。
工具决定了"怎么用"，模型决定了"能力有多强"。
```

---

## 十一、定时任务（Cron）

### 11.1 什么是定时任务

OpenClaw 内置了 **Cron 调度器**，可以让你设置定时执行的任务，例如：

- 定时清理对话记录
- 定时发送消息（日报、提醒等）
- 定时健康检查
- 定时数据备份

### 11.2 查看定时任务

#### 查看 Cron 命令帮助

```bash
openclaw cron --help
```

输出结果：

```
Usage: openclaw cron [options] [command]

Manage cron jobs (via Gateway)

Commands:
  add         Add a cron job
  disable     Disable a cron job
  edit        Edit a cron job (patch fields)
  enable      Enable a cron job
  list        List cron jobs
  rm          Remove a cron job
  run         Run a cron job now (debug)
  runs        Show cron run history (JSONL-backed)
  status      Show cron scheduler status
```

#### 查看当前已配置的定时任务

```bash
openclaw cron list
```

如果返回 `No cron jobs.` 表示当前没有配置任何定时任务。

#### 查看调度器状态

```bash
openclaw cron status
```

### 11.3 定时任务命令详解

| 命令 | 功能 | 示例 |
|------|------|------|
| `openclaw cron list` | 列出所有定时任务 | - |
| `openclaw cron add` | 添加新的定时任务 | 见下文 |
| `openclaw cron rm <任务ID>` | 删除定时任务 | `openclaw cron rm task-123` |
| `openclaw cron enable <任务ID>` | 启用定时任务 | `openclaw cron enable task-123` |
| `openclaw cron disable <任务ID>` | 禁用定时任务 | `openclaw cron disable task-123` |
| `openclaw cron edit <任务ID>` | 编辑定时任务 | 见下文 |
| `openclaw cron run <任务ID>` | 立即执行一次（调试用） | `openclaw cron run task-123` |
| `openclaw cron runs` | 查看执行历史 | - |
| `openclaw cron status` | 查看调度器状态 | - |

### 11.4 添加定时任务

#### 查看添加任务的选项

```bash
openclaw cron add --help
```

#### 添加任务示例

```bash
# 添加定时任务（具体参数请参考 --help 输出）
openclaw cron add --name "daily-cleanup" --schedule "0 4 * * *" --action "cleanup"
```

**Cron 表达式说明**：

| 字段 | 含义 | 取值范围 |
|------|------|----------|
| 第1位 | 分钟 | 0-59 |
| 第2位 | 小时 | 0-23 |
| 第3位 | 日期 | 1-31 |
| 第4位 | 月份 | 1-12 |
| 第5位 | 星期 | 0-7（0和7都是周日） |

**常用表达式**：

| 表达式 | 含义 |
|--------|------|
| `0 4 * * *` | 每天凌晨 4:00 |
| `0 9 * * 1` | 每周一上午 9:00 |
| `0 0 1 * *` | 每月1日 0:00 |
| `*/30 * * * *` | 每 30 分钟 |
| `0 9,18 * * *` | 每天 9:00 和 18:00 |

### 11.5 常见定时任务场景

#### 场景一：定时清理对话

如果想定期清理过期的对话记录以节省存储空间：

```bash
# 查看当前对话存储
ls -la ~/.openclaw/agents/

# 查看存储大小
du -sh ~/.openclaw/agents/
```

#### 场景二：定时发送消息

可以设置定时给飞书发送日报、周报等提醒。

#### 场景三：定时健康检查

定期检查服务状态，确保机器人正常运行。

### 11.6 对话数据存储

#### 存储位置

OpenClaw 的对话数据存储在：

```
~/.openclaw/
├── agents/          # Agent 会话数据（对话记录）
├── workspace/       # 工作目录
├── extensions/      # 插件目录
├── skills/          # Skills 目录
└── openclaw.json    # 主配置文件
```

#### 查看对话存储

```bash
# 列出所有对话数据
ls -la ~/.openclaw/agents/

# 查看存储占用
du -sh ~/.openclaw/agents/

# 查看各子目录大小
du -sh ~/.openclaw/agents/*
```

#### 手动清理对话

如果需要手动清理旧的对话记录：

```bash
# ⚠️ 请谨慎操作，建议先备份

# 查看对话文件（不删除）
find ~/.openclaw/agents/ -type f -name "*.json" -mtime +30

# 删除 30 天前的对话记录
find ~/.openclaw/agents/ -type f -name "*.json" -mtime +30 -delete
```

**参数说明**：
- `-mtime +30`：超过 30 天的文件
- `-mtime +7`：超过 7 天的文件

### 11.7 自动重置会话（替代定时清理）

如果你的目的只是控制对话长度，而不是清理存储，可以使用**会话自动重置**功能：

在配置文件 `~/.openclaw/openclaw.json` 中添加：

```json
{
  "session": {
    "reset": {
      "mode": "daily",
      "atHour": 4
    }
  }
}
```

或者闲置后自动重置：

```json
{
  "session": {
    "reset": {
      "mode": "idle",
      "idleMinutes": 120
    }
  }
}
```

| 模式 | 说明 |
|------|------|
| `daily` | 每天在指定时间重置 |
| `idle` | 闲置指定分钟后重置 |
| `manual` | 只能手动 `/reset` 重置 |

### 11.8 定时任务 vs 会话重置 对比

| 功能 | 定时任务（Cron） | 会话自动重置（Session Reset） |
|------|------------------|------------------------------|
| 作用 | 执行各种定时操作 | 清空对话上下文，开始新会话 |
| 配置方式 | `openclaw cron add` | 配置文件 `session.reset` |
| 是否删除数据 | 取决于任务内容 | 只是开始新会话，旧数据保留 |
| 灵活性 | 高（可自定义任何操作） | 低（只能重置会话） |
| 适用场景 | 复杂的定时需求 | 简单的会话管理 |

### 11.9 相关命令速查

```bash
# 定时任务管理
openclaw cron list              # 列出所有任务
openclaw cron add --help        # 查看添加任务的选项
openclaw cron rm <任务ID>       # 删除任务
openclaw cron enable <任务ID>   # 启用任务
openclaw cron disable <任务ID>  # 禁用任务
openclaw cron run <任务ID>      # 立即执行
openclaw cron runs              # 查看执行历史
openclaw cron status            # 查看调度器状态

# 存储管理
ls -la ~/.openclaw/agents/      # 查看对话数据
du -sh ~/.openclaw/             # 查看整体存储占用
du -sh ~/.openclaw/agents/      # 查看对话数据大小
```

---

*文档更新时间：2026-02-15*

---

## 十二、OpenClaw 内置能力全览

OpenClaw 版本：2026.2.14

### 12.1 命令系统概览

OpenClaw 提供了 **30+ 个命令**，涵盖网关管理、渠道控制、模型配置、Agent 管理等各个方面。

```bash
# 查看所有命令
openclaw --help

# 查看特定命令的帮助
openclaw <命令> --help
```

### 12.2 核心命令分类

#### 网关与服务管理

| 命令 | 功能 | 常用示例 |
|------|------|----------|
| `gateway` | 网关控制（启动/停止/重启） | `openclaw gateway start` |
| `status` | 查看网关状态 | `openclaw status` |
| `health` | 网关健康检查 | `openclaw health` |
| `doctor` | 健康诊断 + 快速修复 | `openclaw doctor --fix` |
| `logs` | 查看网关日志 | `openclaw logs` |
| `tui` | 打开终端 UI 界面 | `openclaw tui` |
| `dashboard` | 打开控制面板 | `openclaw dashboard` |

#### 渠道管理（Channels）

| 命令 | 功能 | 常用示例 |
|------|------|----------|
| `channels list` | 列出配置的渠道 | `openclaw channels list` |
| `channels add` | 添加/更新渠道账户 | `openclaw channels add` |
| `channels login` | 登录渠道账户 | `openclaw channels login` |
| `channels logout` | 登出渠道会话 | `openclaw channels logout` |
| `channels status` | 查看渠道状态 | `openclaw channels status` |
| `channels capabilities` | 查看渠道能力 | `openclaw channels capabilities` |

**支持的聊天渠道**：

| 渠道 | 支持状态 |
|------|----------|
| 飞书（Feishu） | ✅ |
| WhatsApp | ✅ |
| Telegram | ✅ |
| Discord | ✅ |
| Slack | ✅ |
| 微信（WeChat） | 🔜 计划中 |
| iMessage | ✅ |
| Signal | ✅ |
| 企业微信 | ✅ |
| IRC | ✅ |
| Google Chat | ✅ |
| MS Teams | ✅ |
| Matrix | ✅ |
| Line | ✅ |
| Zalo | ✅ |

#### 模型管理（Models）

| 命令 | 功能 | 常用示例 |
|------|------|----------|
| `models status` | 查看模型配置状态 | `openclaw models status` |
| `models list` | 列出可用模型 | `openclaw models list` |
| `models set` | 设置默认模型 | `openclaw models set <模型名>` |
| `models set-image` | 设置图片模型 | `openclaw models set-image <模型名>` |
| `models aliases` | 管理模型别名 | `openclaw models aliases` |
| `models fallbacks` | 管理备用模型 | `openclaw models fallbacks` |
| `models auth` | 管理模型认证配置 | `openclaw models auth` |
| `models scan` | 扫描 OpenRouter 免费模型 | `openclaw models scan` |

#### Agent 管理

| 命令 | 功能 | 常用示例 |
|------|------|----------|
| `agent` | 运行 agent 对话 | `openclaw agent --message "你好"` |
| `agents list` | 列出配置的 agents | `openclaw agents list` |
| `agents add` | 添加新 agent | `openclaw agents add` |
| `agents delete` | 删除 agent | `openclaw agents delete <名称>` |
| `agents set-identity` | 设置 agent 身份信息 | `openclaw agents set-identity` |

#### 消息操作（Message）

| 命令 | 功能 | 常用示例 |
|------|------|----------|
| `message send` | 发送消息 | `openclaw message send --target xxx --message "Hi"` |
| `message read` | 读取消息 | `openclaw message read` |
| `message search` | 搜索消息 | `openclaw message search "关键词"` |
| `message broadcast` | 广播消息 | `openclaw message broadcast` |
| `message poll` | 发送投票 | `openclaw message poll` |
| `message react` | 添加/移除反应 | `openclaw message react` |
| `message pin/unpin` | 置顶/取消置顶 | `openclaw message pin` |
| `message thread` | 管理消息线程 | `openclaw message thread` |
| `message voice` | 语音操作 | `openclaw message voice` |

#### 会话管理（Sessions）

| 命令 | 功能 | 常用示例 |
|------|------|----------|
| `sessions` | 列出对话会话 | `openclaw sessions` |
| `sessions --active 60` | 列出最近 60 分钟活跃的会话 | - |
| `sessions --json` | JSON 格式输出 | - |

#### 浏览器自动化（Browser）

OpenClaw 内置了强大的浏览器控制能力，可以实现网页自动化操作。

| 命令 | 功能 |
|------|------|
| `browser start/stop` | 启动/停止浏览器 |
| `browser status` | 查看浏览器状态 |
| `browser tabs` | 列出打开的标签页 |
| `browser open <URL>` | 打开新标签页 |
| `browser navigate <URL>` | 导航到 URL |
| `browser snapshot` | 捕获页面快照 |
| `browser screenshot` | 截图 |
| `browser click <ref>` | 点击元素 |
| `browser type <ref> <text>` | 输入文字 |
| `browser press <key>` | 按键 |
| `browser hover <ref>` | 悬停元素 |
| `browser fill` | 填充表单 |
| `browser select` | 下拉选择 |
| `browser cookies` | 管理 cookies |
| `browser console` | 获取控制台日志 |
| `browser pdf` | 保存为 PDF |
| `browser wait` | 等待条件 |
| `browser evaluate` | 执行 JavaScript |

**浏览器配置文件管理**：

```bash
openclaw browser profiles        # 列出浏览器配置
openclaw browser create-profile  # 创建新配置
openclaw browser delete-profile  # 删除配置
openclaw browser reset-profile   # 重置配置
```

#### Skills 管理

| 命令 | 功能 | 常用示例 |
|------|------|----------|
| `skills list` | 列出所有 skills | `openclaw skills list` |
| `skills check` | 检查 skills 状态 | `openclaw skills check` |
| `skills info <名称>` | 查看 skill 详情 | `openclaw skills info weather` |

#### 插件管理（Plugins）

| 命令 | 功能 | 常用示例 |
|------|------|----------|
| `plugins list` | 列出已安装插件 | `openclaw plugins list` |
| `plugins install` | 安装插件 | `openclaw plugins install <路径/npm包>` |
| `plugins uninstall` | 卸载插件 | `openclaw plugins uninstall <名称>` |
| `plugins enable/disable` | 启用/禁用插件 | `openclaw plugins enable <名称>` |
| `plugins info` | 查看插件详情 | `openclaw plugins info <名称>` |
| `plugins update` | 更新插件 | `openclaw plugins update` |
| `plugins doctor` | 诊断插件问题 | `openclaw plugins doctor` |

#### 钩子管理（Hooks）

| 命令 | 功能 | 常用示例 |
|------|------|----------|
| `hooks list` | 列出所有钩子 | `openclaw hooks list` |
| `hooks check` | 检查钩子状态 | `openclaw hooks check` |
| `hooks enable/disable` | 启用/禁用钩子 | `openclaw hooks enable <名称>` |
| `hooks install` | 安装钩子包 | `openclaw hooks install <路径/npm包>` |
| `hooks info` | 查看钩子详情 | `openclaw hooks info <名称>` |

#### 定时任务（Cron）

| 命令 | 功能 | 常用示例 |
|------|------|----------|
| `cron list` | 列出定时任务 | `openclaw cron list` |
| `cron add` | 添加定时任务 | `openclaw cron add` |
| `cron rm` | 删除定时任务 | `openclaw cron rm <ID>` |
| `cron enable/disable` | 启用/禁用任务 | `openclaw cron enable <ID>` |
| `cron run` | 立即执行任务 | `openclaw cron run <ID>` |
| `cron runs` | 查看执行历史 | `openclaw cron runs` |
| `cron status` | 查看调度器状态 | `openclaw cron status` |

#### 内存管理（Memory）

| 命令 | 功能 | 常用示例 |
|------|------|----------|
| `memory search` | 搜索记忆文件 | `openclaw memory search "关键词"` |
| `memory index` | 重建索引 | `openclaw memory index` |
| `memory status` | 查看索引状态 | `openclaw memory status` |

#### 沙箱管理（Sandbox）

OpenClaw 支持 Docker 容器沙箱隔离，保障 Agent 执行安全。

| 命令 | 功能 | 常用示例 |
|------|------|----------|
| `sandbox list` | 列出沙箱容器 | `openclaw sandbox list` |
| `sandbox recreate` | 重建沙箱容器 | `openclaw sandbox recreate --all` |
| `sandbox explain` | 解释沙箱策略 | `openclaw sandbox explain` |

#### 配置与设置

| 命令 | 功能 | 常用示例 |
|------|------|----------|
| `configure` | 交互式配置向导 | `openclaw configure` |
| `config` | 配置管理 | `openclaw config` |
| `setup` | 初始化设置 | `openclaw setup` |
| `reset` | 重置本地配置 | `openclaw reset` |
| `uninstall` | 卸载网关服务 | `openclaw uninstall` |

#### 其他实用命令

| 命令 | 功能 | 常用示例 |
|------|------|----------|
| `devices` | 设备配对和令牌管理 | `openclaw devices` |
| `webhooks` | Webhook 集成 | `openclaw webhooks` |
| `dns` | DNS 辅助工具 | `openclaw dns` |
| `docs` | 文档辅助工具 | `openclaw docs` |
| `completion` | 生成 shell 补全脚本 | `openclaw completion` |
| `update` | CLI 更新工具 | `openclaw update` |
| `security` | 安全辅助工具 | `openclaw security` |

### 12.3 内置 Skills 列表

OpenClaw 内置了 **53 个 Skills**，涵盖各种功能领域。

#### 查看 Skills 状态

```bash
openclaw skills list
```

#### 已启用的 Skills（当前服务器）

| Skill | 功能描述 |
|-------|----------|
| 📦 **feishu-doc** | 飞书文档读写操作 |
| 📦 **feishu-drive** | 飞书云盘文件管理 |
| 📦 **feishu-perm** | 飞书权限管理（分享、协作者） |
| 📦 **feishu-wiki** | 飞书知识库导航 |
| 📦 **healthcheck** | 主机安全检查和风险配置 |
| 📦 **skill-creator** | 创建和更新 Skills |
| 🧵 **tmux** | 远程控制 tmux 会话 |
| 🌤️ **weather** | 天气查询（无需 API Key） |

#### 可安装的 Skills（部分列表）

| Skill | 功能描述 | 需要环境 |
|-------|----------|----------|
| 🔐 1password | 1Password CLI 集成 | macOS/Linux |
| 📝 apple-notes | Apple Notes 管理 | macOS |
| ⏰ apple-reminders | Apple Reminders 管理 | macOS |
| 🐻 bear-notes | Bear 笔记管理 | macOS |
| 📰 blogwatcher | RSS/Atom 订阅监控 | - |
| 🫐 blucli | BluOS 设备控制 | BluOS 设备 |
| 🫧 bluebubbles | iMessage via BlueBubbles | macOS |
| 📸 camsnap | RTSP/ONVIF 摄像头截取 | 摄像头 |
| 📦 clawhub | ClawHub skill 市场客户端 | - |
| 🧩 coding-agent | 集成 Codex/Claude Code | 相应 CLI |
| 🎮 discord | Discord 消息操作 | Discord |
| 🎛️ eightctl | Eight Sleep 床垫控制 | Eight Sleep |
| ♊️ gemini | Gemini CLI Q&A | Gemini API |
| 🧲 gifgrep | GIF 搜索下载 | - |
| 🐙 github | GitHub CLI 集成 | gh CLI |
| 🎮 gog | Google Workspace CLI | Google API |
| 📍 goplaces | Google Places API | API Key |
| 📧 himalaya | IMAP/SMTP 邮件管理 | 邮件账户 |
| 📨 imsg | iMessage/SMS CLI | macOS |
| 📦 mcporter | MCP 服务器管理 | - |
| 📊 model-usage | 模型用量统计 | - |
| 🍌 nano-banana-pro | Gemini 3 Pro 图像生成 | Gemini API |
| 📄 nano-pdf | 自然语言 PDF 编辑 | - |
| 📝 notion | Notion API 集成 | Notion API |
| 💎 obsidian | Obsidian 笔记管理 | Obsidian |
| 🖼️ openai-image-gen | OpenAI 图像生成 | OpenAI API |
| 🎙️ openai-whisper | 本地语音转文字 | Whisper |
| ☁️ openai-whisper-api | OpenAI Whisper API | OpenAI API |
| 💡 openhue | Philips Hue 灯光控制 | Hue Bridge |
| 🧿 oracle | Oracle CLI 最佳实践 | - |
| 🛵 ordercli | 外卖订单查询 | - |
| 👀 peekaboo | macOS UI 自动化 | macOS |
| 🗣️ sag | ElevenLabs TTS | API Key |
| 📜 session-logs | 会话日志分析 | jq |
| 🗣️ sherpa-onnx-tts | 本地 TTS | sherpa-onnx |
| 💬 slack | Slack 消息操作 | Slack |
| 🌊 songsee | 音频频谱可视化 | ffmpeg |
| 🔊 sonoscli | Sonos 音箱控制 | Sonos |
| 🎵 spotify-player | Spotify 控制 | Spotify |
| 🧾 summarize | URL/播客内容摘要 | - |
| ✅ things-mac | Things 3 任务管理 | macOS |
| 📋 trello | Trello 看板管理 | Trello API |
| 🎞️ video-frames | 视频帧提取 | ffmpeg |
| 📞 voice-call | 语音通话 | - |
| 📱 wacli | WhatsApp 历史搜索/同步 | - |

#### 安装更多 Skills

```bash
# 使用 ClawHub 安装
clawhub search <关键词>
clawhub install <skill名称>

# 更新所有已安装的 skill
clawhub update --all
```

### 12.4 内置工具（Tools）

Agent 在对话中可以使用以下内置工具：

| 工具 | 功能 | 说明 |
|------|------|------|
| `exec` | 执行 shell 命令 | 需要配置权限 |
| `browser` | 浏览器自动化 | 打开网页、点击、截图等 |
| `web_search` | 网络搜索 | 搜索引擎查询 |
| `web_fetch` | 抓取网页内容 | 获取 URL 内容 |
| `canvas` | 画布渲染 | 生成图像 |
| `image` | 图像分析 | 需要配置 imageModel |
| `message` | 消息发送 | 发送到配置的渠道 |
| `cron` | 定时任务 | 调度定时操作 |
| `memory` | 记忆搜索 | 搜索记忆文件 |

### 12.5 网关（Gateway）配置

#### Gateway 子命令

| 命令 | 功能 |
|------|------|
| `gateway run` | 前台运行网关 |
| `gateway start` | 启动网关服务 |
| `gateway stop` | 停止网关服务 |
| `gateway restart` | 重启网关服务 |
| `gateway status` | 查看服务状态 |
| `gateway install` | 安装系统服务 |
| `gateway uninstall` | 卸载系统服务 |
| `gateway health` | 健康检查 |
| `gateway probe` | 探测网关可达性 |
| `gateway discover` | 发现本地网关（Bonjour） |
| `gateway call` | 调用 Gateway 方法 |
| `gateway usage-cost` | 查看用量成本 |

#### Gateway 启动选项

```bash
openclaw gateway --help

# 常用选项
--port <端口>          # 指定端口（默认 18789）
--bind <模式>          # 绑定模式：loopback/lan/tailnet/auto
--verbose              # 详细日志
--force                # 强制启动（杀掉占用端口的进程）
--dev                  # 开发模式
--auth <模式>          # 认证模式：token/password
--token <令牌>         # 指定认证令牌
```

### 12.6 多 Profile 支持

OpenClaw 支持多个配置文件隔离运行：

```bash
# 使用 dev profile（隔离配置和状态）
openclaw --dev gateway

# 使用自定义 profile
openclaw --profile work gateway
openclaw --profile personal gateway

# 不同 profile 的配置存储在不同目录
~/.openclaw/           # 默认
~/.openclaw-dev/       # --dev
~/.openclaw-work/      # --profile work
```

### 12.7 命令速查表

#### 日常管理

```bash
# 网关控制
openclaw gateway start          # 启动
openclaw gateway stop           # 停止
openclaw gateway restart        # 重启
openclaw status                 # 查看状态

# 日志查看
openclaw logs                   # 查看日志
journalctl --user -u openclaw-gateway.service -f  # 实时日志

# 诊断
openclaw doctor                 # 健康诊断
openclaw doctor --fix           # 自动修复
```

#### 模型与渠道

```bash
# 模型管理
openclaw models status          # 模型状态
openclaw models list            # 可用模型
openclaw models set <名称>      # 设置默认模型

# 渠道管理
openclaw channels list          # 列出渠道
openclaw channels status        # 渠道状态
```

#### Skills 与插件

```bash
# Skills
openclaw skills list            # 列出 skills
openclaw skills check           # 检查状态

# 插件
openclaw plugins list           # 列出插件
openclaw plugins doctor         # 诊断插件

# ClawHub
clawhub search <关键词>         # 搜索 skill
clawhub install <名称>          # 安装 skill
```

#### 会话与消息

```bash
# 会话
openclaw sessions               # 列出会话
openclaw sessions --active 60   # 最近活跃

# 消息
openclaw message send --target <目标> --message "内容"
openclaw message read
```

#### 浏览器

```bash
# 浏览器控制
openclaw browser start          # 启动浏览器
openclaw browser status         # 状态
openclaw browser tabs           # 标签页列表
openclaw browser screenshot     # 截图
openclaw browser stop           # 停止浏览器
```

#### 定时任务

```bash
# Cron
openclaw cron list              # 列出任务
openclaw cron status            # 调度器状态
openclaw cron add --help        # 添加任务帮助
```

### 12.8 官方资源

| 资源 | 链接 |
|------|------|
| 官方文档 | https://docs.openclaw.ai |
| CLI 文档 | https://docs.openclaw.ai/cli |
| ClawHub | https://clawhub.com |

---
