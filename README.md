# syc.iidea.team

苏彦聪（Yancong Su）的个人主页 —— 厦门理工学院影视与传播学院。

- **主站：<https://syc.iidea.team>**（GitHub Pages）
- 镜像：<http://suyancong.gitlink.net>（GitLink Pages）

> ⚠️ GitLink 镜像目前只能走 **HTTP**。`https://suyancong.gitlink.net` 的证书不覆盖该子域，
> 且会 301 跳转到 `www.gitlink.org.cn`，分享镜像请用 `http://` 开头的链接。对外分享优先用主站。

---

## 部署机制

纯静态、无构建步骤。同一个仓库推到两个平台，两边都直接发布 `master` 分支的根目录
（根目录的 `index.html` 就是站点首页）：

| 远程 | 仓库 | 发布到 |
|---|---|---|
| `github` | <https://github.com/sogensou/syc.github.io> | 主站 <https://syc.iidea.team>（GitHub Pages） |
| `gitlink` | <https://www.gitlink.org.cn/suyancong/suyancong.gitlink.net> | 镜像 <http://suyancong.gitlink.net>（GitLink Pages） |
| `all` | 拉取走 GitHub；推送时依次推上面两个 | 两边 |

- **GitHub Pages**：仓库 Settings → Pages 的来源是 `master` 分支根目录 `/`，自定义域名
  `syc.iidea.team` 由根目录的 `CNAME` 指定，已强制 HTTPS。推送后一般一两分钟内生效。
- **GitLink Pages**：靠仓库 webhook 触发构建，推送后约 20–60 秒生效：

```
git push gitlink master
        │
        ▼
仓库 webhook（type: softbot）
POST https://gitlink.org.cn/api/site_pages/softbot_build
        │
        ▼
构建机拉取 master 根目录 → 发布到 http://suyancong.gitlink.net
```

### 双远程怎么推

**改之前**先同步，确认两边没有分叉：

```bash
git fetch --all
git rev-parse master github/master gitlink/master   # 三行哈希应该一样
```

不一样时先对齐再动手：

- 本地落后：`git merge --ff-only github/master`（或 `gitlink/master`）
- 某个远程落后（之前只推了一边）：`git push <落后的那个远程> master` 补上
- 两个远程各有对方没有的提交（比如在网页上直接改过）：`git merge` 缺的那边，再 `git push all master`

**改完提交后**按需选择推到哪边：

```bash
git push github master    # 只更新主站
git push gitlink master   # 只更新镜像
git push all master       # 两边都推
```

- **禁止强制推送**（`--force` / `-f`）。推送被拒说明远程有本地没有的提交：先 `git fetch --all`、合并，再推。
- `git push all` 是依次推两个地址，**可能一边成功、一边失败**（比如某边凭据过期），要看清输出。
  推完分别核对：

```bash
git rev-parse HEAD                          # 本地
git ls-remote github  refs/heads/master     # 应与本地相同
git ls-remote gitlink refs/heads/master     # 应与本地相同
curl -s https://syc.iidea.team       | grep -o '<title>.*</title>'
curl -s http://suyancong.gitlink.net | grep -o '<title>.*</title>'
```

- 根目录的 `CNAME`（内容是 `syc.iidea.team`）**只供 GitHub Pages 使用**，GitLink 不读它；
  别删也别改，否则主站的自定义域名会失效。

### GitLink 仓库只有一个 webhook，别误删

`id=54336`，type `softbot`，指向上面那个 `softbot_build` 端点 —— **它就是部署本身**，
删掉站点就不再更新了。（原先还有一个建木 CI 的 `jianmu.gitlink.org.cn/webhook/projects/sync`，
因为仓库 `open_devops=false`、纯静态站点也用不上流水线，已于 2026-08-21 移除。）

### ⚠️ webhook 显示 `fail` 通常是假失败

GitLink 后台的 webhook 投递记录经常显示失败，响应体是：

```
context deadline exceeded (Client.Timeout exceeded while awaiting headers)
```

这是**构建接口同步执行、客户端等不到响应就超时**，而构建实际已经跑完。
判断有没有部署成功，不要看 webhook 状态，直接看站点内容：

```bash
curl -s http://suyancong.gitlink.net | grep -o '<title>.*</title>'
```

---

## 目录结构

