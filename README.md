# daily-digest

> 个人信息中枢 skill — 每天早上 7 点自动汇总你昨天的所有活动（AI 对话 / 邮件 / 日历 / 推特书签 / 微信 / 本地新文件），按统一格式存进 iCloud 上的 Obsidian vault，并合成一篇日报。

## 它能干什么

- 📝 **日报**：综合所有数据源，每天一篇
- 🤖 **AI 对话归档**：Claude Code / Codex 一项目一摘要
- 📧 **邮件摘要**：当天所有邮件，含合理性判断
- 📅 **日历集成**：读次日课表，写注意事项
- 🐦 **推特书签**：今日新增 + AI 推断收藏理由
- 👥 **关系网**：人物档案表（Phase 6）
- 📁 **文件归档**：Downloads 里的新文件按学科分类入 vault

## 安装

```bash
# 1. 克隆/复制到 ~/.claude/skills/daily-digest
# 2. 启用 iCloud Drive（系统设置）
# 3. 编辑 profile.md（你的身份/路径/口吻）
# 4. 编辑 tools-and-sources.md（关掉用不到的）
# 5. 把这个 skill 交给 Codex，按 implementation-plan.md 实现
```

## 文件结构

```
daily-digest/
├── SKILL.md              # 总览（Claude Code 触发入口）
├── profile.md            # 用户画像（必填）
├── format-spec.md        # frontmatter 规范
├── tools-and-sources.md  # 数据源清单
├── implementation-plan.md # 给 Codex 的实现任务书
└── README.md             # 你正在看的
```

## 设计理念

- **思路框架，不是固定流程** — 每个数据源独立可关，每个用户改 profile 即可复用
- **失败容忍** — 一个源挂了不影响其他
- **同日重跑追加** — 7 点跑完，10 点又跑会追加，不覆盖
- **隐私第一** — 密码/验证码/token 永不入库
- **配置驱动** — 路径、风格、触发时间都从配置读，不硬编码

## launchd 触发模板

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.<your-name>.daily-digest</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/bin/env</string>
        <string>claude</string>
        <string>/daily-digest</string>
    </array>
    <key>StartCalendarInterval</key>
    <dict>
        <key>Hour</key><integer>7</integer>
        <key>Minute</key><integer>0</integer>
    </dict>
    <key>StandardOutPath</key>
    <string>/tmp/daily-digest.log</string>
    <key>StandardErrorPath</key>
    <string>/tmp/daily-digest.err</string>
</dict>
</plist>
```

加载：`launchctl load ~/Library/LaunchAgents/com.<your-name>.daily-digest.plist`
