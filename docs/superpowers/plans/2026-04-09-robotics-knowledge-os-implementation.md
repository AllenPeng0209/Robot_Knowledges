# 机器人产业认知操作系统 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 在 Obsidian vault 中落地机器人产业认知操作系统的第一版，实现目录骨架、系统文件、模板文件、首批地图页、首批核心知识页与日常维护工作流。

**Architecture:** 先搭建可复利的知识系统底座，再填入高杠杆内容页。实现顺序遵循 `system -> templates -> maps -> core pages -> operations -> indexing`，确保后续新增 source 时可以按统一 schema 持续维护，而不是继续堆散乱笔记。

**Tech Stack:** Markdown, Obsidian, YAML frontmatter, shell verification (`rg`, `find`, `test`)

---

## Scope

本计划只覆盖第一版实施，不追求一次性写满全部 50 个页面。第一版交付物是：

1. 顶层目录骨架
2. `00_System` 核心文件
3. 可复用模板文件
4. 首批地图页
5. 首批核心知识页骨架
6. `ingest / query / lint` 操作页
7. 可读、可导航、可继续扩展的 `Index.md`

不在本计划中的内容：

- 批量抓取外部资料
- 自动化脚本
- Dataview 高级查询
- 全量 50 页的深度内容填充
- 发布型输出成文

## File Map

### Create directories

- `00_System/`
- `00_System/Templates/`
- `01_Inbox/ToProcess/`
- `01_Inbox/QuickNotes/`
- `01_Inbox/Clippings/`
- `02_Sources/Reports/`
- `02_Sources/Papers/`
- `02_Sources/Earnings/`
- `02_Sources/Interviews/`
- `02_Sources/News/`
- `02_Sources/Policies/`
- `02_Sources/Videos_Podcasts/`
- `02_Sources/Teardowns/`
- `02_Sources/Assets/`
- `10_Wiki/11_Maps/`
- `10_Wiki/12_Players/`
- `10_Wiki/13_Sectors/`
- `10_Wiki/14_Value_Chain/`
- `10_Wiki/15_Hardware/`
- `10_Wiki/16_Software/`
- `10_Wiki/17_Systems/`
- `10_Wiki/18_Scenarios/`
- `10_Wiki/19_Geographies/`
- `20_Research/21_Theses/`
- `20_Research/22_Comparisons/`
- `20_Research/23_Company_Deep_Dives/`
- `20_Research/24_Tech_Route_Debates/`
- `20_Research/25_Industry_Evolution/`
- `20_Research/26_Key_Questions/`
- `30_Operations/Daily/`
- `30_Operations/Weekly/`
- `30_Operations/Monthly/`
- `30_Operations/Source_Ingests/`
- `30_Operations/Question_Pipeline/`
- `30_Operations/Output_Pipeline/`
- `40_Outputs/Essays/`
- `40_Outputs/Memos/`
- `40_Outputs/Slide_Outlines/`
- `40_Outputs/Briefings/`
- `90_Archive/`

### Create files