```
.
├── index.html          首页：简介 · 研究方向 · 精选成果 · 近期动态 · 学术兼职
├── publications.html   研究成果：期刊论文 · 会议论文 · 策展参展 · 译著与随笔
├── research.html       科研项目：纵向课题 · 横向项目 · 教研教改
├── teaching.html       教学：主讲课程 · 学位论文 · 毕业设计 · 学科竞赛 · 大创项目
├── cv.html             简历：学习经历 · 工作经验 · 学术兼职 · 社会兼职 · 荣誉表彰
├── course-*.html       课程页，每门课一个（现有：course-ai-practice.html、course-web-design.html）
├── bump-version.sh     改完样式后跑一下，更新 CSS/JS 的版本号（见下）
├── CNAME               主站域名 syc.iidea.team，只供 GitHub Pages 使用（见「部署机制」）
└── assets/
    ├── css/main.css    全站唯一样式表（设计令牌 + 组件）
    ├── js/main.js      三件事：主题切换、导航高亮、页脚更新时间
    ├── img/
    │   ├── avatar.png            首页头像 400×400（插画版证件照）
    │   ├── favicon.png           浏览器标签页图标 32×32（GitLink 线描头像）
    │   └── apple-touch-icon.png  iOS 添加到主屏图标 180×180（同上）
    └── files/          放 PDF 全文、简历附件与课程资源（如网页设计课件）
```

### 页脚的「最近更新时间」

由 `main.js` 从 HTTP 响应的 `Last-Modified` 头读取并填入，**不需要手工维护**：
GitHub Pages 和 GitLink Pages 都会把该头设为部署时间，所以推一次就自动刷新。
禁用 JavaScript 时整行不显示，以免留下一个过期的死日期。

### 分割线的约定

页面上的横线只有三种来源，改版式时注意别叠在一起：

1. `.section-title::after` —— 章节标题右侧那条细线
2. 列表内部的 `border-top`（`.pub` / `.entries > li` / `.timeline > li` / `.courses > li` / `.roles > li`）
   —— **每个列表的首项都要 `border-top: 0`**，否则会和上面的章节标题线挤成两条
3. 列表末项的 `border-bottom` —— 用来收口

`.section-title` 有 `3rem` 上边距把它和上一段内容隔开；作为容器首个元素、
或紧跟在页内目录 `.toc` 后面时归零，避免间距翻倍。

**没有构建、没有依赖、没有 CDN**。字体全部使用系统字体栈（国内网络不加载 Google Fonts），
图标是内联 SVG。直接改 HTML 就是改网站。

---

### 改完样式必须跑 `bump-version.sh`

GitLink Pages 只发 `Cache-Control: public`、不带 `max-age`，浏览器按自己的
启发式规则缓存。改完样式直接推送的话，回访的人可能拿到**新 HTML + 旧 CSS**，
页面会以比原样更难看的方式错位（栅格区域名对不上时，元素会被自动丢到最末尾）。

所以 CSS 与 JS 的引用都带版本号：

```html
<link rel="stylesheet" href="assets/css/main.css?v=20260824">
<script src="assets/js/main.js?v=20260824"></script>
```

改过 `assets/css/main.css` 或 `assets/js/main.js` 之后、提交之前跑一下：

```bash
./bump-version.sh
```

它会把根目录下所有 HTML 页面的版本号一起换成今天的日期——脚本 glob 的是 `*.html`，
新加的页面会自动带上。同一天内多次改样式，加个后缀区分：`./bump-version.sh 20260824b`。

**只改 HTML 内容不用跑**——HTML 本身不带版本号，每次都会重新请求。

## 本地预览

```bash
python3 -m http.server 8765
```

然后打开 <http://127.0.0.1:8765>。

---

## 维护指引

### 加一篇论文

打开 `publications.html`，找到对应分区（`#journal` / `#conference` / `#exhibition` / `#other`），
复制任意一个 `<li class="pub">` 块改内容即可：

```html
<li class="pub"><div class="pub__type">2026</div><div>
  <div class="pub__title">论文标题</div>
  <div class="pub__authors"><span class="me">苏彦聪</span>, 合作者</div>
  <div class="pub__venue">期刊或会议, 卷(期): 页码, 年份</div>
  <div class="pub__links"><a href="https://doi.org/..." rel="noopener">DOI</a></div>
</div></li>
```

`<span class="me">` 是本人署名加粗。别忘了同步改页顶目录里的计数
（`期刊论文 · 12` 这类数字）和首页 `.stats` 区的四个统计数。

### 加一个课题 / 竞赛 / 课程

- 课题、竞赛、大创 → `.entries` 列表，序号是 CSS 自动生成的，不用手写
- 课程、毕业设计 → `.courses` 列表
- 主持 / 参与用 `<span class="role">主持</span>` 和 `<span class="role role--minor">参与</span>` 区分

### 加一个课程页

课程详情单独成页，放**根目录**、命名 `course-<课程>.html`（如 `course-ai-practice.html`）。
放根目录是有意的：`bump-version.sh` 只 glob 根目录的 `*.html`，塞进子目录就漏掉版本号，
`assets/` 的相对路径也得跟着改。

