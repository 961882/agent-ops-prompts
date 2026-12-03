# agent-ops-prompts

Ray 实操后沉淀下来的操作 prompt。

每一份都是先在真实账号上走通一遍，再把流程写成 prompt。把它贴给一个能操作浏览器的 agent，agent 会按步骤一步一步做完；遇到登录、两步验证、填卡、付款这类只能本人做的步骤，它会停下来交给你。

## 目录

| Prompt | 做什么 | 实测日期 |
|---|---|---|
| [领取 Google AI 订阅每月的 Google Cloud 赠金](prompts/claim-google-ai-monthly-gcp-credit.md) | 把 Google AI Pro / Ultra 订阅每月送的 GCP 与生成式 AI 赠金（$10 到 $100）领进结算账号，并核对到账 | 2026-12-02 |
| [用 GCP 赠金开一台台湾机房 VPS（asia-east1）并设预算提醒](prompts/create-gcp-taiwan-vps-with-credit.md) | 用已领到的 GCP 赠金开一台台湾 2核4G Linux 服务器（e2-medium），并设每月预算提醒（取消「其他节省」） | 2026-12-03 |

## 怎么用

1. 准备一个能操作浏览器的 agent（Claude Code、Codex、browser-use 这类都可以），让它用你平时登录着账号的那个浏览器。
2. 打开目录里的 prompt 文件，把代码框里的内容整段复制给 agent，填好开头的几项。
3. agent 每做完一步会告诉你看到了什么、点了什么。它停下来问你的地方，都是需要你本人确认或动手的地方。

## 每份 prompt 的写法

- 每一步都写清四件事：打开哪里、应该看到什么、做什么、怎么确认做成了。
- 登录、两步验证、填卡、付款、选国家和地区，都由本人来做，agent 不碰。
- 会产生费用或不能撤回的点击，agent 必须先说明后果，等本人同意再点。
- 实测过的和没实测过的分开标注。

## 提醒

页面文案和入口会变。每份 prompt 都写了实测日期和当时的页面语言，对不上的时候以页面实际显示为准，让 agent 停下来问你。

作者：Ray（X：@cuitianyu）