- `00_System/MOC_Robotics.md`
- `00_System/Index.md`
- `00_System/Log.md`
- `00_System/Schema.md`
- `00_System/Templates/Map_Template.md`
- `00_System/Templates/Company_Template.md`
- `00_System/Templates/Concept_Template.md`
- `00_System/Templates/Thesis_Template.md`
- `00_System/Templates/Ingest_Record_Template.md`
- `10_Wiki/11_Maps/机器人产业全景图｜地图.md`
- `10_Wiki/11_Maps/机器人玩家地图｜地图.md`
- `10_Wiki/11_Maps/机器人产业链总图｜地图.md`
- `10_Wiki/11_Maps/机器人硬件总纲｜地图.md`
- `10_Wiki/11_Maps/机器人软件栈总纲｜地图.md`
- `10_Wiki/17_Systems/01_Core_Architecture/机器人系统架构总览｜系统.md`
- `10_Wiki/13_Sectors/具身智能 Embodied AI｜概念.md`
- `10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道.md`
- `10_Wiki/13_Sectors/移动操作 Mobile Manipulation｜赛道.md`
- `10_Wiki/13_Sectors/工业机器人 Industrial Robot｜赛道.md`
- `10_Wiki/13_Sectors/仓储机器人 Warehouse Robotics｜赛道.md`
- `10_Wiki/13_Sectors/服务机器人 Service Robot｜赛道.md`
- `10_Wiki/12_Players/11_Automakers/特斯拉 Optimus｜公司.md`
- `10_Wiki/12_Players/05_Embodiment_OEMs/Figure AI｜公司.md`
- `10_Wiki/12_Players/05_Embodiment_OEMs/宇树科技 Unitree｜公司.md`
- `10_Wiki/12_Players/01_Software_Models/NVIDIA｜公司.md`
- `10_Wiki/14_Value_Chain/机器人价值分配 Value Capture｜专题.md`
- `10_Wiki/14_Value_Chain/人形机器人 BOM 与成本结构｜专题.md`
- `10_Wiki/15_Hardware/执行器 Actuator｜硬件.md`
- `10_Wiki/15_Hardware/谐波减速器 Harmonic Reducer｜零部件.md`
- `10_Wiki/15_Hardware/灵巧手 Dexterous Hand｜系统.md`
- `10_Wiki/16_Software/05_Runtime_Control/ROS 2｜软件.md`
- `10_Wiki/16_Software/05_Runtime_Control/运动规划 Motion Planning｜软件.md`
- `10_Wiki/16_Software/05_Runtime_Control/全身控制 Whole-Body Control｜软件.md`
- `10_Wiki/16_Software/01_Foundation_Models/VLA Vision-Language-Action｜方法.md`
- `20_Research/21_Theses/车厂入局机器人逻辑｜专题.md`
- `20_Research/21_Theses/大厂入局机器人逻辑｜专题.md`
- `20_Research/21_Theses/从 Demo 到 Deployment｜专题.md`
- `30_Operations/Source_Ingests/README.md`
- `30_Operations/Question_Pipeline/README.md`
- `30_Operations/Output_Pipeline/README.md`
- `30_Operations/Weekly/Wiki_Lint_Checklist.md`

### Modify files

- `docs/superpowers/specs/2026-04-09-robotics-knowledge-os-design.md`
  - 只在需要时补充与实际实施偏差有关的说明

## Task 1: Create the directory skeleton

**Files:**
- Create: all directories listed in `File Map > Create directories`
- Test: filesystem only

- [ ] **Step 1: Write the expected directory list**

Create a scratch checklist in the terminal from the file map above. The implementation should create every listed directory and no extra top-level folders.

- [ ] **Step 2: Run a failing verification before creation**

Run:

```bash
test -d 00_System && test -d 10_Wiki/11_Maps && test -d 30_Operations/Source_Ingests
```

Expected: command exits non-zero because the directories do not exist yet.

- [ ] **Step 3: Create the directories**

Run:

```bash
mkdir -p \
  00_System/Templates \
  01_Inbox/ToProcess 01_Inbox/QuickNotes 01_Inbox/Clippings \
  02_Sources/Reports 02_Sources/Papers 02_Sources/Earnings 02_Sources/Interviews \
  02_Sources/News 02_Sources/Policies 02_Sources/Videos_Podcasts 02_Sources/Teardowns 02_Sources/Assets \
  10_Wiki/11_Maps 10_Wiki/12_Players 10_Wiki/13_Sectors 10_Wiki/14_Value_Chain \
  10_Wiki/15_Hardware 10_Wiki/16_Software 10_Wiki/17_Systems 10_Wiki/18_Scenarios 10_Wiki/19_Geographies \
  20_Research/21_Theses 20_Research/22_Comparisons 20_Research/23_Company_Deep_Dives \
  20_Research/24_Tech_Route_Debates 20_Research/25_Industry_Evolution 20_Research/26_Key_Questions \
  30_Operations/Daily 30_Operations/Weekly 30_Operations/Monthly 30_Operations/Source_Ingests \
  30_Operations/Question_Pipeline 30_Operations/Output_Pipeline \
  40_Outputs/Essays 40_Outputs/Memos 40_Outputs/Slide_Outlines 40_Outputs/Briefings \
  90_Archive
```

- [ ] **Step 4: Verify the directories exist**

Run:

```bash
find 00_System 01_Inbox 02_Sources 10_Wiki 20_Research 30_Operations 40_Outputs 90_Archive -maxdepth 2 -type d | sort
```

Expected: every directory from the file map appears in the output.

- [ ] **Step 5: Optional commit**

If this vault is later turned into a git repo:

```bash
git add 00_System 01_Inbox 02_Sources 10_Wiki 20_Research 30_Operations 40_Outputs 90_Archive
git commit -m "chore: create robotics knowledge base directory skeleton"
```

If git is not initialized, skip this step.

## Task 2: Create the system control files

