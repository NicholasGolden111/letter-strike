# 发布到 GitHub：新手一步步来

这份清单按“第一次用 GitHub”来写。全程只需要浏览器，不用写代码、不用命令行；大约 15 分钟，其中 Pages 生效通常等 1～3 分钟。

> 本仓库已经按这套流程发布上线：在线试玩 <https://nicholasgolden111.github.io/letter-strike/> 。下面保留完整步骤，方便你日后把项目搬到自己账号，或者教别人发布；文中 `YOUR_GITHUB_NAME` / `letter-strike` 是示例占位符。

## 0. 先分清两个“页面”

| 是什么 | 地址长什么样 | 靠什么显示 |
| --- | --- | --- |
| **仓库首页**（项目介绍页） | `https://github.com/你的用户名/letter-strike` | GitHub 自动渲染仓库里的 `README.md`，截图、玩法、许可证都在这里 |
| **在线试玩页**（能玩的网页） | `https://你的用户名.github.io/letter-strike/` | GitHub Pages 免费托管仓库根目录的 `index.html` |

两个都不需要另做网站：`README.md` 就是仓库首页；`index.html` 本身就是可玩的网页。下面的步骤会把两个都开起来。

## 1. 发布前检查（30 秒）

本目录应该包含：

```text
index.html                 游戏本体（单文件，根目录必须有它）
README.md                  仓库首页说明
LICENSE                    MIT 许可证
.gitignore                 可选，忽略系统/临时文件
.nojekyll                  可选，告诉 Pages 不用 Jekyll 处理
docs/
  PUBLISH.md               本文件
  screenshots/
    start.jpg
    gameplay.jpg
    practice.jpg
    clear.jpg
```

如果你把本项目搬到自己账号：把 `README.md` “在线试玩”一行的地址换成你自己的 Pages 地址（本仓库已填好正式地址）；仓库不叫 `letter-strike` 的话，把链接里的仓库名也换掉。

> 不要上传任何含真实姓名、单位、孩子学校、密码、Token 的文件；`index.html` 本身不联网、不收集数据，可以放心公开。

## 2. 注册 GitHub 账号

1. 打开 <https://github.com/signup>。
2. 填邮箱、密码，设置用户名（username）。
   - 用户名会出现在公开主页和试玩网址里，建议用中性的英文/拼音/数字/连字符，例如 `xiaoming-dev`、`letter-strike-lab`，不要带单位、生日等个人信息。
3. 完成邮箱验证码。
4. 建议在 **Settings → Password and authentication** 里打开两步验证（2FA）。
5. 以后提交代码如果不想暴露真实邮箱，可以在 **Settings → Emails** 勾选 “Keep my email addresses private”，并使用 GitHub 提供的 `noreply` 邮箱。

## 3. 新建仓库

1. 登录后打开 <https://github.com/new>。
2. **Repository name** 填 `letter-strike`（想用别的名字也可以，后面链接同步改）。
3. **Description** 填：
   `给孩子练键盘指法的开源打字闯关游戏：37 关渐进 + 自由练习，单文件 HTML，可离线玩。`
4. 选择 **Public**（公开；GitHub Pages 对公开仓库免费）。
5. 下面的 “Add a README / .gitignore / license” 全部**不要勾**，我们已经有文件了。
6. 点 **Create repository**。

## 4. 上传所有文件（网页拖拽）

1. 新仓库页面中间会显示 “Quick setup”，点右边的 **uploading an existing file** 链接（或者点 **Add file → Upload files**）。
2. 打开本机文件夹 `D:\Workspace\打字母游戏\`，**全选里面的内容**（`index.html`、`README.md`、`LICENSE`、`.gitignore`、`.nojekyll`、`docs` 文件夹），拖进网页的上传区域。
   - 注意拖的是文件夹**里面的内容**，不要把 `打字母游戏` 这个外层文件夹拖进去；`index.html` 必须出现在仓库根目录。
   - 如果拖拽文件夹上传不成功，改用 **GitHub Desktop**（见第 10 节）或命令行 git；也可以在网页上逐个上传文件，`README.md` 里的图片路径按 `docs/screenshots/xxx.jpg` 保持即可。
   - `.nojekyll` 和 `.gitignore` 是可选文件，网页上传若漏了不影响游戏运行；`.nojekyll` 可在仓库页 **Add file → Create new file**，文件名填 `.nojekyll`，内容留空，直接 Commit。
3. 页面下方 **Commit changes** 的说明可以写：`Initial release: 字母特勤队：雷霆防线`。
4. 点绿色按钮 **Commit changes**。
5. 回到仓库首页，应该能看到 README 渲染出的标题、4 张截图和完整说明。

## 5. 把 README 里的网址改成你的（本仓库已填好，可跳过）

本仓库的 `README.md` 已经指向正式地址，只有你把它搬到别的账号/仓库名时才需要改：

1. 在仓库里点开 `README.md`。
2. 点右上角铅笔图标（Edit this file）。
3. 用 `Ctrl+F` 搜 `YOUR_GITHUB_NAME`，全部替换成你的 GitHub 用户名。
   - 仓库名不是 `letter-strike` 的话，把这一行的 `letter-strike` 也换掉。
4. 点 **Commit changes**，说明写 `docs: set live demo URL`。

## 6. 开启 GitHub Pages（生成能玩的网页）

1. 进入仓库顶部的 **Settings**（设置）。
2. 左侧栏点 **Pages**。
3. **Build and deployment → Source** 选 **Deploy from a branch**。
4. **Branch** 选 `main`，文件夹选 `/ (root)`，点 **Save**。
5. 等 1～3 分钟，刷新这个页面，顶部会出现：
   `Your site is live at https://你的用户名.github.io/letter-strike/`
