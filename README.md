# 字母特勤队：雷霆防线

**一个给孩子练键盘指法的免费开源打字闯关游戏。** 匪徒从哨塔往下扔字母炸弹，按下炸弹上的字母键，特警就会自动开枪把它击落。单文件 HTML，打开浏览器就能玩，不联网、不注册、不收集任何数据。

**在线试玩**：https://nicholasgolden111.github.io/letter-strike/
**直接下载**：[`index.html`](index.html)（右键“链接另存为”，双击即可离线玩）
**许可证**：[MIT](LICENSE) · 可自由游玩、修改、再分发（保留版权与许可声明）

> 最初是给家里 10 岁孩子练指法做的，后来补齐了 37 关难度曲线、自由练习、姓名档案与进度续玩，整理成开源版。角色与场景为原创卡通战术风，没有使用任何商业游戏的素材、名称或商标。

## 截图

| 开始界面：姓名档案与续玩进度 | 闯关战斗：炮管跟着目标走 |
| :---: | :---: |
| ![开始界面](docs/screenshots/start.jpg) | ![闯关战斗](docs/screenshots/gameplay.jpg) |
| **自由练习：自己定速度** | **过关结算：星级、鼓励与返回主界面** |
| ![自由练习](docs/screenshots/practice.jpg) | ![过关结算](docs/screenshots/clear.jpg) |

## 游戏特色

- **真的在练指法**：屏幕键盘、炸弹外圈按 8 根手指分色，最紧急的炸弹键位会跳动提醒；内置“指法图”，带 F / J 定位凸起提示。
- **37 关慢慢加难度**：20 枚/分钟起步，每关 +5，最高 200 枚/分钟；下落时间从 10.5 秒逐步缩短到 1.95 秒，每关只快一点点。
- **自由练习**：20～200 枚/分钟自选（步进 5），练 1 分钟；不计入闯关成绩，也不影响闯关进度。
- **玩家档案与续玩**：输入名字就是一个独立档案；过关自动存档，下次打开可直接“继续任务 · 第 N 关”，保留累计得分与已拿星星。
- **过关正反馈**：37 条不重复的过关标题与鼓励语、星级评级、勋章、彩带、号角；失守也有具体建议。
- **原创合成音乐**：Web Audio 实时合成配乐（BPM 随关卡从 102 升到 130）以及枪声、爆炸、倒计时和过关号角，没有任何外部音频文件。
- **单文件、零依赖**：HTML / CSS / JS / SVG / 音频合成全部在 `index.html` 里；无构建、无 CDN、无跟踪、可离线运行。

## 怎么玩

| 操作 | 作用 |
| --- | --- |
| `A`～`Z` 字母键 | 按下炸弹上的字母，特警自动开枪击落；大小写均可 |
| `Esc` | 暂停 / 继续；关闭练习设置或指法图；在结算页返回主界面 |
| `Enter` / 空格 | 确认、开始、继续下一关、再练一次 |
| 鼠标 / 触屏 | 可以点击屏幕下方的彩色键盘键帽来击落炸弹 |
| 右上角按钮 | 音乐开关、指法键盘显示/隐藏、暂停 |

规则：

- 每关 3 格护盾，漏掉 3 枚炸弹防线失守；按错键不扣分，但会打断连击并计入命中率。
- 得分 = 10 × 当前关卡 × 连击倍率（连续命中 5 次 ×2，10 次 ×3）。
- 过关至少 1 星；**三星 = 零漏弹且命中率 ≥95%**，没到三星但命中率 ≥85% 为二星，其余一星。
- 中途关闭页面：已通过关卡的进度、得分和星星都保留，下次从下一关开始；本轮正在打的那一关需要从该关起点重打。
- 自由练习打满 1 分钟或漏 3 枚后出现练习结算，可以“再练一次 / 调整速度 / 返回主界面”。

## 进度与成绩存在哪里

- 全部存在当前浏览器的 `localStorage`，键名 `letter-alpha-typer-save-v1`（当前数据版本 2），不联网、不上传。
- 同一浏览器、同一网址下有效；换浏览器、换电脑、清浏览器数据或用无痕模式都不会同步。把 `index.html` 发给别人，只带走游戏，不带走你的成绩。
- 不同名字的档案、进度、星星互相独立；名字最多 12 个字。音乐、音效、指法键盘开关、上次练习速度是全局设置。
- 旧版单人存档（没有 `players` 字段）载入后先归到“特勤队员”；如果旧档还没开始新一局，第一次登记新名字时会自动把旧成绩过继给这个名字。