复制 `course-ai-practice.html` 改内容即可，三个要点：

1. **导航高亮要手写。** `main.js` 按文件名给 `.nav__links` 加 `aria-current`，课程页的
   文件名跟五个主页面都对不上，所以要在「教学」那条上写死 `aria-current="page"`——
   脚本只会加这个属性、不会去掉，不冲突。
2. **`.toc` 第一项放返回链接**（`<a href="teaching.html">← 教学</a>`），顺带让紧随其后的
   `.section-title` 上边距归零，见「分割线的约定」。
3. **别为课程页新写 CSS。** 现成组件够用：`.stats` 摆课时数、`.roles` 摆课程信息（标签左、
   值右）、`.timeline` 摆按次编排的教学安排——`.timeline__what` 里还能再嵌一层 `.courses`，
   列出每次课的两个课时。一旦动了样式表就得跑 `bump-version.sh`。

最后回 `teaching.html` 把课程那条的链接指过来，链接文字用年份（如 `2026`）；
内部链接不用写 `rel="noopener"`。

### 发布课堂课件：一律学生版

课件的**教师版只留在本地**（群晖 `本科生/26_网页设计与制作/<学期>/` 下），仓库 `assets/files/web-design-*/`
里只放学生版。从教师版派生学生版时：

1. 删掉顶栏「讲课提示」按钮及其 JS 绑定、`.note` / `.show-notes` 样式；
2. **从源码里删掉全部讲稿文字**（`add()` / `quiz()` 的 note 参数、`<aside class="note">`），
   不能只靠 CSS 隐藏——公开页面的源码谁都能看；
3. 纯备课页（课前核实清单等）整页删除；兼有学生价值的页（如课后延伸阅读）保留，只删备课段落；
4. 页数变了，同步课程页按钮上的「（N 页）」和 `#slide-N` 深链；
5. 发布前扫一遍：`讲课提示`、`备课`、`note` 等字样零命中，页码与目录项数和课程页一致，
   控制台无报错，互动逐个点一次。

> 先例：03 课（`94126a7`）与 06 课按此发布；04 课最初原样发布（含讲稿），后改为学生版。
> 旧讲稿仍留在 git 历史里——仓库禁止改写历史，不做清除。

### 改导航或页脚

⚠️ **导航栏和页脚在每个 HTML 文件里各有一份**（目前 7 个：五个主页面 + 两个课程页），
这是"零构建"的代价。增删导航项、改页脚信息时，根目录下所有 `*.html` 都要改，别漏。

同理，**学术兼职在 `index.html` 和 `cv.html` 里各有一份**，改一处记得同步另一处。

### 换头像与图标

**首页头像**：替换 `assets/img/avatar.png`（正方形，400×400 左右即可）。

**标签页图标**：`favicon.png` / `apple-touch-icon.png` 用的是另一张源图——
GitLink 上那张黑白线描头像，比插画版更抗缩小。两者互相独立，换其中一个不影响另一个。

favicon 做成 **32×32**：2x 屏的标签页正好原生显示 32px，1x 屏由浏览器降到 16px。
线描的笔画很细，直接缩会被平均成灰雾，所以缩放前先用 `MinFilter(21)` 把黑线加粗一档
（`apple-touch-icon` 有 180px 空间，不需要加粗）。16px 下依然偏软，这是线描本身的限制，
换素材时别指望调参数能解决。

三张图的背景都填成站点浅色背景 `#fbfaf8`，所以浅色主题下头像和页面是连成一片的。

> 换完图标后浏览器多半还显示旧的——favicon 缓存比普通资源顽固得多，
> 硬刷新（`Cmd+Shift+R`）或换个标签页打开才看得到。

### 配色与排版

全部集中在 `assets/css/main.css` 第 1 节的设计令牌里，改那几个变量就能换肤。
⚠️ 改完记得跑 `./bump-version.sh`，否则回访的人还会看到旧样式。
深浅两套色值分别定义在 `:root`、`@media (prefers-color-scheme: dark)` 和
`:root[data-theme="dark"]` 三处，改配色时三处都要顾到。

现有配色已按 WCAG AA 校验过（正文 ≥ 15:1，弱化文字 ≥ 4.5:1，主按钮 ≥ 5.9:1）。

---

## 待补充

- [ ] `assets/files/` 下放简历 PDF，并在 `cv.html` 加下载按钮
- [ ] 论文 PDF 全文（有版权允许的）挂到 `assets/files/`，在对应条目加 PDF 链接
- [ ] 策展作品与互动装置的图片／视频，可在首页加一个作品展示区
