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

## 日报重新运行与通知补发

在 **Actions → Daily digest → Run workflow** 中，根据当天的运行结果选择操作。手动运行默认勾选了 `quickstart`，补发外部通知时记得取消勾选。

| 场景 | 操作 |
| --- | --- |
| 日报 Issue 缺少部分论文评论 | 保持 `force`、`dry_run` 和 `notify_test` 关闭，重新运行。补发评论时会复用已缓存的深读报告。 |
| 邮件、飞书或企业微信发送失败 | 修复渠道配置后，取消全部勾选并重新运行。系统只重试上次发送失败且当前仍启用的渠道。 |
| 首次使用 `quickstart`，想确认通知配置是否可用 | 只勾选 `notify_test`。系统会向已启用的渠道发送测试消息，本次运行不会生成或补发日报。 |
| 需要重新生成当天的完整日报 | 只勾选 `force`。重新生成可能产生额外的模型调用费用。 |
| 只想验证模型和日报流程 | 只勾选 `dry_run`，然后在 Summary 查看试跑结果。试跑不会发布 Issue 或发送通知。 |

例如，首次发布时邮件发送成功、飞书发送失败，之后又启用了企业微信。当天按上表重试失败渠道时，系统只会补发飞书。邮件已经送达，企业微信在首次发布时未启用，这两个渠道都会跳过。

## LLM API 常见错误与解决方案

打开 **Actions → Daily digest** 中对应的运行记录，在 **Run daily pipeline** 步骤里找到报错。下表中的 Secrets 和 Variables 位于仓库的 **Settings → Secrets and variables → Actions**。

| 错误信息 | 常见原因 | 排查方法 |
| --- | --- | --- |
| `401 Unauthorized` | API Key 无效、过期或与服务商不匹配 | 核对 Secrets 中的 `LLM_API_KEY` 和 `LLM_BASE_URL` 是否对应同一服务商，必要时更新密钥。 |
| `429 Too Many Requests` | 请求频率超限或可用额度不足 | 查看错误详情和服务商控制台。触发限流时按提示等待后重试，额度不足时先检查账户余额和用量限制。 |
| `503 Service Unavailable` | 服务暂时不可用 | 查看服务商状态，稍后重试。若只有某个模型持续报错，可切换到可用模型。 |
| `model_not_found` | 模型名有误或当前账号无权访问 | 对照服务商的可用模型列表，检查 Variables 中的 `LLM_FAST_MODEL` 和 `LLM_DEEP_MODEL`。 |
| 请求超时 | 网络异常或模型响应过慢 | 核对 `LLM_BASE_URL`，再用下方命令分别测试两档模型，确认超时是否集中在某一档。 |

### 如何验证模型配置

在本地配置好与 Actions 一致的密钥、接口地址和模型名后，在项目根目录执行以下命令。

```bash
uv run gleaner check --ping-llm
```

命令会分别向 `fast` 和 `deep` 模型发送简短请求，逐项显示结果。若只有 `deep` 失败，优先核对 `LLM_DEEP_MODEL` 和该模型的访问权限。若本地两档都通过，但 Actions 仍然报错，请核对仓库中的 Secrets 和 Variables。

### 精排失败时的降级机制

如果 **Summary** 显示「LLM 精排没有成功，以下按向量相似度排序」，说明本次有候选论文，但没有一篇获得有效的 LLM 评分。系统会按向量相似度排序，日报中缺少模型生成的相关理由。

如果只有部分批次失败，其他批次仍有有效评分，系统会从已评分且达到 `min_score` 的论文中选取推荐。可在运行日志中搜索「精排失败」，查看对应批次的错误并对照上表排查。

配置步骤见[项目 README](../README.md#在-github-actions-上使用)，首次运行的预检查和验收记录见[首次运行](first-run.md)。
