# 分支状态

| 分支 | 用途 | 基线 | 当前状态 | 后续归宿 |
|---|---|---|---|---|
| `main` | 远端稳定主线与未来公开基线 | 2026-09-01 创建仓库时的已验收 `dev` | 长期保留；`v1.0.0` 首个正式版由 `dev` 通过 PR 合入后在 merge commit 打 tag | 后续仅接收已验收的 `dev` 内容；公开前另做安全与开源边界审查 |
| `dev` | Star History 首期实现与后续修复 | `main` | 当前开发分支，跟踪 `origin/dev`；`v1.0.0` 发布内容由本次 PR 合入 `main` | 发布后继续承载日常开发，后续已验收内容再通过 PR 合入 `main` |
| `feature/1.9.9` | Starcat App 1.9.9 联动；暂无该仓业务任务，不改 API 版本 | `dev@398671e831cf9e18471d1a12870b083988e9ffd8` | 开发中；本地 `supports/starcat-history-api` | 验收后合回本仓 `dev` |

本仓库与 Starcat 主仓库、`supports/starcat-api` 均为独立 Git 项目；父目录只用于本地工作区管理。
