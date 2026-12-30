# eugenewang5425.github.io

个人主页 / Personal site of **Eugene Wang** — GIS、遥感与机器人项目。

🌐 线上站点: <https://eugenewang5425.github.io>

## 技术栈 / Stack

- 纯 HTML + CSS + 少量原生 JS（零框架、零依赖）
- 双主题（`prefers-color-scheme`）、响应式（≤640px 移动端菜单）、无障碍基础（aria / focus-visible / reduced-motion）
- 单文件页面：`index.html`（结构 + 内联脚本）与 `style.css`（设计令牌 + 版式）
- GitHub Pages 部署（main 分支直发，CDN 缓存约 1 分钟生效）

## 设计参考 / Design refs

版式与 UI 参数参考 **bchiang7**（Brittany Chiang）现役站：分区纵向节奏、字阶、单主色 + 中性色阶、轻阴影、mono 标签；配色与观感融合本站"空间智能"主题（#4f8cff 主色）。

## 页面结构 / Sections

Hero（姓名、简短介绍与联系入口）→ 01 About（学校与专业）→ 02 Research（遥感制图）→ 03 Projects（五个项目）→ 04 Now/Next → 05 Contact → Footer。

## 内容同步 / Content sync

**2026-12-31** — 加入三构型 MuJoCo 步态的 Blender 渲染、暂停和减少动态效果选项，链接机械、仿真和控制预览三个版本。

**2026-12-29** — 更新个人介绍、MicroDinosaur 项目卡片和当前进展，链接三种构型的走停对照。保留项目顺序和导航交互。

此前同步：**2026-10-29** — 移除独立演示区及抓取大图；仿真记录只保留在 embodied-ai-lab 项目内，其他项目顺序不变。

此前同步：**2026-10-29** — 按用户要求简化介绍、项目与演示：去除术语列表、实验数字和运行条件长段，保留五个项目、一张抓取仿真图和三个记录/视频入口；导航脚本不变。与 GitHub 个人主页同步发布。

上次同步：**2026-10-28** — 本地内容修订：项目按 lab、MicroDinosaur、mssact-loveda、geoflow、clawd-on-desk 排序；增加公开 SO-101 仿真截图、导航截图与 S288 仿真巡检视频。抓取改为同轮 A 指尖 21/27 → B 指面 24/27，保留失败与控制条件；删除页面旧测试数量，压缩 Now/Next，补充有文档依据的运行与回放入口。本轮未推送、未部署、未重跑实验。

上次同步：**2026-10-13** — 主页瘦身（用户决定）：撤下 ielts-corpus-lab / flowboard / web-design-principles 的展示（profile 项目列表与站点磁贴均移除；仓库本身保留），撤下贡献蛇形；个人介绍压缩为几句话。主页聚焦机器人主线：embodied-ai-lab、MicroDinosaur、mssact-loveda、geoflow + clawd-on-desk 开源贡献。

<details>
<summary>历史同步记录</summary>

**2026-10-09** — `embodied-ai-lab` Verified 更新为「全量 1134 通过（更正旧 RGB 相等断言后 936 quick + 20 grasping + 12 replay 分别整跑通过），抓取记录已独立回放复核」（delivery evidence 换为 so101-contact-v4）；SO-101 抓取推进到**第三轮**（docs/73-so101-contact-feedback.md，126 物理回合）：同 27 新条件指面校准 21/27→**24/27**、救回 3 例无退步，单独门控 11/27、组合 23/27，两负对照各 0/9，仍 3 例掉落；Next 改为「先补动态接触，再进入视觉闭环」。主线仍为 1–56 课 + 新线 63–73 课。

**2026-10-05** — `embodied-ai-lab` Verified 行更新为「全量 1121 通过（终版 933 quick + 38 selected），导航与抓取记录已独立回放复核」；新线第 63–73 课表述按课程索引校正：照片房间三维验证与闭环导航 + AMCL 过参数门禁（63–64）、地图分离（65）、园区巡检/车身标定观测避障/错图修复（66–68，81 回合融合组 18/27 到达零碰撞、判点 5/24→23/24）、在线地图导航三连验证（69–71：街区 60/60 零接触、停稳到点 48/48、观测约束恢复 18/24→24/24）、SO-101 接触抓取第二轮（72–73：同 27 新条件 17/27→21/27，两负对照各 0/9）；Next 的 SO-101 改为「先补接触反馈，再接视觉闭环」。

