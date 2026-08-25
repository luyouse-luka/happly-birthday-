# CHANGELOG

## 2026-08-25 — 第四轮：合入「致大王祝寿」文案 + Vercel 配置

- **合入远端改动**。`0402a32`（文案改为上寿祝词、去掉信头 TO/Dear 称呼、body 背景改纯色夜空）
  与字体那轮并行，远端已合成 `469e7e9`，本轮合并进来，无冲突；
  字体设置与背景改动都完整保留。
- **首屏字体子集按新文案重建**。这是 `src/assets/fonts/README.md` 里预写的流程：
  换文案后有 25 个字（下不优可大宏宽属幸强忠您战无最满王祝福秀美胜诚量高）
  掉出旧子集，首屏会白拉 1.5MB 的 full 包。
  用 `pyftsubset` 按新文案重生成 `-first`（185 字符 / 汉字 69，**24KB**）
  并同步 `style.css` 的 `unicode-range`。
  复测首屏 woff2 请求只有 `-first` 与 `dancing-script`，full 未被触发；
  CDP 确认 `.content` 落在 LXGW WenKai 上，60 字形。
- **新增 `vercel.json`**。指明 framework/build/output，并给 `/assets/` 下带 hash 的产物设
  `max-age=31536000, immutable`——那份字体每次访问都 revalidate 太浪费。
  `index.html` 与 `public/` 复制出的文件不带 hash，不受这条规则影响。

两条回归判据同时修正（都是判据问题，非代码回归）：
`skip_works` 原本硬编码 `>60` 字，新文案正好 60 字；
`title_has_leave` 单点采样 120ms 卡在 Vue 添加 leave 类后、过渡首帧前的边界上，
改为多点采样，实测轨迹 `[1, 0.654, 0.259, 0.075, 0.007, removed]`。

文件：`src/assets/fonts/lxgw-wenkai-first.woff2`、`src/style.css`、
`src/assets/fonts/README.md`、`vercel.json`

## 2026-08-25 — 第三轮：正文换成霞鹜文楷

正文原本是系统黑体（`PingFang SC / Microsoft YaHei`），和这封手写信的调性不搭。

**选型**。下载了五款免费可商用（均 SIL OFL）的中文字体，用信纸的真实样式和真实文案
渲染成一张对比图逐一比过：霞鹜文楷、站酷小薇、思源宋体、马善政楷书、刘建毛草。
选定**霞鹜文楷 LXGW WenKai v1.522**——楷体，温润耐读，书信感最正。
落选原因记一下，省得下次重走：站酷小薇把中文句号渲染成英文句点（标点映射不全）；
刘建毛草太草，正文不可读；马善政笔画偏重，长文阅读累；思源宋体偏正式文档感。

**体积**。原字体 25MB，直接进项目不可行。做成两层同名 `@font-face`：

- `lxgw-wenkai-first.woff2` — **28KB**，只含当前文案与界面用到的 199 个字符，
  由 `unicode-range` 精确圈定，首屏只下这一份
- `lxgw-wenkai-full.woff2` — 1.5MB，GB2312 全汉字 + 常用标点，
  仅当出现子集外的字才由浏览器按需拉取

⚠ 两层的**声明顺序不能反**：同 family 下多个 face 命中同一字符时后声明的胜出，
所以 `-full` 写在前、`-first` 写在后。
⚠ `unicode-range` **必须包含 ASCII**。第一版只圈了 U+2000 以上的字符，
结果页面上的英文和数字在该 family 下只能匹配无 range 限制的 `-full`，
一上来就把 1.5MB 拉了下来——判据就是首屏的 woff2 请求列表里不该出现 `-full`。

`.hand` 的 fallback 链补成 `'Dancing Script', 'LXGW WenKai', cursive`：
Dancing Script 只含拉丁字形，中文自动落到楷体，不再退到系统草书。

**验证**。字形来源不能靠量文本宽度判断——中文全角等宽，楷体和系统字体量出来都是 600px，
这个判据区分不了。改用 CDP 的 `CSS.getPlatformFontsForNode` 读元素实际使用的平台字体：
`.content` → LXGW WenKai(90 字形)、`.sign-name` → 5 字形、`.letter-head-text` → 8 字形。

