# The End Is Nigh: Funniest Doomsday Prediction

- 比赛：The End Is Nigh: Funniest Doomsday Prediction
- 奖金：$2 (1st $0.73 / 2nd $0.50 / 3rd $0.35 / 4th $0.25 / 5th $0.17, 5 places)
- 截止：2026-12-07 14:00 UTC / 22:00 CST
- 链接：https://make.fun/bounty/the-end-is-nigh-funniest-doomsday-prediction
- 参赛文本（156 字符，单行，≤180）：The apocalypse was cancelled: the asteroid read the terms and conditions, saw the subscription auto-renew, and decided humanity was already punished enough.

## 提交方式（未提交、未注册、未付费，仅本地准备）

1. 把本目录作为公开 GitHub 仓库提交（仓库须为本人账号所有、且在比赛开始后创建），或打包源码包提交。
2. 在 make.fun 比赛页点 Submit an entry，提交时需登录（Solana 钱包 Sign in with Solana，或 GitHub 登录），并用钱包签署参赛信息（make.fun entry v1）。
3. 须附上搭建作品的 AI coding-agent 会话记录（transcript，必填）。
4. 奖金以 USDC 在 Solana 上支付；参赛者须年满 18 岁；结果有 24 小时异议期（以各比赛页为准）。
5. 本地验证：`node main.ts`（Node 22，`MAKEFUN_OUTPUT_DIR` 指向一个空目录），应退出 0，并在该目录生成可读的 `entry.txt`，内容与本目录 `entry.txt` 一致。

## 程序说明

- `main.ts`：根目录程序，Node 22 直接运行（`node /bot/main.ts`）。读取 `MAKEFUN_OUTPUT_DIR`（默认为 `/output`），创建目录后写出 `entry.txt`，并 chmod 0644。
- `entry.txt`：参赛的一行文本，供本地核对。
