# OpenClaw 飞书部署指南

> 部署日期：2026-02-15
> OpenClaw 版本：2026.2.14
> 服务器：腾讯云轻量服务器 (Ubuntu 24.04.3 LTS)

---

## 目录

- [一、环境要求](#一环境要求)
- [二、部署步骤](#二部署步骤)
  - [阶段一：准备工作](#阶段一准备工作)
  - [阶段二：安装 OpenClaw](#阶段二安装-openclaw)
  - [阶段三：运行配置向导](#阶段三运行配置向导)
  - [阶段四：配置飞书凭证](#阶段四配置飞书凭证)
  - [阶段五：启动与测试](#阶段五启动与测试)
  - [阶段六：后台运行](#阶段六后台运行)
- [三、遇到的问题与解决方案](#三遇到的问题与解决方案)
- [四、常用命令](#四常用命令)
- [五、配置文件说明](#五配置文件说明)
- [六、飞书应用配置](#六飞书应用配置)
- [七、部署信息](#七部署信息)
- [八、故障排查](#八故障排查)
- [九、添加图片识别模型](#九添加图片识别模型)

---

## 一、环境要求

| 项目 | 要求 | 实际配置 |
|------|------|----------|
| 操作系统 | Linux | Ubuntu 24.04.3 LTS |
| Node.js | >= 22.12.0 | v22.22.0 |
| 内存 | >= 2GB | 8GB |
| 网络 | 可访问飞书 API | 国内服务器 |

---

## 二、部署步骤

### 阶段一：准备工作

#### 1. 升级 Node.js 到 v22+

```bash
# 使用 nvm 安装 Node.js 22
nvm install 22
nvm use 22
nvm alias default 22

# 验证版本
node -v  # 应显示 v22.x.x
```

#### 2. 配置 Git 使用 HTTPS（避免 SSH 权限问题）

```bash
git config --global url."https://github.com/".insteadOf git@github.com:
git config --global url."https://github.com/".insteadOf ssh://git@github.com/
```

#### 3. 创建飞书应用

1. 登录 [飞书开放平台](https://open.feishu.cn)
2. 创建企业自建应用
3. 记录 **App ID** 和 **App Secret**

---

### 阶段二：安装 OpenClaw

```bash
# 全局安装
npm install -g openclaw@latest

# 验证安装
openclaw --version
```

---

### 阶段三：运行配置向导

```bash
openclaw onboard
```

#### 配置选项说明

| 步骤 | 选项 | 推荐选择 |
|------|------|----------|
| Setup mode | Manual / QuickStart | **Manual** |
| Gateway type | Local / Remote | **Local gateway** |
| Workspace directory | 路径 | 默认 `~/.openclaw/workspace` |
| Model provider | 多个选项 | **MiniMax** |
| MiniMax auth | OAuth / M2.5 / M2.5 (CN) | **MiniMax M2.5 (CN)** |
| API Key | 输入框 | 输入你的 MiniMax API Key |
| Default model | 多个选项 | **Keep current (MiniMax-M2.5)** |
| Gateway port | 数字 | **18789** |
| Gateway bind | Loopback / LAN | **Loopback (127.0.0.1)** |
| Gateway auth | Token / Password | **Token** |
| Tailscale | Off / Serve / Funnel | **Off** |
| Gateway token | 输入框 | 留空自动生成 |
| Chat channels | Yes / No | **Yes** |
| Channel | 列表 | **Feishu/Lark (飞书)** |
| Install plugin | Download / Skip | **Download from npm** |
| Skills | Yes / No | **No**（后续配置） |
| Hooks | 多选 | 按需选择 |
| Install service | Yes / No | **Yes** |
| Runtime | Node / Bun | **Node** |
| Hatch bot | TUI / Web / Later | **Do this later** |
| Shell completion | Yes / No | **Yes** |

---

### 阶段四：配置飞书凭证

#### 编辑配置文件

```bash
nano ~/.openclaw/openclaw.json
```

#### 在文件开头 `{` 后添加飞书配置

```json
{
  "channels": {
    "feishu": {
      "appId": "你的飞书AppID",
      "appSecret": "你的飞书AppSecret"
    }
  },
  // ... 其他配置
}
```

#### nano 编辑器操作

- `Ctrl+O` 保存
- `Ctrl+X` 退出

---

### 阶段五：启动与测试

#### 1. 前台启动网关（查看日志）

```bash
openclaw gateway --port 18789 --verbose
```

#### 2. 飞书配对

在飞书中给机器人发送：

```
/pair
```

机器人会返回配对码，在服务器上执行：

```bash
# 新开一个终端窗口
openclaw pairing approve feishu <配对码>
```

#### 3. 测试对话

在飞书中给机器人发送任意消息，确认能正常回复。

---

### 阶段六：后台运行

#### 1. 停止前台进程

按 `Ctrl+C` 停止

#### 2. 启动后台服务

```bash
openclaw gateway start
```

#### 3. 确认服务状态

```bash
systemctl --user status openclaw-gateway.service
```

---

## 三、遇到的问题与解决方案

### 问题 1：npm 安装时 Git SSH 权限错误

**错误信息：**
```
npm error git@github.com: Permission denied (publickey).
npm error fatal: Could not read from remote repository.
```

**解决方案：**
```bash
git config --global url."https://github.com/".insteadOf git@github.com:
git config --global url."https://github.com/".insteadOf ssh://git@github.com/
```

---

### 问题 2：飞书插件安装失败（目录已存在）

**错误信息：**
```
Plugin install failed: plugin already exists: /home/ubuntu/.openclaw/extensions/feishu
```

**解决方案：**
```bash
rm -rf /home/ubuntu/.openclaw/extensions/feishu
# 然后重新运行 onboard
```

---

### 问题 3：飞书插件依赖安装失败（workspace 协议）

**错误信息：**
```
npm error Unsupported URL Type "workspace:": workspace:*
```

**解决方案：**

1. 安装 pnpm：
   ```bash
   npm install -g pnpm
   ```

2. 编辑 package.json：
   ```bash
   nano ~/.openclaw/extensions/feishu/package.json
   ```

3. 将 `devDependencies` 中的：
   ```json
   "openclaw": "workspace:*"
   ```
   改为：
   ```json
   "openclaw": "latest"
   ```

4. 使用 pnpm 安装：
   ```bash
   cd ~/.openclaw/extensions/feishu
   pnpm install
   ```

---

### 问题 4：缺少飞书联系人权限

**错误信息：**
```
Access denied. One of the following scopes is required:
[contact:contact.base:readonly, ...]
```

**解决方案：**

在飞书开放平台添加权限：`contact:contact.base:readonly`

---

### 问题 5：网关端口已被占用

**错误信息：**
```
Gateway failed to start: gateway already running (pid xxx)
Port 18789 is already in use.
```

**解决方案：**
```bash
openclaw gateway stop
```

---

## 四、常用命令

### 服务管理

```bash
# 启动网关服务
openclaw gateway start

# 停止网关服务
openclaw gateway stop

# 重启网关服务
openclaw gateway restart

# 前台运行（调试用）
openclaw gateway --port 18789 --verbose
```

### 状态查看

```bash
# 查看服务状态
systemctl --user status openclaw-gateway.service

# 查看实时日志
journalctl --user -u openclaw-gateway.service -f

# 查看日志文件
cat /tmp/openclaw/openclaw-$(date +%Y-%m-%d).log
```

### 配置管理

```bash
# 重新运行配置向导
openclaw onboard

# 打开配置界面
openclaw configure

# 编辑配置文件
nano ~/.openclaw/openclaw.json
```

### 配对管理

```bash
# 批准配对请求
openclaw pairing approve feishu <配对码>

# 查看已配对用户
openclaw pairing list
```

### 版本与帮助

```bash
# 查看版本
openclaw --version

# 查看帮助
openclaw --help

# 查看子命令帮助
openclaw gateway --help
```

---

## 五、配置文件说明

### 配置文件位置

```
~/.openclaw/
├── openclaw.json          # 主配置文件
├── workspace/             # 工作目录
├── agents/                # Agent 会话数据
├── extensions/            # 插件目录
│   └── feishu/           # 飞书插件
└── canvas/               # Canvas 资源
```

### 主要配置项

```json
{
  "channels": {
    "feishu": {
      "appId": "飞书 App ID",
      "appSecret": "飞书 App Secret"
    }
  },
  "models": {
    "providers": {
      "minimax-cn": {
        "baseUrl": "https://api.minimaxi.com/anthropic"
      }
    }
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "minimax-cn/MiniMax-M2.5"
      }
    }
  },
  "gateway": {
    "port": 18789,
    "bind": "loopback",
    "auth": {
      "mode": "token",
      "token": "自动生成的令牌"
    }
  }
}
```

---

## 六、飞书应用配置

### 必需权限

| 权限 | 说明 |
|------|------|
| `im:message` | 消息读写 |
| `im:message:send_as_bot` | 以机器人身份发送消息 |
| `im:message.p2p_msg:readonly` | 读取私聊消息 |
| `im:message.group_at_msg:readonly` | 读取群聊 @消息 |
| `im:chat` | 群聊管理 |
| `im:chat:read` | 读取群聊信息 |
| `im:resource` | 资源访问 |
| `contact:contact.base:readonly` | 读取联系人基础信息 |
| `contact:user.base:readonly` | 读取用户基础信息 |

### 事件订阅配置

1. 进入飞书开放平台 → 你的应用
2. 事件与回调 → 订阅方式
3. 选择 **使用长连接接收事件/回调**
4. 添加事件：`im.message.receive_v1`

---

## 七、部署信息

| 项目 | 值 |
|------|-----|
| 服务器 IP | 111.231.107.149 |
| 网关端口 | 18789 |
| AI 模型 | minimax-cn/MiniMax-M2.5 |
| 飞书 App ID | cli_a91a1c049638dcd9 |
| 配置文件 | ~/.openclaw/openclaw.json |
| 日志文件 | /tmp/openclaw/openclaw-YYYY-MM-DD.log |
| systemd 服务 | openclaw-gateway.service |

---

## 八、故障排查

### 机器人无响应

1. 检查服务状态：
   ```bash
   systemctl --user status openclaw-gateway.service
   ```

2. 查看日志：
   ```bash
   journalctl --user -u openclaw-gateway.service -f
   ```

3. 重启服务：
   ```bash
   openclaw gateway restart
   ```

### API 调用失败

1. 检查 API Key 是否正确
2. 检查 BaseURL 配置（国内使用 `https://api.minimaxi.com/anthropic`）
3. 检查网络连接

### 飞书消息收不到

1. 确认事件订阅方式为"长连接"
2. 确认已添加 `im.message.receive_v1` 事件
3. 确认应用已发布上线
4. 检查权限是否已审批通过

---

## 九、添加图片识别模型

默认的 MiniMax M2.5 模型不支持图片分析。如果需要在飞书中发送图片让机器人分析，需要配置专门的图片模型。

### 推荐方案：阿里云百炼（通义千问 VL）

**优势**：
- ✅ 国内服务器，速度快
- ✅ 新用户有免费额度
- ✅ 价格便宜
- ✅ 支持 OpenAI 兼容接口，配置简单

### 配置步骤

#### 1. 获取阿里云百炼 API Key

1. 访问 https://bailian.console.aliyun.com/
2. 登录/注册阿里云账号
3. 开通百炼服务（免费）
4. 在「API-KEY 管理」中创建 API Key

#### 2. 编辑 OpenClaw 配置

```bash
nano ~/.openclaw/openclaw.json
```

#### 3. 在 `providers` 中添加阿里云百炼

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

#### 4. 在 `agents.defaults` 中添加 imageModel

```json
"imageModel": {
  "primary": "aliyun-bailian/qwen-vl-plus"
}
```

⚠️ **注意**：`imageModel` 必须是对象格式，不能是字符串！

#### 5. 重启服务

```bash
openclaw gateway restart
```

#### 6. 测试

在飞书中发送一张图片，让机器人描述图片内容。

### 配置后的效果

| 场景 | 使用的模型 |
|------|-----------|
| 普通文字对话 | MiniMax M2.5（便宜） |
| 图片分析 | 阿里云百炼 Qwen-VL（支持图片） |

### 常见错误

| 错误 | 原因 | 解决 |
|------|------|------|
| `api: Invalid input` | api 值写错 | 使用 `"openai-completions"` |
| `imageModel: expected object` | imageModel 格式错 | 改成 `{"primary": "xxx"}` 格式 |
| 403 错误 | 第三方服务限制 | 换用阿里云百炼等国内服务 |

---

*文档更新时间：2026-02-15*