**Files:**
- Create: `00_System/MOC_Robotics.md`
- Create: `00_System/Index.md`
- Create: `00_System/Log.md`
- Create: `00_System/Schema.md`
- Test: `00_System/MOC_Robotics.md`
- Test: `00_System/Index.md`
- Test: `00_System/Log.md`
- Test: `00_System/Schema.md`

- [ ] **Step 1: Write a failing content check**

Run:

```bash
rg -n "^# " 00_System/MOC_Robotics.md 00_System/Index.md 00_System/Log.md 00_System/Schema.md
```

Expected: `rg` exits non-zero because the files do not exist yet.

- [ ] **Step 2: Create `00_System/MOC_Robotics.md`**

Use this content:

```md
# 机器人产业认知操作系统｜MOC

## 这页是什么

这是整个机器人产业知识库的总入口页，用于导航关键地图、关键玩家、关键专题与操作流程。

## 核心导航

- [[10_Wiki/11_Maps/机器人产业全景图｜地图]]
- [[10_Wiki/11_Maps/机器人玩家地图｜地图]]
- [[10_Wiki/11_Maps/机器人产业链总图｜地图]]
- [[10_Wiki/11_Maps/机器人硬件总纲｜地图]]
- [[10_Wiki/11_Maps/机器人软件栈总纲｜地图]]
- [[10_Wiki/17_Systems/01_Core_Architecture/机器人系统架构总览｜系统]]

## 操作入口

- [[00_System/Schema]]
- [[00_System/Index]]
- [[00_System/Log]]
- [[30_Operations/Source_Ingests/README]]
- [[30_Operations/Weekly/Wiki_Lint_Checklist]]

## 当前优先主题

- 人形机器人
- 移动操作
- 车厂入局逻辑
- 机器人软硬件栈
- 从 Demo 到 Deployment
```

- [ ] **Step 3: Create `00_System/Index.md`**

Use this content:

```md
# Index

## Maps

- [[00_System/MOC_Robotics]] - 整个机器人知识库的总入口。

## Sectors

<!-- add sector pages here -->

## Players

<!-- add player pages here -->

## Value Chain

<!-- add value-chain pages here -->

## Hardware

<!-- add hardware pages here -->

## Software

<!-- add software pages here -->

## Systems

<!-- add system pages here -->

## Research

<!-- add thesis and comparison pages here -->
```

- [ ] **Step 4: Create `00_System/Log.md`**

Use this content:

```md
# Log

## [2026-04-09] init | 创建机器人产业认知操作系统实施计划

- 初始化实施计划
- 待创建目录骨架、模板文件、地图页和首批核心知识页
```

- [ ] **Step 5: Create `00_System/Schema.md`**

Use this content:

```md
# Schema

## 系统原则

1. 原始资料放在 `02_Sources/`
2. 稳定知识放在 `10_Wiki/`
3. 时效性判断放在 `20_Research/`
4. 日常维护动作放在 `30_Operations/`
5. 输出草稿放在 `40_Outputs/`

## 页面命名

- 中文标题为主
- 保留英文别名
- 统一使用类型后缀，如 `｜地图`、`｜公司`、`｜专题`

## 维护工作流

1. ingest 新 source
2. 更新 wiki 页面
3. 更新 `Index.md`
4. 追加 `Log.md`
5. 每周执行 lint
```

- [ ] **Step 6: Verify the files**

Run:

```bash
rg -n "^# " 00_System/MOC_Robotics.md 00_System/Index.md 00_System/Log.md 00_System/Schema.md
```

Expected: all four files return a top-level heading.

- [ ] **Step 7: Optional commit**

```bash
git add 00_System/MOC_Robotics.md 00_System/Index.md 00_System/Log.md 00_System/Schema.md
git commit -m "docs: add robotics knowledge base system control files"
```

Skip if git is unavailable.

## Task 3: Create reusable page templates

**Files:**
- Create: `00_System/Templates/Map_Template.md`
- Create: `00_System/Templates/Company_Template.md`
- Create: `00_System/Templates/Concept_Template.md`
- Create: `00_System/Templates/Thesis_Template.md`
- Create: `00_System/Templates/Ingest_Record_Template.md`
- Test: all files above

- [ ] **Step 1: Write a failing check**

Run:

```bash
rg -n "^---$" 00_System/Templates/*.md
```

Expected: no matches because the files do not exist yet.

- [ ] **Step 2: Create `00_System/Templates/Map_Template.md`**

Use this content:

