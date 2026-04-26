---
type: spec
name: implementation-plan
audience: codex
---

# 实现任务书（给 Codex）

> 主人会把这个 skill 交给 Codex 实现。每个 Phase 独立可跑、独立验收，不要混做。读完 `SKILL.md` `profile.md` `format-spec.md` `tools-and-sources.md` 再开始。

## 总原则

1. **每个 Phase 单独跑通才进下一个**
2. **所有写入 vault 的文件必须经过 frontmatter 验证 + 隐私过滤**
3. **失败容忍**：任何数据源失败都不影响其他源
4. **配置驱动**：路径、开关、风格都从 `profile.md` 和 `tools-and-sources.md` 读，不要硬编码
5. **可手动触发**：所有自动化必须能手动 dry-run

---

## Phase 0 — 地基

**前置（用户手动）**：
- [ ] 系统设置启用 iCloud Drive
- [ ] 在 iCloud 里创建 Obsidian vault（路径见 profile.md）
- [ ] 主人填写 `profile.md`、按需修改 `tools-and-sources.md`

**Codex 做**：
- [ ] 写一个 `bootstrap.sh`：
  - 读 profile.md 拿 vault 路径
  - 创建 6 个一级目录 `00-Daily 10-Files 20-AI-Logs 30-People 40-Bookmarks 50-Mail 99-Inbox`
  - `20-AI-Logs/` 下建 `Claude/` `Codex/`
  - 每个目录加一个 `_index.md`（带 frontmatter）
- [ ] 写 `lib/frontmatter.py`：生成 + 校验 frontmatter
- [ ] 写 `lib/privacy.py`：隐私过滤（见 format-spec.md 的黑名单）
- [ ] 写 `lib/vault_writer.py`：统一写入接口（自动加 frontmatter、自动追加而非覆盖）

**验收**：跑 `bootstrap.sh` 后 vault 结构正确，调 `vault_writer.write(...)` 能写出合法文件。

---

## Phase 1 — MVP：AI 对话 + 文件归档

**目标**：能把昨天的 Claude/Codex 对话 + 本地新文件归档到 vault。

- [ ] `sources/claude_logs.py`：
  - 扫 `~/.claude/projects/*/`
  - 找当天有更新的会话文件
  - 按 project 分组，每个 project 摘要一段（topic / 解决的问题 / 关键文件）
  - 写入 `20-AI-Logs/Claude/YYYY-MM-DD-<project-slug>.md`
- [ ] `sources/codex_logs.py`：
  - 扫 `~/.codex/sessions/*.jsonl`
  - 同上逻辑（按 project 分组、一项目一摘要）
  - 写入 `20-AI-Logs/Codex/`
- [ ] `sources/local_files.py`：
  - `find ~/Downloads ~/Desktop ~/Documents -mtime -1`
  - 按后缀分类（`.pptx` → PPT/，`.py .ipynb` → 编程/，其他 → Inbox/）
  - 移动文件 + 写一条索引 md（type: file-index）
- [ ] `cli.py`：`python -m daily_digest --date 2026-04-25 --sources claude,codex,files`

**验收**：手动跑一次能在 vault 里看到 3 类产出，frontmatter 合规。

---

## Phase 2 — 邮件 + 日历

- [ ] `sources/mail.py`：
  - AppleScript 读 Mail.app 当天所有邮件（不限未读）
  - 简单分级：正文含日历邀请 / 求职关键词 → priority high；订阅推广 → priority low
  - 写入 `50-Mail/YYYY-MM-DD.md`，按 sender 分组
  - **所有内容过 privacy.py**
- [ ] `sources/calendar_read.py`：
  - 读次日 Calendar 事件
  - 输出结构化数据，留给 Phase 3 的日报合成用
- [ ] `actions/calendar_write.py`：
  - 接收"建议添加"事件（来自日报合成）
  - 简单合理性检查（标题非空、时间在未来、不重复）→ 直接写日历
  - 写完记录到 `50-Mail/_calendar-writes.md`，方便回查

**验收**：邮件摘要有产出且无密码泄漏；日历能读能写。

---

## Phase 3 — 日报合成

**这是核心产物**。所有 Phase 1/2 的产出 + 当日 Phase 4 的书签 → 合成一篇日报。

- [ ] `composer.py`：
  - 输入：今天所有 source 产出的路径列表
  - 模板（按 profile.md 的口吻设定）：

    ```markdown
    ---
    type: daily
    date: YYYY-MM-DD
    ...
    ---

    # YYYY-MM-DD 日报

    ## 今日做了什么
    <从 ai-log + file-index 提取>

    ## 今日学了什么
    <AI 对话里的 key insight>

    ## 今日邮件要点
    <link to 50-Mail/...>

    ## 明日安排
    <来自 calendar_read>

    ## 待办（滚动）
    <从昨天 daily 的 todos_carried_over 继承 + 今日新增>

    ## 失败标注
    <⚠️ 哪些源不可用>
    ```

  - 写入 `00-Daily/YYYY-MM-DD.md`
- [ ] `notify.py`：osascript 发系统通知 "📓 日报已生成"

**验收**：手动跑能出一篇可读日报，链接到所有素材。

---

## Phase 4 — 推特书签

- [ ] `sources/twitter.py`：
  - 调 `twitter-cli` 拿当天新增书签
  - 每条书签调 AI 一句话备注 "为什么主人收藏了这条"
  - 写入 `40-Bookmarks/YYYY-MM-DD.md`
- [ ] 在 composer 模板加一节 "今日收藏"

---

## Phase 5 — 周报

- [ ] launchd 周日 21:00 触发
- [ ] `weekly_composer.py`：
  - 读本周 7 篇 daily
  - 主题归并（相似主题合并成一段）
  - 反向更新主题笔记（如果检测到一周内 OS 课讨论 ≥3 次，更新 `主题/操作系统.md`）
  - 写入 `00-Daily/YYYY-Www.md`，type: weekly

---

## Phase 6 — 关系网（分子阶段）

**6a — 模板与手动建档**：
- [ ] `30-People/_template.md`（带 person frontmatter）
- [ ] `tools/new-person.py`：交互式建档

**6b — 微信 CLI 探路**：
- [ ] 评估能拿到什么数据（messages? contacts?）
- [ ] 如不可行，降级为"主人手动 @ 某人 → AI 半自动建档"

**6c — 自动抽取**：
- [ ] 从 AI 对话 / 邮件中识别人名
- [ ] 半自动建档（AI 起草 → 主人审核 → 入库）

---

## launchd 配置（Phase 1 之后就建）

`~/Library/LaunchAgents/com.<your-name>.daily-digest.plist`：每天 07:00 唤醒触发。模板见 README.md。

**注意**：launchd 在电脑睡眠时不跑。Codex 应顺带配置 `pmset` wake，或加一个开机自检：上次成功 > 24h 则补跑。

---

## 验收总清单

跑通后用户应能做到：
- 早上 7 点醒来，看到一条 macOS 通知"日报已生成"
- 打开 Obsidian，看到昨日日报，链到所有素材
- 想找"上周和 Claude 聊过的 React 问题" → 在 Obsidian 搜 type:ai-log + tag:React 立刻出来
- 装这个 skill 给同学，同学只改 `profile.md` 和 `tools-and-sources.md` 就能用
