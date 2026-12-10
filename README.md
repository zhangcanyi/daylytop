# 今日头条日更 · 文章仓库

`zhangcanyi/daylytop` — 存放每日头条图文的**正文与配图**。每天 07:00 自动生成并推送，09:00 从本仓库拉取**最新版**再发布到今日头条。

> 核心约定：**GitHub 里的版本就是发布版本**。在这里改了标题、正文或换图，09:00 发布时自动生效，无需通知任何人。

## 目录结构

```
2026-12-10/
├── article.md        # 正文（含主推标题、3 个备选）
├── review.md         # 自审报告 + 发布/核验记录
└── images/
    ├── 01.png        # 封面
    ├── 02.png        # 第 1 小节
    ├── 03.png        # 第 2 小节
    ├── 04.png        # 第 3 小节
    └── 05.png        # 第 4 小节
publish.js / *.log / verify-*.js   # 中间产物，不进仓库
```

仓库只保留**当天及之后**的目录正文；图片滚动保留最近 30 天（`git rm --cached`，本地 Obsidian 全量保留）。历史正文永久留档，不占空间。

## 改稿规范（重要 — 发布脚本按此解析）

在 GitHub 网页里改 `article.md` 时，请保持：

1. **主推标题**格式不变：`- **主推标题：**《你的新标题》`，发布脚本靠这行提取标题
2. `## 正文` 分隔符保留，正文写在其后
3. 小节标题用**纯文本**「一、xxx」，**不要加 `###`**（会被当正文发出去）
4. 图片占位写 `![配图1](images/01.png)`，独立成行，5 张分别落在封面与 4 个小节内
5. 文末**不要**追加「## 自审备忘」「## 备注」等段落（会被当正文发布）
6. 换图请保持文件名 `01.png`~`05.png` 与 1536x1024 横版，直接替换即可
7. 结尾站队题 + 关注钩子别删，互动数据靠它

改完直接保存（commit 到 main）即可，09:00 自动生效。

## 同步命令

```bash
cd "E:/Obsidian Vault"
python .workbuddy/sync_toutiao_github.py check              # 验证 SSH + 仓库连通
python .workbuddy/sync_toutiao_github.py push 2026-12-10   # 提交当天目录并推送
python .workbuddy/sync_toutiao_github.py pull 2026-12-10   # 拉最新版覆盖本地
python .workbuddy/sync_toutiao_github.py status 2026-12-10
```

手动「按 GitHub 最新版重发当天文章」：

```bash
python .workbuddy/sync_toutiao_github.py pull 2026-12-10
python .workbuddy/gen_toutiao_publish.py 2026-12-10
# 再按 SKILL.md 第 6 节跑发布链路
```

## 认证

专用 SSH 密钥 `~/.ssh/id_ed25519_toutiao`，通过 `~/.ssh/config` 的 `Host github-toutiao` 绑定，不影响其它仓库。公钥失效时到 https://github.com/settings/keys 重新添加。

## 定时任务

| 时间 | 动作 |
|---|---|
| 每天 07:00 | 生成 → 配图 → 自审 → **push 到本仓库**（不发布），留出改稿窗口 |
| 每天 09:00 | **pull 最新版** → 生成 publish.js → 自动发布 → 线上核验 → 交付 |

选 09:00 是因为后台实测早高峰发布展现显著高于晚间（11-09 07:09 发 6.6 万展现；11-06/11-07 改到 18:28、19:29 发，展现跌到 300 以下）。