```md
---
type: map
status: active
domain: robotics
focus: []
aliases: []
tags: [map, robotics]
updated: 2026-04-09
summary:
---

# 标题｜地图

## 这页回答什么

## 核心结论

## 子主题导航

## 关键页面

## 关键问题

## 相关来源
```

- [ ] **Step 3: Create `00_System/Templates/Company_Template.md`**

Use this content:

```md
---
type: company
status: active
name_cn:
name_en:
category:
country:
sector_focus: []
importance:
listed:
tickers: []
aliases: []
tags: [company]
updated: 2026-04-09
summary:
---

# 标题｜公司

## 公司定位

## 为什么重要

## 核心产品与路线

## 能力拆解

## 优势

## 短板

## 关键观察

## 待验证问题

## 相关页面

## 主要来源
```

- [ ] **Step 4: Create `00_System/Templates/Concept_Template.md`**

Use this content:

```md
---
type: concept
subtype:
status: active
name_cn:
name_en:
aliases: []
tags: []
importance:
updated: 2026-04-09
summary:
---

# 标题

## 定义

## 为什么重要

## 技术原理

## 核心指标

## 技术路线分歧

## 产业链玩家

## 成本与瓶颈

## 与主轴赛道的关系

## 相关页面

## 主要来源
```

- [ ] **Step 5: Create `00_System/Templates/Thesis_Template.md`**

Use this content:

```md
---
type: thesis
status: active
confidence: medium
time_horizon:
tags: [thesis, robotics]
updated: 2026-04-09
summary:
---

# 标题｜专题

## 问题

## 结论

## 论据

## 反论据

## 我当前判断

## 什么会让我改观

## 相关页面

## 主要来源
```

- [ ] **Step 6: Create `00_System/Templates/Ingest_Record_Template.md`**

Use this content:

```md
---
type: ingest-record
status: active
source_type:
source_title:
source_date:
processed_on: 2026-04-09
related_pages: []
tags: [ingest]
summary:
---

# 标题｜Ingest

## Source

## 核心信息

## 更新了哪些页面

## 新增判断

## 待验证问题
```

- [ ] **Step 7: Verify every template has frontmatter and headings**

Run:

```bash
for f in 00_System/Templates/*.md; do echo "== $f =="; rg -n "^---$|^# |^## " "$f"; done
```

Expected: every template shows frontmatter delimiters and section headings.

- [ ] **Step 8: Optional commit**

```bash
git add 00_System/Templates/*.md
git commit -m "docs: add robotics knowledge base templates"
```

Skip if git is unavailable.

## Task 4: Create the foundational map pages and system overview page

**Files:**
- Create: `10_Wiki/11_Maps/机器人产业全景图｜地图.md`
- Create: `10_Wiki/11_Maps/机器人玩家地图｜地图.md`
- Create: `10_Wiki/11_Maps/机器人产业链总图｜地图.md`
- Create: `10_Wiki/11_Maps/机器人硬件总纲｜地图.md`
- Create: `10_Wiki/11_Maps/机器人软件栈总纲｜地图.md`
- Create: `10_Wiki/17_Systems/01_Core_Architecture/机器人系统架构总览｜系统.md`
- Test: all files above

- [ ] **Step 1: Write a failing link check**

Run:

```bash
rg -n "子主题导航|关键问题" 10_Wiki/11_Maps/*.md
```

Expected: no matches because the files do not exist yet.

- [ ] **Step 2: Create `10_Wiki/11_Maps/机器人产业全景图｜地图.md`**

Use this content:

```md
---
type: map
status: active
domain: robotics
focus: [humanoid, embodied-ai, mobile-manipulation]
aliases: []
tags: [map, robotics]
updated: 2026-04-09
summary: 机器人产业的总地图，连接赛道、玩家、产业链、软硬件与商业化问题。
---

# 机器人产业全景图｜地图

## 这页回答什么

机器人产业有哪些主要赛道、关键玩家、上中下游环节，以及主轴赛道和对照层之间如何连接。

## 核心结论

- 主轴是具身智能、人形机器人、移动操作
- 工业、仓储、服务机器人是重要对照层
- 产业理解必须同时覆盖玩家、产业链、软硬件与系统落地

## 子主题导航

- [[10_Wiki/13_Sectors/具身智能 Embodied AI｜概念]]
- [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]]
- [[10_Wiki/13_Sectors/移动操作 Mobile Manipulation｜赛道]]
- [[10_Wiki/11_Maps/机器人玩家地图｜地图]]
- [[10_Wiki/11_Maps/机器人产业链总图｜地图]]
- [[10_Wiki/11_Maps/机器人硬件总纲｜地图]]
- [[10_Wiki/11_Maps/机器人软件栈总纲｜地图]]

## 关键页面

- [[20_Research/21_Theses/车厂入局机器人逻辑｜专题]]
- [[20_Research/21_Theses/大厂入局机器人逻辑｜专题]]
- [[20_Research/21_Theses/从 Demo 到 Deployment｜专题]]

## 关键问题

- 哪些赛道会率先实现规模化落地
- 哪些玩家的优势更接近真实壁垒
- 机器人系统的核心约束在软件、硬件还是商业化

## 相关来源

- 待后续 ingest 补充
```

