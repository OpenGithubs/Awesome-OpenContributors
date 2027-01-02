---
name: sync-opengithubs-authors
description: 按用户给出的 PR 链接直接更新 Awesome-OpenContributors 的 README 热门作者推荐列表。Use when the user provides OpenGithubs/weekly PR links and asks to add the hot recommended authors to this repo's README. Do not sync from the OpenGithubs homepage; do not edit unrelated README sections or other repos.
---

# 按 PR 更新热门作者推荐

根据用户给出的 PR 链接（`https://github.com/OpenGithubs/weekly/pull/<N>`，可多个），直接从 `OpenGithubs/weekly` 的 PR 读取推荐文件，在 `README.md` 的 🏆 作者热门推荐表格顶部插入新行。**不再从 OpenGithubs 首页同步整张表**，也不改动已有条目。

## Always pull first

Run `git pull` as the very first step before touching any file.

- If `git pull` fails because local `README.md` changes would be overwritten:
  1. `git stash push -m "local README sync" -- README.md`
  2. `git pull` (should fast-forward)
  3. `git stash pop`
  4. If a merge conflict appears, prefer the upstream (already-pulled) version: `git reset HEAD README.md && git checkout HEAD -- README.md`, then drop the stash with `git stash drop stash@{0}`. Do not keep your local rewrite of the table.
- If `git pull` succeeds cleanly, proceed.

## 需要用户提供什么

- 本次要新增的热门作者 PR 链接（或 PR 号），多个用空格或换行分隔。
- 不要主动从 OpenGithubs 首页或其他 PR 列表补充条目。

## 读取 PR 数据

对每个 PR 号 N：

1. `GET https://api.github.com/repos/OpenGithubs/weekly/pulls/N`
   - 作者：`user.login`
   - 推荐时间：`created_at` 转北京时间（UTC+8）取日期 `YYYY-MM-DD`，不用 merge 时间
2. `GET https://api.github.com/repos/OpenGithubs/weekly/pulls/N/files`
   - 找到 `status == added` 且文件名形如 `recommend/<file>.md` 的文件
   - 从合并后的 main 读取内容：`GET https://api.github.com/repos/OpenGithubs/weekly/contents/recommend/<file>.md?ref=main`（`Accept: application/vnd.github.raw`）
   - 一个 PR 新增多个推荐文件时，每个文件生成一行，共用该 PR 号
3. 查询项目仓库 `GET https://api.github.com/repos/OWNER/REPO`，取 stars 与创建时间用于判定热度标签

## 解析推荐文件

| 表格列 | 来源 |
| --- | --- |
| 推荐时间 | PR `created_at` 的 UTC+8 日期 |
| 作者名(PR) | `<img src="https://github.com/USER.png?size=24" width="24" height="24" alt="USER" /> [USER](https://github.com/USER) ([#N](https://github.com/OpenGithubs/weekly/pull/N))` |
| 项目名 | 按 PR 标题或推荐文件短标题压到 8-12 字概括定位 |
| 项目地址 | `- **项目地址**：` 的链接，写成 `[项目名](仓库地址) <热度emoji>` |
| 简介 | `- **项目简介**：` 内容，一句话说清「是什么 + 解决什么问题」，缺失时用推荐理由首段；保留全角标点 |

## 标签规则

依据 stars 与创建时间判断，**没有明确依据就不加**：

| 标签 | 依据 |
| --- | --- |
| 🔥 人气推荐 | 3k+ 星或社区热度明显高 |
| 💥 爆款推荐 | 短期爆发式传播 |
| 🚀 趋势推荐 | 新建 1-2 个月内快速增长 |
| ⭐ 高星推荐 | 1 万+ 星 |
| 👍 值得推荐 | 实用、稳定发版，星数中等 |
| ✨ 宝藏推荐 | 星数低（<100）但垂直场景价值高 |

可在同一个单元格叠加 2 个，如 `🚀⭐`。

## 写入 README.md

表头与区块说明保持 README 现有内容不变（不要改写、不要新增行）：

```
# OpenGithub社区开源贡献热门作者列表

📅 本列表展示在OpenGithub社区优秀贡献作者，每天至少推荐 1 位作者。

🏆 **作者热门推荐**:

标签: 🔥 `人气推荐` 💥 `爆款推荐` 🚀 `趋势推荐` ⭐ `高星推荐` 👍 `值得推荐` ✨ `宝藏推荐`

| 推荐时间 | 作者名(PR) | 项目名 | 项目地址 | 简介 |
|---|---|---|---|---|
```

### 行模板

```
| YYYY-MM-DD | <img src="https://github.com/USER.png?size=24" width="24" height="24" alt="USER" /> [USER](https://github.com/USER) ([#N](https://github.com/OpenGithubs/weekly/pull/N)) | 项目定位 | [项目名](https://github.com/OWNER/REPO) 热度emoji | 项目一句话简介 |
```

### Rules

- 按 PR 号去重：README 中已出现 `([#N](https://github.com/OpenGithubs/weekly/pull/N))` 的 PR 直接跳过，不重复添加。
- 已有行不改动、不重排、不改写文案。
- 新行按推荐时间倒序插入表头分隔线下方；同一天按 PR 号倒序。
- 榜单只保留近 30 天条目：删除推荐时间早于今天减 30 天的行。
- 简介列保留源文件的全角标点（如 `，`），不要替换成半角逗号。

## After editing

- 校验：新增 PR 各一行、按时间倒序、PR 号无重复、无超出 30 天窗口的条目。
- Do not commit or push. Leave `README.md` modified in the working tree.
- Report: 新增/删除行数、覆盖的日期范围、未能解析的 PR。
