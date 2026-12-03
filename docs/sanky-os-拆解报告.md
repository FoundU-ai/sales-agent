# sanky.io 拆解报告（售前 Agent 案例调研）

> 调研日期：2026-12-03。sankyOS：一位 YouTube AI 工具评测博主（@sankyverse，103K 订阅）的售前网站。本质：**把"联系我谈合作"做成一个操作系统体验的售前漏斗**。

## 一、整体设计思路

整个网站是一个 **iPhone 锁屏 → 来电 → 桌面 OS** 的三层戏剧结构：

1. **锁屏层**（第一印象）：真实 iOS 锁屏 UI——大时钟、日期、毛玻璃数据小组件（103K subscribers / 8.5M views / 358 videos）、通知卡片（最新视频、"Media Kit" 通知、客户语录通知），底部「Swipe up to open」
2. **来电层**（售前钩子）：上滑解锁后不是桌面，而是 **FaceTime 来电界面**——博主本人头像 + 「sankyOS video · recorded intro · 20s」+ Decline/Accept。接听后播放一段 20-40 秒**录制好的视频自我介绍**，带实时字幕、通话计时、录音指示；挂断后弹出通知「Call ended · 00:37 — Ready for the real one? Book a free 30-min call」——把"看广告"变成"接电话"，完成首次破冰
3. **桌面层**（正文）：macOS 风桌面，暗色 + 红色强调（iOS 红）+ Instrument Serif 斜体点缀，**13 个可拖拽 App 窗口**（macOS 红黄绿窗口灯 + 等宽字体标题栏），顶部菜单栏（Logo / ⌘K Search / Book a call），底部 Dock

## 二、13 个 App 清单与功能

| App | 功能 | 性质 |
|---|---|---|
| README | 自我介绍 + 使命 + 合作品牌墙 + 4 项数据 + 「上线路径」时间线（Call→Build→Launch→Compound） | 正文 |
| **Idea Lab** | 售前 Agent 核心：输入网站/工具名/类别/目标 → 生成视频概念（标题/hook/大纲/缩略图草案）。**实为本地模板拼装，无 LLM 调用** | 表单生成器 |
| Orbit | 30 个视频排成 3D 环（CSS transform，可拖拽旋转），展示内容量 | 视觉炫技 |
| Hits | Top 30 视频条形图（平方根比例尺）+ 主题筛选 | 数据证明 |
| More/Fewer | 「猜浏览量」小游戏（streak/best 记分） | 互动留客 |
| Terminal | 假命令行：`help`、`test your-tool` | 视觉炫技 |
| Media Kit | 四个 Tab（Overview/Audience/Breakdown/Vs. ads）：订阅/浏览/互动率/受众画像（年龄/性别/地区百分数） | 数据证明 |
| Reviews | 视频列表（最热/最新切换 + 搜索 + 主题筛选），#1 置顶带 9.2/10 评分 + BUY 标记 | 案例墙 |
| Statements | 7 条客户证言（真名+真域名） | 信任 |
| Formats | 三档服务套餐（Integration 48-72h / Dedicated review 3-5天 / Launch bundle）+ 需求生成器（输出 #SK-5963 编号请求单）+ Book call | **报价转化** |
| Reach | 触达计算器：拖动预期浏览量 → 按受众占比换算（25-44 岁多少人在看等），带免责声明 | **价格正当化** |
| FAQ | 7 条折叠问答，第一条就是「打分差怎么办？你付费买的是测试和曝光，不是分数」 | 异议处理 |
| Contact (Mail) | 预填好的邮件草稿 + 全部社媒链接 + 防诈骗声明 | 兜底转化 |
| Trash「Bought reviews (0)」 | 永远为空的「付费好评」文件夹——「你买的是测试和曝光，从来不是分数」 | 信任装置（神来之笔） |

另有桌面交互：换壁纸（W）、深浅色切换、窗口整理、⌘K 搜索、开机动画。

## 三、技术栈（实测）

- **纯静态单文件 HTML**（~412KB），无框架（无 React/Next/Vue）
- 仅两个 CDN 依赖：GSAP 3.12.5 + Draggable（窗口拖拽/动画）
- 全部 CSS 内联（~184KB）+ 全部 JS 内联（~105KB）
- 字体：Inter Tight + Instrument Serif（斜体点缀）+ JetBrains Mono（标签/终端）+ Anton/Montserrat
- 图片 145 张（视频缩略图），无 canvas；Orbit 3D 是纯 CSS transform
- **零 LLM 调用、零后端**：fetch 只有 3 处（Plausible/GA4 统计）；Idea Lab 生成、Terminal、Reach 计算全是本地逻辑
- 部署：任意静态托管即可（Vercel/Cloudflare Pages 级别）

## 四、设计精华（值得移植的思路）

1. **隐喻一致性**：整个售前流程包装成「操作系统」——进入（开机）→ 破冰（来电）→ 了解（App）→ 询价（Formats/Reach）→ 转化（Calendly），每一步都有真实产品感
2. **信任装置**：Bought reviews 空文件夹、"你买的不是分数"、真实数据+免责声明、防诈骗声明——诚实本身作为卖点
3. **售前 Agent 的「AI」是戏剧**：Idea Lab 用假 AI 壳收集线索信息（工具/类别/目标=资格认定），真转化在 Calendly。对我们来说可以**反着来：壳照抄，芯换成真 LLM**（FoundU 本来就有 AI 网关和真匹配能力）
4. **数据证明层**：Media Kit/Reviews/Orbit/Hits 用真实数据堆密度，假数据撑不起这个站

## 五、复刻评估

- **难度：中偏低**。无框架无后端，纯 HTML/CSS/JS；工作量主要在窗口管理器（拖拽/层级/最小化）、锁屏→来电→桌面序列动画、Orbit/Hits/游戏三个炫技件，以及 13 个 App 的内容填充
- **工期直觉**：壳（窗口系统+锁屏+来电）1-2 天；App 内容填充与数据接线 2-3 天；FoundU 定制（真 LLM 生成、真匹配数据）另计
- **必须替换**：全部英文文案、博主身份（照片/视频/社媒）、YouTube 数据、视频缩略图、Calendly
- **不能照抄**：「个人博主卖广告位」的业务叙事 → 要换成 FoundU 的猎头/约面服务叙事；「不强调 AI」的对外口径要重新权衡（这个站的形态本身就是 AI 产品感）

## 六、FoundU 版改造构想（FoundU OS 售前站）

- 锁屏 → 「来自 FoundU 创始人/业务助理的视频来电」→ 桌面
- README：FoundU 定位（找到对的人，约到面试桌前）+ 服务 + 数据（入库人才数/访谈场次/成单数）
- Idea Lab → **需求生成器**：输入公司+岗位+三维缺口 → 生成寻访方案（可接真 LLM）
- Reach → **人才库覆盖计算器**：输入需求条件 → 按库内画像换算「能捞到多少人」
- Reviews → 匹配案例墙（脱敏）；Statements → 客户证言；Media Kit → 业务数据面板
- Formats → 服务套餐（猎头交付 / 约面服务 / 单次推荐）
- 信任装置 → 「保 offer 中介 (0)」「包装简历 (0)」之类的空文件夹
