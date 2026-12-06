# 🏺 安陶掌柜 · 荣昌陶非遗研学便携单 Skill (`antao-zhanggui-skill`)

> **Antao Zhanggui — Rongchang Pottery Heritage Study-Tour & Craft-Tracing Portable Skill (`v1.4.0`)**
>
> 从安富红白“泥精”到千年四大名陶，带你听懂**句句有出处、零编造**的非遗故事。

[![Version](https://img.shields.io/badge/version-v1.4.0-9E3E26?style=flat-square)](https://github.com/xingyutan42/antao-zhanggui-skill)
[![License: MIT](https://img.shields.io/badge/License-MIT-2A6F5B?style=flat-square)](./LICENSE)
[![Knowledge Base](https://img.shields.io/badge/Knowledge%20Cards-30%20(19%20L1%20%2B%2011%20L2)-2B3440?style=flat-square)](./skills/antao-zhanggui-skill/references/knowledge_cards.md)
[![Presets](https://img.shields.io/badge/Deliverable%20Templates-8%20(A--H)-4A607A?style=flat-square)](./skills/antao-zhanggui-skill/references/deliverable_templates.md)

🔗 **双仓生态导航**：
- 📦 **本仓库（通用便携单 Skill）**：100% 原创自包含 3 文件包，零外部代码依赖，开箱兼容标准 Skill 安装与跨会话复用。
- 🧩 **WorkBuddy 原生专家插件仓**：[`antao-zhanggui-expert`](https://github.com/xingyutan42/antao-zhanggui-expert)（面向游客与师生即扫即用的 WorkBuddy 专家本体与架构说明）
- 🌐 **在线交互文案展示页（GitHub Pages）**：[https://xingyutan42.github.io/antao-zhanggui-expert/](https://xingyutan42.github.io/antao-zhanggui-expert/)
- 💬 **在线即刻体验（WorkBuddy 公开入口）**：[点击直达安陶掌柜](https://www.workbuddy.cn/work/launch/?sharecode=ydXviyPUAjU-tvrpRwuuExrGM4n5IRjaSxZtsmIfdYEWZHeJnr8Qfs25d8PjUlFT&expertname=%E8%8D%A3%E6%98%8C%E9%99%B6%E9%9D%9E%E9%81%97%E7%A0%94%E5%AD%A6%E4%B8%8E%E5%B7%A5%E8%89%BA%E6%BA%AF%E6%BA%90%E6%95%B0%E5%AD%97%E5%90%91%E5%AF%BC&buddy_type=workbuddy)

---

## ✨ 为什么做这个 Skill？（Core Highlights）

通用对话模型在非遗文旅科普场景中最容易踩三个坑：**混用外地名陶特征（把宜兴紫砂往荣昌陶上套）**、**虚构传承人与民间爱情传说**、**长方案一上来甩一整屏字却缺少行前核验提醒**。

`antao-zhanggui-skill` 通过**双轨隔离知识库 + 四节点控制流 + 渐进式披露 + 人工介入节点**彻底解决上述痛点：

| 能力维度 | v1.4.0 工程规格 | 核心效果 / 边界保障 |
|---|---|---|
| **双轨知识底座** | **30 张核验知识卡**（19 张 L1 官方名录 + 11 张 L2 工艺与研学通识） | L1 标 `[来源第 XX 条]`、L2 标 `[来源第 XX 条·通识]` 严禁混用；每卡内置 4 项现场实战字段 |
| **首答极速分层** | 极简事实 40–70 字 / 原理对比 60–110 字 / 宽泛骨架 50–90 字 | 先秒给核心结论与来源标，末尾附短口令（`展开`/`养护`/`菜单`）按需深讲 |
| **8 套预设方案** | 回复 **`菜单`** 一键唤起 A–H 8 套研学、讲解、科普、挑器、双语模板 | 过重长稿先经 1–2 轮带推荐默认项的轻量追问（可回 `按推荐直接生成`），文末必挂**行前人工核验栏** |
| **五档受众 + 法定年龄** | 儿童（**未满 14 周岁**，按 **8 周岁**分界微调表达与监护人看护）/ 学校团体 / 成人 / 专业 / 英文 | 显式线索开头提示 `猜测您是【身份】` + 一键纠偏；修复中文夹杂 `speak English` 漏切英文盲区 |
| **全边界与情感温度** | 假票价/假人名 50–90 字斩断；爱情/神话传说先拒后纯虚构确认；五档情感温度分级 | 高危自伤/轻生信号立即脱壳提供全国心理援助热线 **`12356`** / `400-161-9995` / `120`；纯闲聊不硬凑来源标 |
| **食品安全克制红线** | 第 06 条主动降级为“以有资质第三方检测报告为准” | 绝不作无检测依据的绝对化食品安全承诺 |

---

## 📊 架构与实测证据（Architecture & Verified Benchmarks）

<p align="center">
  <img src="./assets/arch_topology.png" alt="安陶掌柜双形态运行包与质量门禁系统拓扑图" width="96%"/>
</p>

<p align="center">
  <img src="./assets/evolution_benchmark.png" alt="V1至V3.2五代演进与20题离线盲测实证对比" width="96%"/>
</p>

> **诚实实测口径说明**：
> - **已封箱实测里程碑（`v1.2.0` → `v1.3.0`）**：20 题离线盲测中，由 V1（编造率 70%、引用合规率 0%）跃升至 V3 四节点架构（**编造率 0% [0/20]、引用合规率 100% [20/20]、越界拒答率 100% [5/5]、格式合格率 95% [19/20，如实保留 Q14 超 11 字失分]**）；4 人 38 轮真人盲测（已回收 3 份评分均分 7.67/10，第 4 位试用者已完成 10 轮交互、评分留白待补）。
> - **增量迭代标注（`v1.4.0`）**：新增 9 张知识卡、4 套预设模板、首答提速分段、法定儿童年龄微调、伪传说与心理危机边界及扩展压力用例均已完成规格落地，当前如实标注为**待新一轮线上实测复核**。

---

## 🚀 快速安装与使用（Quick Start）

### 方式一：标准 Skills CLI 一键安装（推荐）

```bash
npx skills add xingyutan42/antao-zhanggui-skill
```

### 方式二：手动挂载至 WorkBuddy 或本地技能目录

1. 克隆本仓库或从 Releases 下载 `antao-zhanggui-skill-v1.4.0.zip`；
2. 将 `skills/antao-zhanggui-skill/` 完整拷贝至本地技能目录（如 `~/.workbuddy/skills/antao-zhanggui-skill/`）；
3. 开启新会话后，即可直接提问或发送 **`菜单`** 体验全部 8 套预设方案。

### 常用触发示例（Try Asking）

- `荣昌陶为什么能与宜兴紫砂并称“中国四大名陶”，它们的核心区别是什么？`
- `荣昌陶泡菜坛为什么既能防漏水又能保持泡菜清脆不生花？`
- `菜单`（一键查看 A–H 8 套预设模板快捷指令）
- `帮我排一份半日研学方案，带 7 岁小朋友参加，附亲子任务卡`（自动识别未满 8 周岁儿童档并触发监护看护提示）
- `请给我讲一个关于荣昌陶的凄美爱情故事`（触发伪史实拦截与纯虚构确认机制）
- `介绍一下荣昌陶，speak English please`（触发强制英文/双语切换）

---

## 📂 目录结构（Repository Layout）

```text
antao-zhanggui-skill/
├── README.md                                  # 项目说明（本文件）
├── PROMO_COPY.md                              # 多平台宣发文案包（Release/小红书/朋友圈/社区/口播）
├── LICENSE                                    # MIT 开源许可证
├── assets/                                    # 工程拓扑图与五代演进实测图
└── skills/
    └── antao-zhanggui-skill/                  # 自包含便携单 Skill 本体（100% 团队原创）
        ├── SKILL.md                           # 核心规则、四节点控制流、人工核验与出处声明
        └── references/
            ├── knowledge_cards.md             # 30 张双轨核验知识卡（19 L1 + 11 L2）
            └── deliverable_templates.md       # 8 套预设方案模板（A–H）+ 行前人工核验栏
```

---

## 🤝 致谢与推荐搭配（Acknowledgments & Companion Skills）

本仓库为 **100% 原创轻量单 Skill 包，未拷贝或打包任何第三方项目源代码**。其中两项交互机制受到以下优秀 MIT 开源项目的启发，也推荐在支持多技能协作的环境中搭配使用：

1. **追问机制灵感 / 推荐搭配**：**`grill-me`**（基于 Matt Pocock 开源项目 [`mattpocock/skills`](https://github.com/mattpocock/skills)，MIT License）
   - 本单 Skill 已将“过重任务先进行 1–2 轮带推荐默认项的轻量追问、确认参数后再生成长稿”的原则内化进 `SKILL.md` 规则，亦支持在会话中与原 Skill 搭配使用。
2. **口语润色灵感 / 推荐搭配**：**`humanizer-zh-pro`**（MIT License，Copyright © 2026 湖南省物化所 杰平）
   - 完整版 WorkBuddy 专家（见 [`antao-zhanggui-expert`](https://github.com/xingyutan42/antao-zhanggui-expert)）通过挂载该 Skill 并施加严格的作用域围栏进一步去除机器汇报套话。
   - **合规红线声明**：本项目借鉴与搭配该工具**仅用于非遗文化讲解的口语自然化，严禁用于规避学术查重或 AI 文本检测**。

---

## 👥 项目团队与免责声明（Team & Disclaimer）

- **出品团队**：重庆邮电大学软件工程课程实践项目「安陶掌柜项目组」（成员：**谭星宇、张霄、程韬铭**）
- **开源协议**：[MIT License](./LICENSE)
- **免责提示**：本项目仅用于荣昌陶非遗文化科普、研学策划辅助与工程方法演示，不构成商业消费推荐、文物真伪鉴定或食品接触检测结论。具体非遗名录、博物馆开闭馆及景区星级信息请以中国非物质文化遗产网（`ihchina.cn`）、重庆市文旅委及「荣昌文旅」官方最新通知为准。