6. 打开这个地址，应该能直接开始游戏。把这个地址填到 README 的“在线试玩”一行即可。

如果仓库名是 `你的用户名.github.io`，网址就是 `https://你的用户名.github.io/`（没有后面的仓库名）。

## 7. 设置仓库的 About（让项目更容易被搜到）

在仓库首页右侧点 **About** 旁边的齿轮：

- **Description**：`给孩子练键盘指法的开源打字闯关游戏：37 关渐进 + 自由练习，单文件 HTML，可离线玩。`
- **Website**：填上一步的 Pages 试玩地址。
- **Topics** 建议填：
  `typing-game`、`typing-practice`、`html5-game`、`javascript-game`、`single-file`、`kids`、`education`、`web-audio`
- 勾选 **Include in the home page**（如果界面有这一项），保存。

## 8. 发布验收清单

- [ ] 仓库根目录能看到 `index.html`，点进去是完整代码（不是跳到了别的页面）
- [ ] 仓库首页 README 正常显示中文和 4 张截图（截图不裂）
- [ ] Pages 地址能打开，点「开始任务」能进游戏，按字母键能击落炸弹
- [ ] 刷新 Pages 地址后，最好成绩 / 玩家档案 / 进度还在（同一浏览器）
- [ ] 点「自由练习」能设置速度；过关页有「返回主界面」
- [ ] 用无痕窗口打开 Pages 地址，没有报错、没有多余请求（游戏本体不发任何网络请求）
- [ ] README 里没有残留 `YOUR_GITHUB_NAME`
- [ ] 仓库是 Public，LICENSE 显示为 MIT

## 9. 常见问题

**Pages 链接打开是 404？**
确认 `index.html` 在仓库根目录、Settings → Pages 的 Branch 是 `main` + `/ (root)`，再等 2～5 分钟；刚开启或刚推送后第一次构建会慢一点。仍不行就看仓库的 **Actions** 页里 `pages build and deployment` 是否报错。

**页面开了但没样式 / 图片裂开？**
说明上传时多套了一层文件夹，`index.html` 和 `docs/` 不在仓库根目录。重新整理目录结构再提交。

**修改后 Pages 没马上变？**
CDN 缓存通常 1～3 分钟，硬刷新（`Ctrl+F5`）或无痕窗口再看。

**国内访问 `github.io` 慢或打不开？**
GitHub 及 Pages 在部分网络下不稳定，属于网络环境问题，不是游戏故障。游戏是单文件 HTML，下载 `index.html` 后本地双击就能离线玩；想给国内读者更稳的在线入口，可以再把同一个 `index.html` 放到 Cloudflare Pages、Netlify、Vercel 或腾讯云 CloudBase 等静态托管，不需要改游戏代码。

**是否需要单独写一个 `index.html` 之外的首页？**
不需要。GitHub 仓库首页就是 `README.md`；可玩页面就是 `index.html`。两者已经够用。

## 10. 以后怎么更新（两种方式）

### 方式 A：网页直接改（偶尔改文案/小修）

- 改文字或代码：仓库里点开文件 → 铅笔图标 → 修改 → Commit changes。
- 换截图：进入 `docs/screenshots/` → Add file → Upload files → 拖入同名 jpg 覆盖 → Commit。
- 每次 Commit 后 Pages 会自动重新部署，等 1～3 分钟。

### 方式 B：GitHub Desktop 或命令行（推荐长期维护）

**GitHub Desktop（图形界面，适合不熟悉命令行）**

1. 安装并登录 GitHub Desktop。
2. **File → Add local repository**，选择 `D:\Workspace\打字母游戏`。
3. 填提交说明，点 **Commit to main**，再点 **Publish repository**。
4. 注意：如果仓库已经在网页上建好了，用 **Repository → Repository settings → Remote** 填 `https://github.com/你的用户名/letter-strike.git`，然后 **Push origin**；如果还没建仓库，Publish 时取消勾选 “Keep this code private”。

**命令行 git**

```bash
cd /d/Workspace/打字母游戏
git init -b main
git add .
git commit -m "Initial release: 字母特勤队：雷霆防线"
git branch -M main
git remote add origin https://github.com/YOUR_GITHUB_NAME/letter-strike.git
git push -u origin main
```

第一次用 git 需要先设置提交身份（把邮箱换成 GitHub 提供的 noreply 地址更保护隐私）：

```bash
git config --global user.name "你的名字"
git config --global user.email "你的邮箱或 GitHub noreply 地址"
```

之后每次更新只需：

```bash
git add .
git commit -m "简述改了什么"
git push
```

## 11. 可选：打一个 Release 方便别人下载

仓库首页右侧 **Releases → Create a new release**：

- Tag：`v1.0.0`
- Title：`字母特勤队：雷霆防线 v1.0.0`
- 附件可以直接拖入 `index.html`（别人点开即可离线保存）
- 描述里写本次内容；Publish release。

## 12. 开源后你还要守住的几件小事

- 游戏保持**单文件、零依赖、无广告、无跟踪、无外链请求**；这是它最大的优点。
- 接受别人的 PR 前，自己先在本地或 Pages 预览里点一遍，确认能玩、适合儿童、没有引入外部依赖。
- 保留 `LICENSE` 和版权声明；MIT 允许别人自由修改和商用，但要求保留你的版权与许可声明。
- 不在仓库和 Issue 里透露孩子真实姓名、学校、住址或单位信息。
