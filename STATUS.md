# 免费模型状态板

最后核实：2027-01-01

| 服务商 | 模型 | 官方免费档额度 | 状态 | 微测汇总 | 最后核实 |
|---|---|---|---|---|---|
| Google Gemini | gemini-helium | 免费档输入/输出免费；具体限额按项目计、官方页面未公布数字，待核实 | 可用 | 待首次周测 | 2027-01-01 |
| OpenRouter | 具体 `:free` 模型（待钉名，禁用自动路由） | `:free` 变体 20 次/分钟、50 次/天 | 候选 | 未测 | 2027-01-01 |
| Cloudflare Workers AI | 待钉名模型 | 每天 10,000 Neurons，UTC 00:00 重置 | 候选 | 未测 | 2027-01-01 |
| Groq | openai/gpt-oss-120b | 10 次/分钟、100 次/天、8K tokens/分钟、200K tokens/天（官方限额页概要，账号页为准） | 候选 | 未测 | 2027-01-01 |

## 来源（官方页面）

- Google Gemini 定价页：https://ai.google.dev/gemini-api/docs/pricing
- OpenRouter 免费模型页：https://openrouter.ai/collections/free-models
- Cloudflare Workers AI 定价页：https://developers.cloudflare.com/workers-ai/platform/pricing/
- Groq 限额页：https://console.groq.com/docs/rate-limits

## 说明

- 状态含义：可用 = 已实测能调通；候选 = 官方免费档已核实、待实测；已停 = 官方停用或调不通；待核实 = 额度或状态还没对官方页确认。
- 微测汇总只写通过/未通过，不记录调用细节。
- 每月巡查更新额度与新/停模型，每周微测更新汇总状态。