**2026-10-01** — 主线推进到 1–56 课 / 905 项测试全绿（导航线延伸到图定位）；补记新线第 63–73 课：官方 Nav2/AMCL 对照过参数门禁（第 64 课 v4，"参数不敏感"旧结论已撤回）、园区巡检与避障修图（65–68）、分离实验十一轮（69–71）、SO-101 抓取 6/9（72–73，相机未参与控制）；Nav2/AMCL 由「计划项」转为已完成，Next 更新为多传感器导航路线图（LiDAR＋RGB-D）与 SO-101 视觉闭环抓取。（其中「分离实验十一轮（69–71）」为笔误，10-05 已按课程索引校正。）
</details>

## 交互 / Interactions

- 导航：吸顶胶囊菜单，滚动位置高亮（阅读线 ~30% 视口 + **方向迟滞 16px** 防边界抖动）
- 末端处理：距底部 ≤120px 视为"已到底"（激活最后一节 Contact），上行保持至 >240px——抵消真实触控板 ±15px 动量震荡与页面高度漂移
- 点击优先：点击导航即高亮目标分区（即使页面长度不足以把该节顶到导航正下），手动滚动后交还位置规则
- 滚动：导航点击 preventDefault + JS 读取 computed `scroll-padding/scroll-margin` 计算目标后**瞬时跳转**（`window.scrollTo`）+ `history.pushState`——不依赖浏览器内置平滑滚动（Chrome 151/Windows 对其落点计算失准，曾偏移数百 px）
- 根容器 `html { overflow-x: clip }`：横向溢出被裁剪且不创建滚动容器，杜绝"滚动条出现→页面高度漂移→布局振荡"链条

## 已知问题与解决记录 / Known issue & resolution

**问题**：Windows Chrome（经典滚动条）在特定页面缩放（50%/80%/90%/100%）下滚动到底时，页面出现轻微横向溢出 → 触发**水平滚动条出现/消失循环**；经典滚动条占用 ~15px 视口高度，导致 `maxY`（scrollHeight − clientHeight）反复 ±15px 漂移，页面底部被"顶起"，末端高亮（阅读线/距底阈值）随之抖动，行程恰为滚动条厚度。

**为什么常规站点没有**：绝大多数页面具备横向防溢出护栏（`overflow-x: clip/hidden` 或全局 `max-width:100%` + `min-width:0`），且不存在"距底阈值敏感"的滚动监测；本站桌面导航为无换行胶囊组，在窄于其最小宽度但尚未进入 640px 移动断点的视口/缩放下可能成为溢出源。

**规避与修复（已全部落地）**：① 交互层全部原生滚动 + 方向迟滞/末端宽区，与滚动条漂移解耦（7869546）；② 根治项已应用：根容器 `overflow-x: clip`（c9f9fbc）从源头消除横向溢出；③ 导航点击改为 JS 瞬时跳转（4c0a70b），绕开 Chrome 151 平滑滚动失准；④ 移除冗余双倍偏移（dbd3dec）。完整三层根因与版本溯源见 Issue #1。

**版本溯源（本仓库 `git log`）**：80a74f5（导航重做）→ 7876c19 / d5f53a6 / 75c34c7（自定义滚动动画多轮尝试）→ cb20e4f / 791cc1e / 1bac19d / c29e5a4（scroll-spy 迭代）→ 7c769fa（回归原生滚动）→ 6337548（#diag 诊断）→ 240058e（删 #diag）→ 4c0a70b（导航瞬时跳转）→ c9f9fbc（overflow-x: clip）→ dbd3dec（单一偏移来源）→ 7869546（方向无关迟滞，结案）。

## 本地开发 / Local

```powershell
Set-Location "D:\项目\分析githuber\.homepage-repo"
python -m http.server 8000   # 打开 http://127.0.0.1:8000
```

## License

代码：MIT（站点内容与个人素材属作者所有）。

## 栈桥场景

木栈桥取自 Rico Cilliers 的 [Modular Wooden Pier](https://polyhaven.com/a/modular_wooden_pier)，海岸全景采用 Dimitrios Savva 与 Jarod Guest 的 [Ivy Beach Sunrise](https://polyhaven.com/a/ivy_beach_sunrise)。两项环境素材由 [Poly Haven 以 CC0 提供](https://polyhaven.com/license)。
