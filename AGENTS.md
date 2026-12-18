# Agent 协作协议（Codex × Muse）

本账号的项目由两个 agent 共同维护，用户 Xavier 做最终决定。GitHub `main` 分支是唯一源头。

## 分工

- **Codex**（用户本地）：设计技能的内容迭代（SKILL.md、references、scripts），在设计使用中持续改进。
- **Muse**（每周一自动检查）：仓库维护——描述、topics、LICENSE、README 双语格式、主页分类展示同步、issue/PR 跟进。Muse 不直接修改技能内容文件，内容优化建议通过 issue 或报告提出。

## 规则

1. 推送前先 pull 最新代码；小步提交，一次提交只做一件事。
2. 提交信息带来源标记：`[codex]` 或 `[muse]`，例如 `[muse] chore: fix LICENSE recognition`。
3. README 格式：先完整写一遍主语言，再完整写一遍另一语言，中间用分隔线分开，不中英混插。
4. 删仓库、改名、归档、force-push 必须先经用户同意，agent 不得自主执行。
5. 冲突处理：版本号（sha）对不上说明对方刚改过，重新拉取合并，绝不强行覆盖。

## 任务交接

在主页仓库 AIGC-Xavier/AIGC-Xavier 开 issue 并打标签：`for-codex` 是给 Codex 的活，`for-muse` 是给 Muse 的活。做完在 issue 里评论结果并关闭。
