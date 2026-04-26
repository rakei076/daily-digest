---
type: spec
name: frontmatter-format
---

# Frontmatter 统一规范

**所有写入 vault 的 `.md` 文件必须以 YAML frontmatter 开头**，否则不允许写入。这是后续用 Obsidian Bases / Dataview 做检索的前提。

## 通用骨架（所有 type 共有）

```yaml
---
type: <见下表>
date: YYYY-MM-DD              # 该条记录归属的日期
created: ISO8601 时间戳        # 实际写入时间
source: <见下表>               # 数据从哪来
tags: [tag1, tag2]            # 自由标签
related: [[link1]], [[link2]] # Obsidian wikilink
status: inbox | active | archived
---
```

## type 取值

| type | 用途 | 文件位置 |
|---|---|---|
| `daily` | 日报 | `00-Daily/YYYY-MM-DD.md` |
| `file-index` | 本地文件归档索引 | `10-Files/<学科>/<文件名>.md` |
| `ai-log` | AI 对话摘要 | `20-AI-Logs/<Claude\|Codex>/YYYY-MM-DD-<project>.md` |
| `person` | 人物档案 | `30-People/<人名>.md` |
| `bookmark` | 书签收藏 | `40-Bookmarks/YYYY-MM-DD.md` |
| `mail` | 邮件摘要 | `50-Mail/YYYY-MM-DD.md` |
| `weekly` | 周报 | `00-Daily/YYYY-Www.md` |
| `profile` | 用户/系统配置 | skill 目录内 |

## source 取值

`claude-code` | `codex` | `mail` | `calendar` | `twitter` | `wechat` | `filesystem` | `manual`

## type 专属字段

### `daily`
```yaml
mood: ""                  # 可选
summary_one_line: ""      # 一句话总结，给周报用
todos_carried_over: []    # 没做完滚到明天的事
```

### `ai-log`
```yaml
project: <project name>
turn_count: 23
topics: [topic1, topic2]
key_files: [path1, path2]
unresolved: ""            # 留下的待办
```

### `person`
```yaml
relation: 同学 | 老师 | 同事 | 家人 | 网友 | 其他
last_contact: YYYY-MM-DD
contact_freq: high | medium | low
notes: ""
```

### `mail`
```yaml
sender: ""
subject: ""
priority: high | normal | low
action_needed: yes | no
```

### `bookmark`
```yaml
url: ""
title: ""
why_saved: ""             # AI 推断或用户备注
```

## 同日重跑（追加规则）

若同日已存在文件：
1. **不要覆盖原文件**
2. 在文件末尾追加：

```markdown

## 🔄 晚间补充（HH:MM）

<新内容>
```

3. frontmatter 的 `created` 字段不动，新增 `updated: <timestamp>`

## 失败标注

任何数据源失败时，在日报对应区块写：

```markdown
## 微信

> ⚠️ 微信 CLI 本日不可用：<error message 简要>
> 已跳过本节，明日将正常采集。
```

## 隐私过滤（写入前必查）

写入 vault 前，**必须**用以下黑名单匹配并替换或剔除：

- 6+ 位连续数字疑似验证码 → 替换为 `[验证码已过滤]`
- "password / 密码 / pwd" 后紧跟的字符串 → 整段不写
- 信用卡号格式（4 段 4 位）→ 替换为 `[卡号已过滤]`
- API token / sk- 开头长串 → 整段不写

可写入：账户名（邮箱/用户名）、金额、商家名、地址。
