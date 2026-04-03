# Claude Code 铃声包 🎵

给 Claude Code 配上港片音效——会话开始时赌神出场，等你审批时大哥催你，结束时江湖再会。

## 效果预览

| 触发时机 | 音效 | 说明 |
|---|---|---|
| 会话启动 (`SessionStart`) | 赌神出场.mp3 | Claude Code 启动，高进登场 |
| 回答完成 (`Stop`) | Glass.aiff（系统音） | 每次回答结束提示音 |
| 请求权限 (`Notification: permission_prompt`) | 来来来，帮我看下.mp3 | 需要你审批操作时 |
| 等待输入 (`Notification: idle_prompt`) | Ping.aiff（系统音） | Claude 空闲等你回复 |
| 会话结束 (`SessionEnd`) | 江湖再会！.mp3 | 退出 Claude Code |

[预览视频体验一下](./preview/preview.mov)

## 音效来源

`resources/` 目录下的音效均来自经典港片《英雄本色》和《赌神》系列，版权归原著作权人所有，**仅供个人娱乐使用，请勿用于商业用途**。

如需合规使用，建议通过 [Fish Audio](https://fish.audio/zh-CN/) 自行生成替换音效，支持 TTS、声音克隆等功能。推荐模型：[瞪眼赌神2高进](https://fish.audio/zh-CN/m/a5818f905ec44c7793dc34553ad8e274/)，可生成高进风格语音。

## 安装

### 前置要求

- macOS（使用系统内置的 `afplay` 播放音频）
- [Claude Code](https://claude.ai/code) CLI

### 步骤

**1. 克隆项目**

```bash
git clone https://github.com/your-username/claude-code-ringtones.git
cd claude-code-ringtones
```

**2. 配置 hooks**

打开 Claude Code 全局配置文件：

```bash
# 文件路径
~/.claude/settings.json
```

将 `settings.json.example` 的 `hooks` 部分合并进去，并把 `/path/to/claude-code-ringtones` 替换为实际路径：

```bash
# 获取当前目录绝对路径
pwd
```

配置示例（替换路径后）：

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "afplay -t 5 '/Users/yourname/claude-code-ringtones/resources/赌神出场.mp3'"
          }
        ]
      }
    ],
    "Stop": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "afplay /System/Library/Sounds/Glass.aiff"
          }
        ]
      }
    ],
    "SessionEnd": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "afplay '/Users/yourname/claude-code-ringtones/resources/[英雄本色大哥]江湖再会！.mp3'"
          }
        ]
      }
    ],
    "Notification": [
      {
        "matcher": "permission_prompt",
        "hooks": [
          {
            "type": "command",
            "command": "afplay '/Users/yourname/claude-code-ringtones/resources/[英雄本色大哥]来来来，帮我看下.mp3'"
          }
        ]
      },
      {
        "matcher": "idle_prompt",
        "hooks": [
          {
            "type": "command",
            "command": "afplay /System/Library/Sounds/Ping.aiff"
          }
        ]
      }
    ]
  }
}
```

**3. 重启 Claude Code 生效**

## 自定义音效

替换 `resources/` 目录下的 mp3 文件，或修改 `settings.json` 中的路径指向你自己的音频文件。

`afplay` 支持 mp3、aiff、wav 等常见格式。

### 调整音量

```bash
afplay -v 0.5 your-sound.mp3  # 0.0 ~ 1.0
```

### 限制播放时长

```bash
afplay -t 3 your-sound.mp3  # 最多播放3秒
```

## 在 Linux / Windows 上使用

将 `afplay` 替换为对应平台的命令：

- **Linux**: `aplay`（ALSA）或 `paplay`（PulseAudio）
- **Windows**: `powershell -c (New-Object Media.SoundPlayer 'C:\path\to\sound.wav').PlaySync()`

## Claude Code Hooks 说明

Claude Code 支持以下 hook 事件：

| 事件 | 触发时机 |
|---|---|
| `SessionStart` | 启动 Claude Code 时 |
| `SessionEnd` | 退出 Claude Code 时 |
| `Stop` | Claude 完成一次回答时 |
| `Notification` | 系统通知（可用 `matcher` 过滤类型） |
| `PreToolUse` | 工具调用前 |
| `PostToolUse` | 工具调用后 |

`Notification` 的 `matcher` 可选值：`permission_prompt`（权限审批）、`idle_prompt`（等待输入）。

完整文档参考：[Claude Code Hooks](https://docs.anthropic.com/en/docs/claude-code/hooks)

## License

MIT