## 本地运行

1. 下载或 clone 本仓库。
2. 双击 `index.html`，用桌面浏览器打开即可。
3. 不需要安装、构建或联网。

建议使用电脑物理键盘；实测主要针对桌面 Chromium 内核（Chrome / Edge），覆盖 1024×768 到 1920×1080 的常见桌面分辨率，以及 800×600 可滚动布局；其它现代浏览器未逐一实测。浏览器限制自动播放，第一次点击或按键后才会出声。

## 自己改着玩

所有代码都在 `index.html` 里。文件开头是 CSS 变量，`<script>` 顶部是主要参数：

| 想改什么 | 找哪里 |
| --- | --- |
| 关卡数量、起始速度、每关增量、落速 | `START_RATE`、`RATE_STEP`、`LEVEL_COUNT`、`LEVELS` 及其生成公式 |
| 护盾数量、评级标准 | `MAX_SHIELDS`、`completeLevel()` 里的 `stars` 计算 |
| 手指分色、键位归属 | `FINGERS` 与 `:root` 里的 `--f-*` 颜色变量 |
| 过关标题、鼓励语 | `CLEAR_TITLES`、`CLEAR_PRAISES`（两个数组要同步增删） |
| 练习速度范围 | `PRACTICE_MIN` / `PRACTICE_MAX` / `PRACTICE_STEP`，以及设置弹窗滑块的 `min/max/step` |
| 配乐 | `Sound` 模块里的 `PROG`、`MELODY`、`ARP_PAT`、`BASS_GATE` 和 BPM 公式 |
| 存档结构 | `defaultSave()`、`loadSave()`、`persist()`；改结构时记得做版本迁移 |

小提示：在网址后加 `?debug=1` 会挂载 `window.__game` 调试入口（正常游玩不加载，不影响任何界面和存档）。改完刷新即可；总关卡数 `TOTAL_LEVELS` 会自动带到界面与星级上限。

## 参与贡献

- 欢迎 Issue 和 PR：修 bug、调手感、加新玩法、改进无障碍、补英文翻译都可以。
- Fork 后新建分支修改，提交 PR 时说明改了什么、怎么测的。
- 保持 `index.html` 单文件、离线可玩；不要加入广告、跟踪脚本或外链资源；保持适合儿童的内容。

## 已知限制

- 主要为电脑物理键盘设计；手机 / 平板能打开，屏幕键盘也能点，但体验不如实体键盘。
- 成绩只存本机浏览器，没有账号系统、云同步或在线排行榜。
- 中国大陆部分网络访问 GitHub Pages 可能较慢或不稳定；游戏文件本身可离线运行，也可以自行部署到任意静态托管。
- 没有后端和构建步骤，改完文件即生效。

## 许可证

[MIT](LICENSE) © 2026 Letter Strike contributors

可以自由使用、复制、修改、合并、发布、分发、再许可和/或出售本软件的副本，只需在副本中保留版权声明与许可声明。游戏按“现状”提供，不附带任何担保。

角色、场景、界面与配乐均为本项目原创或程序生成；与《三角洲行动》等任何商业游戏无关，未使用其素材、名称或商标。

## English

**Alpha Typer: Thunder Defense** is a free, open-source browser typing game for kids (originally built for a 10-year-old learning touch typing). Bandits drop letter bombs; press the matching letter key and the tactical officer shoots them down.

- 37 hand-tuned levels: 20 to 200 bombs per minute (+5 per level), about one minute each, with progressively faster falls.
- Free practice: choose 20–200 bombs/min (step 5) and train for one minute without touching campaign records.
- Finger-color-coded on-screen keyboard and finger map; player profiles, auto-saved progress, resume from the next level.
- Single self-contained `index.html`: no build, no dependencies, no network requests; original art and Web Audio synthesized music/SFX.
- Play: open `index.html` in a desktop browser, or enable GitHub Pages for this repository (main / root).
- License: MIT. Issues, PRs and forks are welcome. Not affiliated with any commercial game; all assets are original.