- [ ] **Step 3: Create the remaining four map pages and one system overview page**

For each page, fill `summary`, `这页回答什么`, `核心结论`, `子主题导航`, `关键页面`, and `关键问题` with domain-appropriate content:

- `10_Wiki/11_Maps/机器人玩家地图｜地图.md`
- `10_Wiki/11_Maps/机器人产业链总图｜地图.md`
- `10_Wiki/11_Maps/机器人硬件总纲｜地图.md`
- `10_Wiki/11_Maps/机器人软件栈总纲｜地图.md`
- `10_Wiki/17_Systems/01_Core_Architecture/机器人系统架构总览｜系统.md`

At minimum, each page must link to 4 or more other pages in this implementation plan.

- [ ] **Step 4: Verify every foundational map has the required sections**

Run:

```bash
for f in 10_Wiki/11_Maps/*.md 10_Wiki/17_Systems/01_Core_Architecture/机器人系统架构总览｜系统.md; do echo "== $f =="; rg -n "^## (这页回答什么|核心结论|子主题导航|关键页面|关键问题|相关来源)$" "$f"; done
```

Expected: each foundational page shows all required sections.

- [ ] **Step 5: Optional commit**

```bash
git add 10_Wiki/11_Maps/*.md
git add 10_Wiki/17_Systems/01_Core_Architecture/机器人系统架构总览｜系统.md
git commit -m "docs: add foundational robotics map pages"
```

Skip if git is unavailable.

## Task 5: Create the sector pages

**Files:**
- Create: `10_Wiki/13_Sectors/具身智能 Embodied AI｜概念.md`
- Create: `10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道.md`
- Create: `10_Wiki/13_Sectors/移动操作 Mobile Manipulation｜赛道.md`
- Create: `10_Wiki/13_Sectors/工业机器人 Industrial Robot｜赛道.md`
- Create: `10_Wiki/13_Sectors/仓储机器人 Warehouse Robotics｜赛道.md`
- Create: `10_Wiki/13_Sectors/服务机器人 Service Robot｜赛道.md`
- Test: all files above

- [ ] **Step 1: Write a failing section check**

Run:

```bash
rg -n "^## (定义|为什么重要|与主轴赛道的关系)$" 10_Wiki/13_Sectors/*.md
```

Expected: no matches because the files do not exist yet.

- [ ] **Step 2: Create `10_Wiki/13_Sectors/具身智能 Embodied AI｜概念.md`**

Use the concept template and fill these minimum sections:

```md
## 定义

具身智能是把感知、认知、决策与行动能力绑定到真实物理身体中的智能系统框架。

## 为什么重要

- 它是当前人形机器人和移动操作路线的核心叙事中枢
- 它连接大模型、机器人控制、真实世界数据和系统落地

## 与主轴赛道的关系

- 是人形机器人和移动操作机器人的核心概念页
- 向上连接 VLA、模仿学习、强化学习
- 向下连接本体、传感器、控制和部署
```

Populate the remaining sections using short, high-signal bullets.

- [ ] **Step 3: Create the other five sector pages from the concept template**

Each sector page must cover:

- 定义
- 为什么重要
- 商业化阶段
- 关键玩家
- 关键约束
- 与主轴赛道的关系
- 相关页面

- [ ] **Step 4: Verify every sector page links back to at least one map page**

Run:

```bash
rg -n "\[\[10_Wiki/11_Maps/" 10_Wiki/13_Sectors/*.md
```

Expected: every sector page contains at least one map-page backlink.

- [ ] **Step 5: Optional commit**

```bash
git add 10_Wiki/13_Sectors/*.md
git commit -m "docs: add robotics sector pages"
```

Skip if git is unavailable.

## Task 6: Create the player and thesis pages

