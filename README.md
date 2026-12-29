# ⚽ 高考倒计时 · 战术板 / Gaokao Countdown Tactics

把备考当一场比赛来打：倒计时、每日打卡、六科目标、足球战术板、点球小游戏，全部装进**一个 HTML 文件**。
Treat exam prep like a football match: countdown, daily check-in, subject goals, a tactics board and a penalty game — all in **one single HTML file**.

## 功能 / Features

| 功能 Feature | 说明 Description |
|---|---|
| ⏳ 秒级倒计时 Countdown | 距离 **2027-06-07 09:00（北京时间）**高考的天/时/分/秒实时跳动，附高三进度条与每日一句。Live days/hours/minutes/seconds to the 2027 Gaokao, with a school-year progress bar and a daily quote. |
| 🔥 每日打卡 Check-in | 一键打卡，连击天数、累计天数、最长连击、本周打卡格子。One-tap daily check-in with streak, total, best streak and a weekly grid. |
| 🎯 六科目标 Subject goals | 语文/数学/英语/政治/历史/地理的当前分与目标分用滑杆编辑，自动算完成率与总分差距。Edit current/target scores for six subjects with sliders; completion % and total gap update instantly. |
| 🧭 足球战术板 Tactics board | 11 名球员可拖动摆位，内置 4-3-3 / 4-4-2 / 4-2-3-1 / 3-5-2 / 5-3-2 五种阵型一键切换。Drag all 11 players; switch between five preset formations. |
| 🥅 点球大战 Penalty game | 点球门选方向射门，守门员扑救（连进越多他读球越准），连击加分、最高分纪录。Pick a spot in the goal to shoot; the keeper reads you better as your streak grows. Combo scoring and a saved best score. |

| 🎉 庆祝动画 Celebration | 目标总分达成、打卡连击满 7 天、点球连进 3 球时全屏彩带庆祝。Confetti celebration when you hit your target total, a 7-day check-in streak, or 3 straight penalty goals. |

## 玩法 / How to play

1. **倒计时**：打开即看，每秒刷新。Just open the page — it ticks every second.
2. **打卡**：学完点「今日打卡」，连击别断。Tap check-in after studying; keep the streak alive.
3. **六科目标**：拖滑杆改分数，盯着总分差距缩小。Drag the sliders and watch the gap shrink.
4. **战术板**：手指/鼠标拖球员，点阵型按钮换阵。Drag players with finger or mouse; tap a formation to switch.
5. **点球**：点球门任意位置射门，进球 +10 分，连击额外加分。Tap anywhere in the goal to shoot; goals score 10 plus combo bonus.

## 用法 / Usage

- 直接用浏览器打开 `index.html` 即可，**无需联网、无需安装**。Open `index.html` in any browser — no network or install needed.
- 也可以部署到 GitHub Pages / 任意静态托管。Or deploy to GitHub Pages / any static host.
- 移动端适配，可「添加到主屏幕」当 App 用。Mobile-friendly; add to home screen to use like an app.
- 所有进度（打卡、目标、阵型、最高分）保存在浏览器 **localStorage**，只在本机，不上传。All progress is stored in your browser's localStorage only — nothing is uploaded.

## 技术 / Tech

- 单文件 HTML + CSS + 原生 JS，零依赖、零外部资源。Single-file HTML/CSS/vanilla JS, zero dependencies, zero external assets.
- Pointer Events 实现拖拽（鼠标+触摸统一）。Drag via Pointer Events (mouse + touch).
- 无个人信息、无密钥、无追踪。No personal data, no keys, no tracking.

## 许可 / License

MIT — 自由使用、修改、分享。Use, modify and share freely.
