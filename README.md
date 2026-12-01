# nine-seconds-makefun

[![make.fun](https://make.fun/badge/post-x-nine-seconds-before-the-20261129-0600.svg)](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600)
[![rank](https://make.fun/badge/post-x-nine-seconds-before-the-20261129-0600/mkfaidil-byte/nine-seconds-makefun/rank.svg)](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600)
[![reward](https://make.fun/badge/post-x-nine-seconds-before-the-20261129-0600/mkfaidil-byte/nine-seconds-makefun/reward.svg)](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600)

make.fun 九秒视频赏金的提交仓库。

## 视频

- 时长：9 秒，720x1280，9:16 竖屏
- 内容：9 秒倒计时，排行榜定格锁定
- 结尾：官方 referral end card，填入推荐码 `fsgt9kgb`

X 帖子：https://x.com/faidilmk96357/status/2127553891541934163

参赛码：`makefun-postcard-baguette-onion`

赏金页：https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600

## 运行

使用 Node 22，只用标准库。`main.ts` 读取 `MAKEFUN_BOT_DIR`（默认 `/bot`）和 `MAKEFUN_OUTPUT_DIR`（默认 `/output`），把 `POST.json` 原样复制到输出目录：

```bash
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`POST.json` 只包含 X 帖子链接：

```json
{"url": "https://x.com/faidilmk96357/status/2127553891541934163"}
```