**Files:**
- Create: `10_Wiki/12_Players/11_Automakers/特斯拉 Optimus｜公司.md`
- Create: `10_Wiki/12_Players/05_Embodiment_OEMs/Figure AI｜公司.md`
- Create: `10_Wiki/12_Players/05_Embodiment_OEMs/宇树科技 Unitree｜公司.md`
- Create: `10_Wiki/12_Players/01_Software_Models/NVIDIA｜公司.md`
- Create: `20_Research/21_Theses/车厂入局机器人逻辑｜专题.md`
- Create: `20_Research/21_Theses/大厂入局机器人逻辑｜专题.md`
- Create: `20_Research/21_Theses/从 Demo 到 Deployment｜专题.md`
- Test: all files above

- [ ] **Step 1: Write a failing frontmatter check**

Run:

```bash
rg -n "^type: (company|thesis)$" 10_Wiki/12_Players/*.md 20_Research/21_Theses/*.md
```

Expected: no matches because the files do not exist yet.

- [ ] **Step 2: Create the four company pages from `00_System/Templates/Company_Template.md`**

Minimum required content per company:

- 公司定位
- 为什么重要
- 核心产品与路线
- 能力拆解
- 优势
- 短板
- 关键观察
- 待验证问题
- 相关页面

Company-specific notes:

- `特斯拉 Optimus｜公司.md`: emphasize carmaker manufacturing leverage, FSD/AI reuse, supply chain, capital market attention
- `Figure AI｜公司.md`: emphasize startup positioning, partnerships, model/system narrative, commercialization uncertainty
- `宇树科技 Unitree｜公司.md`: emphasize China context, cost/performance, platform reach, productization speed
- `NVIDIA｜公司.md`: emphasize compute, simulation, training infrastructure, developer ecosystem rather than robot body

- [ ] **Step 3: Create the three thesis pages from `00_System/Templates/Thesis_Template.md`**

Minimum required content per thesis:

- 问题
- 结论
- 论据
- 反论据
- 我当前判断
- 什么会让我改观
- 相关页面

- [ ] **Step 4: Verify cross-links between player pages and thesis pages**

Run:

```bash
rg -n "车厂入局机器人逻辑｜专题|大厂入局机器人逻辑｜专题|从 Demo 到 Deployment｜专题" 10_Wiki/12_Players/*.md
rg -n "特斯拉 Optimus｜公司|Figure AI｜公司|宇树科技 Unitree｜公司|NVIDIA｜公司" 20_Research/21_Theses/*.md
```

Expected: player pages reference relevant thesis pages, and thesis pages reference relevant player pages.

- [ ] **Step 5: Optional commit**

```bash
git add 10_Wiki/12_Players/*.md 20_Research/21_Theses/*.md
git commit -m "docs: add initial robotics player and thesis pages"
```

Skip if git is unavailable.

## Task 7: Create the value-chain, hardware, and software core pages

**Files:**
- Create: `10_Wiki/14_Value_Chain/机器人价值分配 Value Capture｜专题.md`
- Create: `10_Wiki/14_Value_Chain/人形机器人 BOM 与成本结构｜专题.md`
- Create: `10_Wiki/15_Hardware/执行器 Actuator｜硬件.md`
- Create: `10_Wiki/15_Hardware/谐波减速器 Harmonic Reducer｜零部件.md`
- Create: `10_Wiki/15_Hardware/灵巧手 Dexterous Hand｜系统.md`
- Create: `10_Wiki/16_Software/05_Runtime_Control/ROS 2｜软件.md`
- Create: `10_Wiki/16_Software/05_Runtime_Control/运动规划 Motion Planning｜软件.md`
- Create: `10_Wiki/16_Software/05_Runtime_Control/全身控制 Whole-Body Control｜软件.md`
- Create: `10_Wiki/16_Software/01_Foundation_Models/VLA Vision-Language-Action｜方法.md`
- Test: all files above

- [ ] **Step 1: Write a failing section check**

Run:

```bash
rg -n "^## (为什么重要|技术路线分歧|相关页面)$" 10_Wiki/15_Hardware/*.md 10_Wiki/16_Software/*.md
```

Expected: no matches because the files do not exist yet.

- [ ] **Step 2: Create the two value-chain thesis pages**

Use the thesis template and make sure both pages include:

- clear value capture logic
- bottleneck discussion
- upstream / midstream / downstream structure
- links to relevant hardware, software, and player pages

- [ ] **Step 3: Create the three hardware pages from the concept template**

Minimum required emphasis:

