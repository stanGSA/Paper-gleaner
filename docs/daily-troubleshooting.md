# 日报发布排查

在 GitHub 的 **Actions → Daily digest** 打开当天的运行记录，先看 **Summary**。正式发布后，Summary 会给出日报 Issue 的链接。

| 运行结果 | 排查方法 |
| --- | --- |
| 试跑成功，没有 Issue | 检查是否勾选了 `dry_run`。确认试跑结果后，取消 `dry_run` 和 `notify_test` 再手动运行一次。 |
| Summary 显示缺少配置 | 按引导 Issue 或 Summary 的清单补齐配置，再重跑。首次发布可保留 `quickstart`，先确认基础日报可用。 |
| Issue 显示没有新论文 | 查看 Summary 中的抓取结果。RSS 没有公告条目时，正式运行会尝试从 arXiv API 补抓最近 7 天提交的论文。检查 `sources.arxiv.categories`，以及 `sources.arxiv.fallback_max_results` 是否设成了 `0`。RSS 有公告但全部被过滤时，检查 `include_cross_list` 和 `include_replace`。 |
| Issue 显示没有论文达到阈值 | 先查看当天的候选和相关理由，再判断是否需要调整兴趣描述或 `min_score`。 |
| 已有日报 Issue，但邮件、飞书或企业微信未收到 | 确认本次是否启用了 `quickstart`，它会跳过额外通知。完整运行中如果有渠道发送失败，可等北京时区 11:30 的工作日兜底运行，或手动重跑并保持 `force` 关闭，补发失败的渠道。 |

如果 Summary 提示抓取不到论文，工作日的 11:30 兜底运行会再次尝试抓取，并更新当天已有的说明 Issue。

配置步骤见[项目 README](../README.md#在-github-actions-上使用)，首次运行的预检查和验收记录见[首次运行](first-run.md)。
