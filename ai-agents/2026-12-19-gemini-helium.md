# Gemini Helium 发布：免费档能用，比 Hydrogen 省 40% 输出 token；换模型前先看 PDF 和输出上限两处变化

**一句话结论**：Google 12 月 18 日发布 Gemini Helium（`gemini-helium`），接替 Gemini Hydrogen，Gemini API 免费档当天就能用；拿免费 key 跑代理的话值得试，但免费档的提示词会被拿去改进产品，也不能用 Google 搜索接地。

## 要点

- **定位**：给高频、量大的任务和并行子代理用的快模型。官方说默认思考档下和 Hydrogen 最高分持平，输出 token 少 40% 以上；内部实测编程花费低 20% 到 30%，xhigh 档每轮编程最快快一倍。
- **代理行为**：官方内部评测里，没被要求的操作减少一半以上，编造的说法减少近一半，重复读文件少 54%，开发者撤销它改动的次数少 40%。这些都是 Google 自己的数字。
- **价格**：付费档每百万 token 输入 1.5 美元、输出 7.5 美元（含思考 token），和 Hydrogen 一样；上下文 100 万 token。免费档输入输出都免费。
- **免费档的限制**（官方价目表）：
  - 免费档的内容会被用来改进 Google 的产品，付费档不会。
  - Google 搜索接地和地图接地免费档不能用。
  - 免费档每分钟、每天能调多少次，官方速率限制页没列出 Helium 的具体数字，要到 AI Studio 里看自己的额度。
- **思考档位**：新增 `minimal`（几乎不思考），共五档 `minimal`、`low`、`medium`、`high`（默认）、`xhigh`。聊天、分类这类轻活可以调到 `minimal` 省额度。
- **已经接上的工具**：Hermes 官方 Google 插件 12 月 18 日合并了 1.2.0，API key 用户的模型列表里加了 `gemini-helium`（默认模型不变）；GitHub Copilot、Google Antigravity 当天也上了。Gemini CLI 截至 12 月 18 日的几个发布版本说明里没提到 Helium。

## 从旧模型换过来要注意

- **从 Gemini 4 系列换**：请求格式不变，改模型名就行，另有三处默认行为变了：
  - PDF 默认只发 288 DPI 的页面图片，不再一起附上抽出来的文字。要原文字，得把 `content_layers` 设成 `["page_image", "page_text"]`。
  - 视频没指定 `processing` 时默认 `auto`，后台任务（`background: true`）则退回 `static`。
  - 可以试 `minimal` 档。
- **从 Gemini 3.8 Flash 及更早换**：3.8 Flash 输入 100 万、输出 64K 是分开算的；Helium 是输入、思考、输出共用一个 1,048,576 token 的窗口，单次输出默认和上限都是 65,536。代码里写死的小 `max_output_tokens` 要删掉或调高。

## 适合谁

用免费 Gemini API key 跑机器人、CLI 或子代理的人；需要一个便宜又快的执行模型，配合大模型做规划的人。

## 注意事项

- 性能和代理行为的数字都来自 Google 官方博客和内部评测，没有第三方复现；本条也没有实际调用测试。
- 免费档内容会被 Google 用于改进产品，别把密钥、密码或私人数据放进提示词。
- 免费档速率上限要以 AI Studio 里显示的为准。
- 用 Gemini CLI 的，等官方发布说明里写明支持再改默认模型。

## 来源

- 社区：Hacker News（当天首页，630 分）
- 原文：<https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/>
- 官方迁移说明：<https://aistudio.google.com/docs/whats-new-gemini-helium>
- 官方价目表：<https://ai.google.dev/gemini-api/docs/pricing>
- Hermes 插件更新：<https://github.com/NousResearch/hermes-official-plugins/pull/1023>
- 原文日期：2026-12-18
- 收录日期：2026-12-19
