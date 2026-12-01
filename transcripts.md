# 制作过程记录（transcripts）

赏金：make.fun 九秒视频赏金
赏金页：https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600

## 时间线（北京时间，2026-12-01）

- 00:15 在浏览器中核对赏金规则，确认视频要求、截止时间与提交方式。
- 00:18 获取 play code（参赛码）`makefun-postcard-baguette-onion` 和 referral code（推荐码）`fsgt9kgb`。
- 随后生成倒计时视频：9 秒倒计时，排行榜定格锁定，720x1280、9:16 竖屏。
- 使用 ffmpeg，按官方配方叠加 9:16 referral end card，并在 end card 中填入推荐码 `fsgt9kgb`。
- 00:27 交付视频。
- 08:02 用户在 X 发帖，帖子链接：https://x.com/faidilmk96357/status/2127553891541934163

## 提交材料

- 本仓库：https://github.com/mkfaidil-byte/nine-seconds-makefun
- `POST.json`：只包含上述 X 帖子链接。
- `main.ts`：把仓库根目录的 `POST.json` 原样复制到 `output/POST.json`（Node 22 标准库）。
