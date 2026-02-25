# 在 GitHub Codespaces 安装 OpenClaw 并把 model 接到 Codex

> 适用场景：你已经在 GitHub Codespaces 终端中，准备执行安装脚本并完成 OpenClaw 配置。

## 1) 运行安装脚本

在 Codespaces 终端执行：

```bash
curl -fssl https://openclaw.ai/install.sh | bash
```

> 说明：
> - `-f`：HTTP 错误时直接失败；
> - `-sS`：安静模式但保留错误输出；
> - `-L`：跟随重定向。

安装结束后，建议执行一次版本或帮助命令确认安装成功（按你安装脚本输出提示为准），例如：

```bash
openclaw --help
```

## 2) 初始化配置

若安装后有初始化向导，优先使用向导：

```bash
openclaw init
```

如果没有向导，通常可通过配置文件完成（常见路径如下，具体以安装输出为准）：

- `~/.openclaw/config.toml`
- `~/.config/openclaw/config.toml`

## 3) 将模型提供方配置为 Codex

把以下核心信息写入配置（字段名以当前 OpenClaw 版本文档/帮助输出为准）：

- **provider**: `codex`
- **model**: 你要使用的 Codex 模型名（例如团队要求的默认模型）
- **api_key**: 通过环境变量注入，不要明文写死
- **base_url**: 如需自定义网关则配置；无则使用默认

示例（演示用途，请按真实字段名调整）：

```toml
[model]
provider = "codex"
name = "codex-latest"

[auth]
api_key_env = "OPENAI_API_KEY"
```

在 Codespaces 中设置密钥（推荐用环境变量）：

```bash
export OPENAI_API_KEY="<你的密钥>"
```

若希望每次启动自动生效，把这行写入 `~/.bashrc` 或使用 Codespaces Secrets。

## 4) 验证连通性

先做一个最小请求验证：

```bash
openclaw chat --prompt "你好，返回一句测试成功"
```

如果工具提供 health/check 子命令，也可执行：

```bash
openclaw doctor
# 或
openclaw health
```

## 5) 常见问题排查

1. **`curl` 下载失败**：
   - 检查 Codespaces 网络与代理；
   - 重试并加 `-v` 查看握手细节：
     ```bash
     curl -fvssl https://openclaw.ai/install.sh
     ```

2. **`openclaw` 命令不存在**：
   - 检查安装脚本输出的安装目录；
   - 确认目录已加入 `PATH`，例如：
     ```bash
     export PATH="$HOME/.local/bin:$PATH"
     ```

3. **鉴权失败（401/403）**：
   - 确认 `OPENAI_API_KEY` 已设置且未过期；
   - 确认 provider/model 与账号权限匹配。

4. **模型名报错**：
   - 执行 `openclaw models list`（若支持）查看可用模型；
   - 使用组织允许的 Codex 模型标识。

## 6) 建议的安全实践

- 不要把 API Key 写进仓库文件；
- 优先使用 Codespaces Secrets 或环境变量；
- 提交代码前检查是否误提交 `.env`、`config.toml` 中的敏感信息。

---

如果你愿意，我可以再给你一份**“最小可用配置模板（可直接粘贴）”**，按你当前 OpenClaw 版本的真实字段名来写。