许可：OFL 明确允许子集化为 WOFF2 用于网页投递（不得作为可安装桌面字体分发），
原文与说明见 `src/assets/fonts/`。

文件：`src/style.css`、`src/assets/fonts/`（新增 first/full/OFL/README）

## 2026-08-25 — 第二轮：去页脚、蛋糕比例、火焰稳定、流式行文

- **去掉页脚**。`Made with ♥ · Vue 3` 整个 `<footer>` 移除，`.stage` 自己收底。
- **去掉底部那层"遮罩"**。实测底部并没有额外元素或硬边界（空白列逐行扫描，
  最大相邻行突变 Δ=1.5，就是渐变的量化台阶）——发暗发紫的观感来自 body 渐变末端的
  `--night-3 #2d1b4e`：y=500 处 rgb(24,25,55) 一路走到 y=840 的 rgb(36,27,68)。
  渐变改为 `180deg` 的均匀夜空（`#0b1026 → #131735 → #171a3a`），底部不再泛紫。
- **蛋糕缩小、蜡烛加长**。svg 宽 `min(320px,78vw)` → `min(252px,62vw)`；
  `candle-group` 从 `scale(1.5)` 加到 `scale(2)`。
  ⚠ 这里只能等比缩放：非等比 scale 会让子元素火焰的 `rotate` 在父坐标系里变成斜切。
- **火焰不再乱扭**。摇曳原本是 `rotate(-4deg → 4.5deg)` + `translateX` + `scale`，
  0.42s 一个来回，读起来就是在抖。改为只做纵向呼吸（`scaleY` 0.985→1.035）配轻微
  透明度变化，周期放慢到 1.15s / 1.45s；点燃的弹跳 1.35 收到 1.18，吹灭甩角 34° 收到 16°。
  判据是火焰自身 transform 矩阵的 b、c 分量——多次采样均为 0，即完全无旋转与斜切。
- **信里的文字改为流式**。原本一次吐 1~3 字 + 硬闪光标，是打字机质感。
  改为逐字推进（18~34ms/字，标点处停 190ms），每个字符独立淡入，
  光标改为平滑呼吸。跳过时走 `content--instant` 关掉逐字动画，避免整段一起闪。
  淡入用 `opacity` 而非 `filter: blur`——后者会让 inline 元素建立层叠上下文，行内换行会出问题。
- **蜡烛变长带出的重叠已修**。放大后火焰溢出 svg 盒顶 55.4px（桌面）/ 51.1px（移动），
  原本压进上方文案 31px。`.cake-art` 加 56px 常驻 `padding-top`（常驻而非按状态加，
  点燃时才不会跳位），复测文案底到火焰顶留 24.9px / 29.1px。

文件：`src/App.vue`、`src/style.css`、`src/components/CakeScene.vue`、`src/components/LetterCard.vue`

## 2026-08-25 — 特效与转场衔接优化

分支 `polish-animations`。本轮只动特效与动画衔接，未改文案配置（`src/config.js`）与页面结构。

### 修掉的实际缺陷

**烟花画布不再是一块幕布**
`frame()` 原本先 `clearRect()` 清空、再铺一层 `rgba(11,16,38,.16)`。清空在前，所以注释里写的"残影衰减"从未发生——拖尾根本不存在；而那层底色每帧铺满全屏，把 `body` 的三段夜空渐变整个盖住了。
实测对照：改前全画布 100% 像素不透明、平均 alpha 41.08（正是 `0.16×255`）；改后 0.04%、平均 alpha 0.06，渐变透了出来。
改用 `destination-out` 擦除做衰减，画布保持透明，拖尾才真正留得住。

**高分屏上的烟花不再只有一半大**
画布按 `offsetWidth * devicePixelRatio` 设尺寸，却没有 `ctx.scale()`，于是速度、重力、粒子半径这些按 CSS 像素量级写死的常数，在 2x 屏上视觉尺寸和运动幅度都只剩一半。改为 `setTransform(dpr,…)` 统一用 CSS 像素作画；DPR 封顶 2，避免 3x 手机白白四倍填充开销。

