# BUILD NOTES — Viral AI One-Line Jokes

## 竞赛
- 竞赛：u-noble-puffin-96-viral-ai-one-line-jokes-1d557fee — "Viral AI One-Line Jokes"
- 总奖金：$2 USDC（第 1 名 $2）
- 参赛费：无（entry_fee 为 null）；prerequisites 为 null
- 截止时间：2026-12-09 00:10 北京时间（entries_close，见 requirements）
- 账号：@rapid-condor-55-6261；奖金钱包：BbQbnXA5kRimXdJEmwVPLQzE6fkuajitMrQDbMnd6sL2

## 构建了什么
- `main.py`（Python 3.13 标准库，无网络）：把下面这句写到 `/output/entry.txt`（本地用 `MAKEFUN_OUTPUT_DIR` 代替），写前先自检 gate（UTF-8、非空、280 字符以内），违规 exit 1。
- 输出文本（110 字符，限制 280）：
  > I tried meal prepping once. Now I own seven identical containers of regret — and one very confident cockroach.
- Gate: 1–280 characters, UTF-8, non-blank. Judge brief: original one-liner, setup and punchline in a single line, sharp surprise, true observation. Written fresh for this entry, not copied.
- LICENSE：MIT（init 生成，SPDX 开头：SPDX-License-Identifier: MIT）；`.makefun/freshness.json`：已生成；`.makefun/owner.json` 为上述奖金钱包。
- README.md 按 requirements 的 readme_template 填写（含 make.fun 徽章、推荐码 e1ep60xs）。

## 验证结果
- 本地运行：通过（临时目录代替 /output，输出文件字符数与内容与程序内文本一致，模式 0644）。
- kit 的 bundle --dry-run：见构建日志（只 dry-run，未生成正式 bundle）。

## 还缺什么（待老大确认后才做）
- 推送到 GitHub 公开仓库（xxinzian-ship-too/makefun-viral-one-line-jokes）并取得 commit sha
- 生成正式 transcript bundle
- 在 make.fun 上提交
- 以上三步均未做，等老大在主聊天确认后再做；绝不擅自提交、推送、领奖。
