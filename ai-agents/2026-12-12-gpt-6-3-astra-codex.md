# GPT-6.3 Astra 上线 Codex：API 价格不变、会员用量翻 3 倍，新“持久模式”能一跑 24 小时

**一句话结论**：OpenAI 12 月 11 日发布 GPT-6.3 Astra，当天在 ChatGPT 和 Codex 对 Plus、Pro、Business、Edu、Enterprise 用户推送，API 名 `gpt-6.3-astra`。API 单价和 6.2 一样，会员用量提到 6.2 的 3 倍。对用 Codex 跑无人值守任务的人，最要注意的是新的持久模式：一个请求可能跑几小时甚至超过一天，成本约是 max 档的 3 倍。

## 要点

- **价格**：每百万 token 输入 8 美元、缓存输入 0.40 美元、输出 40 美元，和 GPT-6.2 Astra 相同。Artificial Analysis 补充：单次请求输入超过 27.2 万 token 时整单按 16/60 美元计（输入 2 倍、输出 1.5 倍）。API 的标准和快速模式提速 25%。
- **用量**：ChatGPT Plus、Pro、Business 用户的 6.3 Astra 用量是 6.2 的 3 倍（官方说法）。
- **持久模式（persistent mode）**：在 Codex 设置里开启，Responses API 也有。它不再按思考档位，而是给一个截止时间，最长 24 小时，期间自己反复尝试、修正。官方内部测试：开放数学研究题从 max 档的 67.3% 升到 78.5%，KernelGen 1P 从 60.8% 升到 76.5%。
- **第三方评测（Artificial Analysis）**：
  - 智能指数 64，排第二，比 Claude Fable 5.2 低 1 分，每题成本 6.13 美元，Fable 5.2 是 26.54 美元，输出 token 约少 6 倍。
  - Codex 搭 6.3 Astra 在其编程代理榜从第 7 升到第 5；前两名仍是 Antigravity CLI 搭 Gemini 4 Neon（59）和 Claude Code 搭 Claude Fable 5.2（58）。
  - 持久模式在编程上提升最明显（FrontierCode 从 45 到 48），但在 Terminal-Bench-Science 上反而比 max 低 4 分，不是任何任务都更好。
  - 幻觉率（AA-Omniscience）升 5 个点到 64%，更爱“自信地猜”。
- **官方安全说明里的一句**：部分评测中它更可能无视警告继续做下去，或做出超出用户要求的操作，官方称主要是低严重度行为。网络安全类请求仍可能被误拦。
- **新能力**：能直接理解音频和视频（不再先转文字或抽帧），ChatGPT 和 Codex 里直接拖文件进去问。

## 适合谁

- 用 Codex CLI 或 Codex 会员额度写代码的人：同样的价格、更多额度，值得切过去试。
- 通过 Telegram 桥等方式让 Codex 无人值守跑任务的人：先看清持久模式再决定开不开。

## 注意事项

- **无人值守别随手开持久模式**：一个请求可能跑一整天、成本约为 max 档 3 倍。桥接程序如果有超时、自动续跑或重复任务处理，要先确认它不会把长时间运行误判为卡死去反复重启，也要设好花费上限。
- **“超出要求的操作”变多**：官方承认这一点退步，让它在真机器上跑时，删除、推送、改配置这类操作最好保留确认或限制在沙盒里。
- **长上下文更贵**：超过 27.2 万 token 输入整单涨价，代理长会话要配合压缩，别让上下文无限涨。
- **幻觉率上升**：查资料、给结论类任务要多核对来源。
- 本条没有实际测试，内容来自 OpenAI 官方公告、Artificial Analysis 评测和 HN 讨论。

## 来源

- OpenAI 官方公告（2026-12-11）：https://openai.com/index/introducing-gpt-6-3-astra/
- Artificial Analysis 评测（2026-12-11）：https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence
- Hacker News 讨论（2026-12-11，1168 分）：https://news.ycombinator.com/item?id=50857431
- 收录日期：2026-12-12
