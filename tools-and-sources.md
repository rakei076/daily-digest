---
type: spec
name: tools-and-sources
---

# 数据源与工具清单

> **新用户安装时**：把不需要的源用 `enabled: false` 关闭，缺的工具自己加。每个源都是独立的，关掉不影响其他。

## 默认数据源清单（按需开关）

把不需要的改 `enabled: false`，本机没有的工具改成你有的，路径按你自己的环境调整。

| 数据源 | 默认 | 工具/路径 | 说明 |
|---|---|---|---|
| Claude Code 对话 | ✅ | `~/.claude/projects/` | 一个 project 一条摘要 |
| Codex 对话 | ✅ | `~/.codex/sessions/` | jsonl 文件，按日期 |
| 邮件 | ✅ | Mail.app via AppleScript | 当天所有邮件，不限未读 |
| 日历（读） | ✅ | Calendar.app via AppleScript | 读次日事件 |
| 日历（写） | ✅ | Calendar.app via AppleScript | 简单判断后直接写 |
| 推特书签 | ✅ | `twitter-cli` skill | 当天新增书签 |
| 微信对话 | ⚠️ | 微信 CLI（需自行选型） | 建人物档案；可能受限于平台 |
| 本地新增文件 | ✅ | `find` on `~/Downloads` `~/Desktop` `~/Documents` | mtime 在 24h 内 |

## 常见可选数据源（默认关闭）

| 数据源 | 工具 |
|---|---|
| 小红书收藏 | `xiaohongshu-cli` |
| RSS | feed reader |
| GitHub 活动 | `gh api /users/<you>/events` |
| Notion | Notion API |
| Bilibili 收藏 | `opencli` |

## 输出端工具

| 工具 | 用途 |
|---|---|
| `obsidian-cli` | 写 vault 文件 |
| `obsidian-markdown` | 复杂 markdown（callout / wikilink） |
| `obsidian-bases` | 建索引视图（如"近 7 天 ai-log"） |
| AppleScript | 系统通知、写日历 |

## 触发器

| 方式 | 配置位置 | 时间 |
|---|---|---|
| **launchd**（主） | `~/Library/LaunchAgents/com.<your-name>.daily-digest.plist` | 每天 07:00 |
| **手动 slash** | `/daily-digest` 在 Claude Code 里 | 任意 |
| **macOS 通知** | osascript | 跑完后弹通知 |

## 给 Codex 的实现备注

每个数据源应实现成独立模块，接口约定：

```python
class DataSource:
    name: str
    enabled: bool

    def fetch(date: str) -> list[Item]:
        """返回当天 items，失败抛异常。"""

    def summarize(items: list[Item]) -> str:
        """压缩成可写入 vault 的 markdown 段落。"""
```

主流程对每个 enabled 的源调用 `fetch` → `summarize`，任一失败仅本节标注 ⚠️ 并跳过，不影响其他源。