- `执行器 Actuator｜硬件.md`: role in motion output, performance metrics, supplier relevance
- `谐波减速器 Harmonic Reducer｜零部件.md`: precision, cost, wear, supplier concentration
- `灵巧手 Dexterous Hand｜系统.md`: capability upside, control complexity, cost tradeoff, hype vs deployability

- [ ] **Step 4: Create the four software pages from the concept template**

Minimum required emphasis:

- `ROS 2｜软件.md`: middleware role, ecosystem value, deployment caveats
- `运动规划 Motion Planning｜软件.md`: planning layers, system interfaces, deployability constraints
- `全身控制 Whole-Body Control｜软件.md`: system importance for humanoids and mobile manipulation
- `VLA Vision-Language-Action｜方法.md`: why it matters, data requirements, current limits

- [ ] **Step 5: Verify hardware and software pages have outbound links**

Run:

```bash
for f in 10_Wiki/15_Hardware/*.md 10_Wiki/16_Software/*.md; do echo "== $f =="; rg -n "\[\[" "$f"; done
```

Expected: every file links to at least two other pages.

- [ ] **Step 6: Optional commit**

```bash
git add 10_Wiki/14_Value_Chain/*.md 10_Wiki/15_Hardware/*.md 10_Wiki/16_Software/*.md
git commit -m "docs: add robotics value-chain hardware and software pages"
```

Skip if git is unavailable.

## Task 8: Create the operations workflow pages

**Files:**
- Create: `30_Operations/Source_Ingests/README.md`
- Create: `30_Operations/Question_Pipeline/README.md`
- Create: `30_Operations/Output_Pipeline/README.md`
- Create: `30_Operations/Weekly/Wiki_Lint_Checklist.md`
- Test: all files above

- [ ] **Step 1: Write a failing heading check**

Run:

```bash
rg -n "^# " 30_Operations/Source_Ingests/README.md 30_Operations/Question_Pipeline/README.md 30_Operations/Output_Pipeline/README.md 30_Operations/Weekly/Wiki_Lint_Checklist.md
```

Expected: files do not exist yet.

- [ ] **Step 2: Create `30_Operations/Source_Ingests/README.md`**

Use this content:

```md
# Source Ingest Workflow

## 步骤

1. 将原始资料放入 `02_Sources/`
2. 基于 `00_System/Templates/Ingest_Record_Template.md` 创建 ingest 记录
3. 更新相关 wiki 页面
4. 更新 `00_System/Index.md`
5. 在 `00_System/Log.md` 追加一条记录

## 每次 ingest 的最低产出

- 1 个 source summary
- 3 到 8 个页面更新
- 1 个新增判断或待验证问题
```

- [ ] **Step 3: Create `30_Operations/Question_Pipeline/README.md`**

Use this content:

```md
# Question Pipeline

## 什么问题值得回写

- 路线比较
- 玩家差异
- 成本结构
- 商业化约束
- 产业演化判断

## 回写形式

- `20_Research/21_Theses/`
- `20_Research/22_Comparisons/`
- `20_Research/26_Key_Questions/`
```

- [ ] **Step 4: Create `30_Operations/Output_Pipeline/README.md`**

Use this content:

```md
# Output Pipeline

## 输出来源

- 地图页
- 专题页
- 比较页
- 公司页

## 输出目标

- Memo
- 文章
- 演讲提纲
- Briefing

## 每周要求

- 至少把 1 到 3 个研究页推进成输出草稿
```

- [ ] **Step 5: Create `30_Operations/Weekly/Wiki_Lint_Checklist.md`**

Use this content:

```md
# Wiki Lint Checklist

## 结构检查

- [ ] 是否有孤儿页面
- [ ] 是否有目录存在但没有内容
- [ ] 是否有地图页缺少关键链接

## 内容检查

- [ ] 是否有只有定义没有判断的空心页
- [ ] 是否有明显过时结论
- [ ] 是否有被多次提及但未独立成页的关键概念
- [ ] 是否有关键争议尚未显式写出

## 研究检查

- [ ] 是否需要补 source
- [ ] 是否有值得回写为 thesis/comparison 的新问题
- [ ] 是否有内容值得推进到 `40_Outputs/`
```

- [ ] **Step 6: Verify the workflow pages**

Run:

```bash
rg -n "^# |^## |^- \[ \]" 30_Operations/Source_Ingests/README.md 30_Operations/Question_Pipeline/README.md 30_Operations/Output_Pipeline/README.md 30_Operations/Weekly/Wiki_Lint_Checklist.md
```

Expected: all files show headings, and the lint checklist shows checkbox items.

- [ ] **Step 7: Optional commit**

