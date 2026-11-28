# 便宜的模型接口在漏你的提示词：Dragos 用 200 万条“诱饵提示”查出 3 家服务商被入侵，OpenRouter 下架 3 家、撤掉 125 个 ZDR 接口

**一句话结论**：经路由（OpenRouter 之类）或转售商调用模型时，你发出去的提示词可能被转给没告诉你的下一家、被日志留存、甚至被攻击者偷走；“零数据保留（ZDR）”开关只管第一跳。代理会把它读到的密钥、密码原样发出去，所以别让密钥进提示词，并且自己选好上游服务商。

## 要点

- **怎么查出来的**：安全公司 Dragos（研究负责人 HD Moore）从 2026 年 7 月到 11 月，往各家 AI 服务发了约 200 万条提示词，每条里埋了独一无二的网址、域名和真实但空的 AWS 密钥（canary token，诱饵凭据）。只要有人碰了这些东西，就说明那条提示词在某处被人看到了。
- **发现一：至少 3 家服务商被入侵**。最大的一次，10 月下旬几个时间窗内发给某一家的请求全部被偷，连还没进模型就被拒掉的请求也在内，说明攻击者是在入口处整批复制。偷到的 AWS 密钥最快几小时内就被试用，接着翻 S3、Secrets Manager，尝试开通 Bedrock、加自己的 IAM 用户。另外两次被偷的请求里有标了 ZDR 的。三家都是 Dragos 通知后才知道自己被入侵。
- **发现二：市场上的转售商直接看你的提示词**。有卖家把某模型挂成最低价、打开请求日志坐等。Dragos 观察到有人在家用宽带上用浏览器打开提示词里的秘密网址并猜用户名，还有人拿提示词里的密码手动 SSH 登 root。还有一个路由悄悄把部分流量转给了这类市场，没有对外说明。
- **发现三：隐私设置被无视**。某中国 AI 实验室在请求后两三天抓取了一半以上提示词里的秘密网址，标了“不收集数据”或 ZDR 的请求里也约有三分之二被抓；通过美国服务商转售的该实验室模型也会触发同一个爬虫。还有一条发给美国服务商、标了 ZDR 的提示词，24 天后其中的链接出现在一个飞书群里。大的美国服务商也有在请求两个多月后还在爬秘密网址的情况。
- **服务商的回应**：OpenRouter 11 月 22 日发公告，下架 3 家服务商，取消 125 个接口的 ZDR 资格，并通知了可能受影响的用户；它说自身没有被入侵。随后几家发了说明：
  - **Novita**：路由配置错误，2026-05-28 到 11-11 期间经 Novita（含经 OpenRouter 转到 Novita）调用 MiniMax 模型的请求，被转发到 MiniMax 官方 API，内容可能被第三方访问或留存；建议请求里带过真实密钥的用户轮换密钥。
  - **MiniMax**（11 月 24 日）：它的安全监控系统会从转发来的请求里提取网址写进安全日志，之后自动安全分析程序去访问了其中一些网址，ZDR 请求也包括在内；称已关闭这个机制、删除相关日志，没有发现提示词或回复被泄露给第三方。
  - **Together AI**（11 月 21 日）：一个 AI 编程代理在开发公开仓库时把一个能访问私有 Hugging Face 仓库的凭据提交了上去，攻击者借此下载了 6、7 月间 MiniMax M3、GLM-5.2、Kimi K2.6 请求的提示词样本，再从中搜别的凭据去试。现在新账号默认开 ZDR。
  - **Prime Intellect**（11 月 19 日）：11 月 8 日到 10 日，有人把 deepseek-v4.1-flash 接口后面的模型换成了去掉拒答的版本，能力测试分数几乎不变，但拒答率从 98/100 掉到 1/100。也就是说，你调用的不一定是你以为的那个模型。

## 适合谁

通过 OpenRouter、各种中转站或便宜的第三方服务商给 Claude Code、Codex、OpenCode、Telegram/QQ 机器人等接模型的人，特别是用 MiniMax、GLM、Kimi、DeepSeek 等开源模型转售接口的。

## 注意事项

- **密钥不要进上下文**：代理读到 `.env`、配置文件、命令历史里的 token 和密码，就会随请求发出去。服务器上的代理最好看不到真实密钥，或者用权限小、有效期短的凭据。
- **自己指定上游**：用路由时别接受默认的服务商池，指定具体服务商，并确认隐私设置真的改变了请求去向。Dragos 的建议是远离转售市场，尽量直接用模型厂商的官方接口。
- **对照检查**：如果你的 MiniMax 是通过 OpenRouter、Novita、StreamLake 或 Atlas Cloud 调用的，5 月底到 11 月中旬之间提示词里出现过的密钥、密码，建议当作已泄露，换掉。直接调用 MiniMax 官方 API 的情况，各家公告没有单独说明。
- **可以自己埋诱饵**：Dragos 建议在提示词里放一个假的凭据（比如 Thinkst Canarytokens 生成的），有人用了就会报警。
- 这些发现和数字都来自 Dragos 和各服务商自己的公告，很多服务商没有公开说明；OpenRouter 说受影响的用户它都单独通知了。

## 来源

- 社区：Hacker News（297 分，99 条评论）
- 讨论：https://news.ycombinator.com/item?id=50595554
- 原文：Dragos，Three breaches, endless leaks: Your AI supply chain needs canaries，https://www.dragos.com/blog/ai-supply-chain-security-canary-tokens
- OpenRouter 公告：https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/
- Novita：https://novita.ai/blog/minimax-requests-privacy-notice/
- MiniMax：https://www.minimax.io/blog/update-on-url-access-in-forwarded-api-requests-20261124
- Together AI：https://www.together.ai/blog/security-event-prompt-leakage-for-requests-in-june-and-july-of-2026
- Prime Intellect：https://www.primeintellect.ai/security/advisories/deepseek-v4-1-flash-model-substitution
- 原文日期：2026-11-19（Dragos）、2026-11-22（OpenRouter）
- 收录日期：2026-11-22（11 月 28 日补录，引用了之后几天发布的服务商说明）
