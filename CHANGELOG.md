# CHANGELOG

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