```bash
git add 30_Operations/Source_Ingests/README.md 30_Operations/Question_Pipeline/README.md 30_Operations/Output_Pipeline/README.md 30_Operations/Weekly/Wiki_Lint_Checklist.md
git commit -m "docs: add robotics knowledge base operating workflows"
```

Skip if git is unavailable.

## Task 9: Update the index and log with the new pages

**Files:**
- Modify: `00_System/Index.md`
- Modify: `00_System/Log.md`
- Test: `00_System/Index.md`
- Test: `00_System/Log.md`

- [ ] **Step 1: Write the expected entries before editing**

The updated `Index.md` must list every page created in Tasks 4 through 8 under the correct section. The updated `Log.md` must contain at least one entry per major implementation milestone.

- [ ] **Step 2: Update `00_System/Index.md`**

Add bullets under these sections:

- `Maps`
- `Sectors`
- `Players`
- `Value Chain`
- `Hardware`
- `Software`
- `Systems`
- `Research`

Each bullet should include a wikilink and a one-line summary, for example:

```md
- [[10_Wiki/12_Players/05_Embodiment_OEMs/Figure AI｜公司]] - 人形机器人新创代表玩家之一，适合放在新创打法比较语境中阅读。
```

- [ ] **Step 3: Update `00_System/Log.md`**

Append entries in this format:

```md
## [2026-04-09] scaffold | 创建目录骨架与系统文件
## [2026-04-09] pages | 初始化地图页、赛道页与核心知识页
## [2026-04-09] ops | 初始化 ingest、query、lint 操作页
```

- [ ] **Step 4: Verify the index coverage**

Run:

```bash
rg -n "机器人产业全景图｜地图|具身智能 Embodied AI｜概念|特斯拉 Optimus｜公司|执行器 Actuator｜硬件|ROS 2｜软件|车厂入局机器人逻辑｜专题" 00_System/Index.md
```

Expected: all listed pages appear in `Index.md`.

- [ ] **Step 5: Verify the log coverage**

Run:

```bash
rg -n "^## \[2026-04-09\] (init|scaffold|pages|ops) \|" 00_System/Log.md
```

Expected: all milestone entries appear in `Log.md`.

- [ ] **Step 6: Optional commit**

```bash
git add 00_System/Index.md 00_System/Log.md
git commit -m "docs: index and log initial robotics knowledge base pages"
```

Skip if git is unavailable.

## Task 10: Final verification pass

**Files:**
- Test: entire vault structure created by this plan

- [ ] **Step 1: Verify file presence**

Run:

```bash
find 00_System 10_Wiki 20_Research 30_Operations -type f | sort
```

Expected: all files from the file map appear.

- [ ] **Step 2: Verify every created markdown file has a top-level heading**

Run:

```bash
find 00_System 10_Wiki 20_Research 30_Operations -name "*.md" -print0 | xargs -0 rg -n "^# "
```

Expected: one or more top-level heading matches for every created file.

- [ ] **Step 3: Verify core cross-links exist**

Run:

```bash
rg -n "\[\[10_Wiki/11_Maps/机器人产业全景图｜地图\]\]" 00_System/MOC_Robotics.md 10_Wiki/13_Sectors/*.md 10_Wiki/12_Players/*.md
rg -n "\[\[00_System/Index\]\]|\[\[00_System/Log\]\]|\[\[00_System/Schema\]\]" 00_System/MOC_Robotics.md
```

Expected: map links and system-control links resolve from multiple pages.

- [ ] **Step 4: Manually scan for broken conventions**

Review all created files for:

- missing frontmatter where expected
- missing type suffixes in titles
- missing `相关页面` sections
- pages with no outbound links
- pages that duplicate each other too heavily

- [ ] **Step 5: Optional commit**

```bash
git add 00_System 10_Wiki 20_Research 30_Operations
git commit -m "feat: initialize robotics knowledge operating system v1"
```

Skip if git is unavailable.

## Review Notes

- This plan intentionally delivers a working knowledge-base operating system before expanding breadth.
- The first execution pass should favor short but connected pages over deep single-page essays.
- Any page created in this plan can remain partially stubbed, but it must satisfy the schema, contain useful initial judgment, and link to neighboring pages.

## Execution Handoff

After this plan is approved, there are two valid execution modes:

1. Subagent-driven execution
2. Inline execution in the current session

If subagent-driven execution is chosen later, use fresh workers per task and review after each task.
If inline execution is chosen later, execute tasks in order and stop at logical checkpoints for review.
