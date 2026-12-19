# GitHub Pages 上线说明（只剩 2 步）

## 现在是这个状态

`github-pages/` 文件夹里已经全部做好、也 git 提交了，就差最后一步"推送"。

```
github-pages/
├── index.html        ← 红金播放页（跟易拉宝同款）
├── video.mp4         ← 你的 60 秒视频（原画质，没压缩）
├── poster.jpg        ← 封面图
├── 一键推送.bat       ← 双击就能推的脚本
├── .gitignore
└── .git/             ← 已 init 好、已 commit、已设好 origin
```

已经 commit 4 次，`git status` 干净，remote 指向
`https://github.com/luyiduo/xiaopiao-video.git`，branch = `main`。

## 为什么我没能替你推上去

这台机器里 git 的凭据管理器（GCM）在沙箱里起不来：

- `git push` 报 `could not read Username for 'https://github.com': terminal prompts disabled`
- 底层原因是 `sh.exe: couldn't create signal pipe, Win32 error 5`
- Chrome 里有 GitHub 登录态，但 cookie 文件被 Chrome 锁着读不到

**所以：在你自己电脑的正常命令窗口里跑一下就好了（1 分钟）。**

## 你要做的就 2 步

### 第 1 步：双击 `一键推送.bat`

它会自动重试 5 次（国内网络连 github 时通时断，失败一次很正常，等一下就好）。
成功时会看到 `main -> main`。

手动版：命令行 `cd github-pages` → `git push -u origin main`。
会弹 GitHub 登录（选 "Sign in with your browser" → 浏览器里点授权）。

**如果 5 次都失败**：
- 关掉 VPN 再试（有时 VPN 反而会拦）
- 换个网络：手机开热点，电脑连热点再试
- 或者等几分钟再双击一次

### 第 2 步：开 GitHub Pages

打开 https://github.com/luyiduo/xiaopiao-video → 点 **Settings** →
左侧 **Pages** → Source 选 **Deploy from a branch** →
Branch 选 **main**，目录 **/ (root)** → **Save**

等 1~2 分钟，页面顶部会显示：

```
Your site is live at https://luyiduo.github.io/xiaopiao-video/
```

### 第 3 步（告诉我）

把这个网址发我，我立刻：
- 生成红金二维码（跟易拉宝同配色）
- 贴进易拉宝右下角的占位框
- 重出 PDF + 300dpi PNG

---

## 播放页简介（index.html）

- 红金配色，和易拉宝一套
- 标题：AI 小票识别系统 · 智能小票，把时间还给柜台
- 中间 16:9 视频卡片，封面图 + 金色圆环播放键「点一下 · 看 60 秒实操」
- 点开后自动显示原生控制条（已验证：不会和遮罩按钮重叠）
- 下方 4 个数字：2 步 / 10 秒 / 34 项 / 0 串码
- 一键「再看一遍」「下载视频 (66MB)」
- 手机适配（≤420px 自动两列）
- 无外部依赖：不引 CDN、不连网、纯本地文件
