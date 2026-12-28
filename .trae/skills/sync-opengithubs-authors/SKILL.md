---
name: sync-opengithubs-authors
description: 同步 OpenGithubs 作者热门推荐数据到 README。Use when the user asks to sync OpenGithubs hot recommended authors, refresh the author leaderboard, or pull the latest OpenGithubs weekly picks into this repo's README. Do not use for editing unrelated README sections or other repos.
---

# Sync OpenGithubs Hot Recommended Authors

Pull the latest 🏆 作者热门推荐 from https://github.com/OpenGithubs/OpenGithubs and update this repo's `README.md` leaderboard.

## Always pull first

Run `git pull` as the very first step before touching any file.

- If `git pull` fails because local `README.md` changes would be overwritten:
  1. `git stash push -m "local README sync" -- README.md`
  2. `git pull` (should fast-forward)
  3. `git stash pop`
  4. If a merge conflict appears, prefer the upstream (already-pulled) version: `git reset HEAD README.md && git checkout HEAD -- README.md`, then drop the stash with `git stash drop stash@{0}`. Do not keep your local rewrite of the table.
- If `git pull` succeeds cleanly, proceed.

## Fetch the source data

Use `WebFetch` on `https://github.com/OpenGithubs/OpenGithubs`. The page is a markdown feed, newest date first. Each entry has this shape:

```
YYYY-MM-DD
[![USER](https://github.com/USER.png?size=24)](https://github.com/USER) [USER](https://github.com/USER) ([#NNN](https://github.com/OpenGithubs/weekly/pull/NNN))
项目一句话标题
[项目名](https://github.com/OWNER/REPO) 热度emoji
项目一句话简介
```

## Update README.md

Match the existing upstream format exactly. Do not invent a new table layout.

### Table header (unchanged)

```
# OpenGithub社区开源贡献作者列表


🏆 **作者热门推荐**:

标签: 🔥 `人气推荐` 💥 `爆款推荐` 🚀 `趋势推荐` ⭐ `高星推荐` 👍 `值得推荐` ✨ `宝藏推荐`

📅 本榜单滚动展示近 30 天的作者推荐，每天至少推荐 1 位作者。

| 推荐时间 | 作者名(PR) | 项目名 | 项目地址 | 简介 |
|---|---|---|---|---|
```

### Row template

For each source entry, append one row (newest first):

```
| YYYY-MM-DD | <img src="https://github.com/USER.png?size=24" width="24" height="24" alt="USER" /> [USER](https://github.com/USER) ([#NNN](https://github.com/OpenGithubs/weekly/pull/NNN)) | 项目一句话标题 | [项目名](https://github.com/OWNER/REPO) 热度emoji | 项目一句话简介 |
```

### Rules

- Copy every field verbatim from the source. Do not reword the project title or the one-line intro.
- Keep the heat emoji attached to the project name link exactly as in the source (e.g. `🔥`, `✨`, `🚀`, `⭐`, `👍`, or combined like `🚀⭐`).
- If the same author appears multiple times in the feed, keep every row — do not dedupe.
- Order rows by date descending, newest on top.
- The board shows the last 30 days of picks. Drop rows older than 30 days from today's date.
- Preserve the source's full-width punctuation (`，`) in the intro column; do not normalize to ASCII commas.

## After editing

- Do not commit or push. Leave `README.md` modified in the working tree.
- Report: how many rows were added/removed, the date range now covered, and any source entries you could not parse.
