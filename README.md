# Agent Circuit · Windows

在 Codex 对话中分派任务，在右侧连线图查看各个 Agent 的命令、输出和状态。可用本机 CLI 读写项目，也可让 DeepSeek 或兼容 API 处理文本。

## 安装

**当前版本为 1.9.1。** 首次安装和从旧版本升级都可使用下方命令。需要 Windows 10/11、PowerShell 5.1 或更高版本，以及支持插件的 Codex。安装程序会查找本机或 Codex 自带的 Node.js。若提示缺少运行环境，请安装 [Node.js](https://nodejs.org/) 22.12 或更高版本后重试。

在 PowerShell 中复制并运行下面一行。无需登录 GitHub 或安装 Git。命令会下载指定版本，校验 SHA-256，自动解压并为当前用户安装。校验失败时会停止。

```powershell
& { $ErrorActionPreference='Stop'; $d=Join-Path $env:TEMP ([guid]::NewGuid().ToString('N')); New-Item -ItemType Directory -Path $d | Out-Null; $z=Join-Path $d 'agent.zip'; Invoke-WebRequest -UseBasicParsing -Uri 'https://raw.githubusercontent.com/low7873-bit/agent-circuit/main/Agent-Circuit-1.9.1-Windows.zip' -OutFile $z; if ((Get-FileHash -LiteralPath $z -Algorithm SHA256).Hash -ne 'B684D959B9D23B75FFE7BB4D77E03EA588997B4A53351B38B5599C73F237D983') { throw 'SHA256 mismatch' }; Expand-Archive -LiteralPath $z -DestinationPath $d; & (Join-Path $d 'Agent-Circuit\install.cmd'); if ($LASTEXITCODE -ne 0) { throw 'Installation failed' } }
```

看到“Agent Circuit 已安装并启用”后，在 Codex 中打开项目并新建对话。若仍显示旧版，请保存工作后重启 Codex。也可以运行 `codex plugin list --marketplace agent-circuit-local` 核对版本。

## 第一次使用

1. 在 Codex 输入「打开 Agent Circuit，检测本机 Agent 和模型，在右侧显示连线图」。安装插件后，各 CLI 仍需单独安装并登录。更换电脑后重新检测即可。
2. 点击「添加节点」或从列表拖入 Agent。从主节点右侧输出端拖到辅助节点左侧输入端。保留一个主节点，每个辅助节点只连接一个上级。
3. 右键点击节点，选择模型和思考强度。可用选项随服务和模型变化。在「节点设置」中填写职责，点击「保存连线」保存到当前项目。
4. 输入任务，先选「只读」试运行。需要编辑文件时再选「允许写入」。本机节点共享项目目录，同级只读任务可并行，写入任务按顺序执行。
5. 节点内的黑色区域显示命令和输出。「运行结果」提供汇总及各节点结果。可以在对话中要求「改用独立窗口」「收起右侧面板」或「取消当前任务」。关闭面板后任务会继续运行。

### 可以直接发给 Codex 的示例

> 使用 Agent Circuit，让 Codex 规划，Claude Code 检查测试覆盖率。只读运行，在右侧显示进度。

> 让 Codex · DeepSeek 使用 deepseek-flash，低思考强度，检查当前项目的错误处理。只读，列出文件名和行号。

> 将审查节点的思考强度调为高，再增加一个只读节点检查边界条件。

运行中调整分工会停止未完成的进程并重新分派。符合复用条件的已完成节点会保留结果，已写入的文件会保留。

## 选择模型和接口

| 节点 | 适用任务 | 配置 |
| --- | --- | --- |
| Codex、Claude Code、Antigravity CLI、DeepSeek Harness | 在项目中执行命令或编辑文件 | 安装并登录对应 CLI，点击重新检测 |
| Codex · DeepSeek | 通过 Responses API 使用 Codex 项目工具 | 安装 Codex，配置 `DEEPSEEK_API_KEY` |
| DeepSeek API | 直接摘要、翻译、分析给定文本 | 配置 `DEEPSEEK_API_KEY` |
| 兼容 API | 调用支持 Chat Completions 的其他模型 | 配置下方三个用户环境变量 |

在 Windows 搜索「编辑账户的环境变量」，添加所需的用户变量，保存后完全退出并重新启动 Codex。**密钥只在自己的电脑上填写。请勿将密钥粘贴到对话、任务、节点、截图或仓库。**

- DeepSeek 的两个 API 节点支持 `deepseek-flash` 和 `deepseek-v4-pro`。选择「Codex · DeepSeek」只影响该节点，保留原有主模型设置。
- 兼容服务使用 `AGENT_CIRCUIT_API_BASE` 填写基础地址，如 `https://服务域名/v1`，插件会追加 `/chat/completions`。用 `AGENT_CIRCUIT_API_MODEL` 填写模型名，多个名称用英文逗号分隔。远程服务需使用 HTTPS 并配置 `AGENT_CIRCUIT_API_KEY`。本机回环服务可使用 `http://127.0.0.1:11434/v1`，按服务要求决定是否配置密钥。
- 纯文本 API 节点接收任务和分派文本，不能直接访问目录。请只提供必要片段。使用项目工具时，相关项目内容可能发送到所选模型服务。各服务按自己的账户和用量计费。

## 降低协作开销

在「协作模式」勾选「按职责直接分派」。同级节点职责完整且互不相同时，上级跳过本轮规划并负责汇总。需要动态分工时，可开启自动增派并限制来源节点和数量。自动增派可能增加调用费用。

DeepSeek 缓存命中率显示在节点命令行右上角。「运行结果」按有统计的请求汇总，用命中的输入 token 总数除以输入 token 总数。服务未提供数据时显示「未提供」。输出 token 不参与计算。
