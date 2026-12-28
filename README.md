# Agent Circuit · Windows

## 安装

在安装了 Git 和 Codex 的电脑上，将下方命令复制到 PowerShell 运行。首次访问时请使用获邀的 GitHub 账号登录。

```powershell
$d=Join-Path $env:TEMP ([guid]::NewGuid().ToString()); git clone --depth 1 https://github.com/low7873-bit/agent-circuit.git $d; if ($LASTEXITCODE -ne 0) { throw 'GitHub authorization required' }; $z=Join-Path $d 'Agent-Circuit-1.7.0-Windows.zip'; if ((Get-FileHash -LiteralPath $z).Hash -ne '5B0603C93E1809304133A0B599308FA4E58DE7F8EF90C559B39DC81803C146E6') { throw 'SHA256 mismatch' }; Expand-Archive -LiteralPath $z -DestinationPath $d -ErrorAction Stop; & (Join-Path $d 'Agent-Circuit\install.cmd')
```

安装完成后，在 Codex 新对话中输入「打开 Agent Circuit，检测本机 Agent 和模型」。