**蜡烛火焰不再是平顶**
`candle-group` 放大 1.5 倍后，火焰顶端算到 y≈-2，落在素材 viewBox `0 0 32 32` 之外被裁掉，看上去是个碗；注入的烟雾 `cy="-3.6"` 同样在框外，吹灭后**从来没显示过**。放开 `overflow: visible`，并把烟雾起点移到放大后的火焰位置。

**光晕不再硬闪**
`.lit .glow-halo` 同时给了 `opacity:1` 和 `halo-pulse` 动画，关键帧里的 `opacity` 压过 `transition`，0.8s 淡入完全失效。拆成两层：外层只管淡入淡出，内层只管脉动。实测 90ms 时 0.078 → 740ms 时 0.999，确实在渐变。

**三幕切换不再互相挤压**
三个场景各自 `v-if` 且无 `mode`，离场与入场同时占着 flex 流，切换瞬间互相顶位。改为 `.stage` 网格容器 + 三幕同 `grid-area`，叠在同一格。实测切换中途 stage 高 810px，两幕高度之和 1610px——确认是叠放而非排开。

**按钮换挡曾被无限动画卡死**
给"点燃蜡烛"加呼吸提示时踩到的坑：`infinite` 动画挂在按钮本身，会让 Vue 的 Transition 按 animation 计时去等 `animationend`，而无限动画永远不触发它，`out-in` 的离场就永久挂起、新按钮再也进不来（表现为点了没反应）。呼吸改画在 `::after` 上，并给过渡类加 `animation: none` 兜底。

### 衔接补齐

- 信封翻盖后原本干等 950ms 才整幕消失。现在信纸从信封背后升起、飘出、淡出，信封随之沉下，再交棒下一幕；信纸那幕改为从上方落定，与飘走的方向接得上。
- 大标题原本只有入场没有离场，"再点一次"时凭空消失。补 `zoom-leave`，实测 reset 后 120ms opacity 0.53。
- 许愿文案、三个状态按钮、读信按钮的出现都改为过渡，不再瞬间替换。
- 蜡烛改为逐根点燃／逐根吹灭，火焰摇曳加了水平位移，吹灭时先被吹歪再缩灭，蛋糕轻晃一下。
- 烟花新增环形、柳枝两种爆炸形态与爆炸闪光，粒子改用预渲染径向 sprite 自带辉光。

### 顺带

- 打字机可点击跳过；不再把每个字渲染成独立 `<span>`；标点后停顿更长。
- 星星改用定种子 LCG 生成，去掉 `(i*37)%98` 的斜向条纹，并铺满整屏；新增三条流星。
- 粒子数封顶；页面切到后台时不再积压火箭。
- 缓动与时长统一到 `:root` 的 `--ease-*` / `--t-*`，组件一律引用。
- 全部 `:hover` 收进 `@media (hover: hover)`，避免触摸屏点完 hover 态粘住；补 `prefers-reduced-motion`（已验证内容 opacity 仍为 1，不会被动画锁成不可见）。
- 补内联 emoji favicon，消掉控制台唯一的 404。

### 文件清单

- `index.html` — favicon / theme-color / description
- `src/style.css` — 缓动时长 token、`html` 底色、`prefers-reduced-motion`
- `src/App.vue` — `.stage` 网格舞台、场景转场、星空与流星、庆祝时序
- `src/components/FireworksCanvas.vue` — 渲染核心重写
- `src/components/Envelope.vue` — 抽信衔接、翻盖透视与原点、hover 收敛
- `src/components/LetterCard.vue` — 打字机跳过、按钮升起、落定动画
- `src/components/CakeScene.vue` — 光晕分层、按钮换挡、火焰与烟雾、SVG 溢出

### 遗留

- 火焰的 `overflow: visible` 依赖 `.cake-art` 与 `.cake-scene` 不裁剪；日后若给这两层加 `overflow` 或 `contain`，火焰会重新被切。
- 桌面滚动条补偿未处理——当前页面无弹窗、不锁滚动，暂时用不上。
- 验证在 headless chromium 完成，触摸手势与真实 GPU 合成表现需真机确认。
