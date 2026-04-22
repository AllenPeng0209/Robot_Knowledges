# Wiki LLM v2 规则更新说明

日期：2026-04-17  
状态：Implemented  
参考：

- [Karpathy LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- [Rohit LLM Wiki v2](https://gist.github.com/rohitg00/2067ab416f7bbe447c1977edaaa681e2)

## 这次为什么要更新

你当前这套机器人知识库已经不是几十页的小型 wiki，而是几百页的长期系统。原来的规则足够支撑 `raw sources + wiki + schema`，但还不够支撑：

- 页面老化
- 结论 supersession
- 检索规模化
- 自动化维护
- 质量自纠错
- 治理与审计

Rohit 这版 gist 最有价值的地方，不是推翻 Karpathy，而是把“怎么防止 wiki 长大后腐烂”讲清楚了。

## 当前规则的主要短板

### 1. 生命周期太弱

你原来的 `Schema.md` 只有 `status`，没有明确：

- 什么页面该 stale
- 什么页面该 superseded
- 什么页面需要 last confirmed
- 结论怎样随着新证据自动降级

### 2. 关系层太弱

你现在大量依赖 wikilink，但缺少 typed relationship 规则。  
这会导致：

- 页很多，但关系语义不够硬
- LLM 很难稳定判断 `uses / depends_on / supersedes / benchmark_for`

### 3. 仍默认 Index 是主检索入口

这在页数少时没问题，但库一大就会失效。  
更合理的规则是：`Index 给人看，Map + folder + rg 给 LLM 用。`

### 4. lint 还是偏“提醒”

老版 checklist 主要是查漏，没把：

- stale
- supersession
- duplicate
- typed relationship
- governance

这些问题纳入常规维护。

### 5. 缺少 crystallization 规则

你已经在实际操作里做了很多“问答回写”，但旧规则没有把它正式定义成一条系统原则。

## 这次已经落地的更新

### A. `00_System/Schema.md` 改成单文件版 schema

主规则文件现在保留原版 LLM Wiki 的核心结构：

- 三层结构
- ingest / query / lint
- index / log
- 最小页面契约
- 基础检索规则

同时只把当前真正需要的增强项轻量并入主文件：

- 页面生命周期
- confidence / source_count / last_confirmed
- supersession 与 contradiction 处理
- 轻量知识图谱规则
- typed relationship
- crystallization

### B. `Wiki_Lint_Checklist.md` 从基础检查升级为维护型 lint

新增了：

- 生命周期检查
- 关系图谱检查
- 自动化与运维检查
- 治理与安全检查

这让 lint 从“看有没有漏页”升级成“看系统有没有开始腐烂”。

## 这次没有照抄 gist 的地方

### 1. 没直接上逐 claim 打分

gist 倾向于每条 fact 都有 confidence。  
对你当前这套 Obsidian repo，马上这么做会带来很高维护成本。

所以当前采用：

- 先做 `页面级 confidence`
- 高时效页面补 `last_confirmed / source_count`
- 有必要时做 `页内 supersession`

这是更现实的过渡方案。

### 2. 没直接上 graph database

gist 的方向是对的，但你当前更适合：

- typed frontmatter
- typed table columns
- typed narrative links
- map pages

先把轻量图谱规则写稳，再考虑是否需要更重的 graph infra。

### 3. 没直接要求 embeddings / hybrid search infra

你当前本地工作流已经有：

- folder hierarchy
- map pages
- `rg`
- durable page taxonomy

在这个阶段，这套组合比“为了 search 而 search”更值得先打磨。

## 对你这套库最重要的三条新增原则

### 1. 新知识默认有生命周期

以后不是“写进 wiki 就永久成立”，而是：

- 新证据能强化它
- 时间能削弱它
- 新结论能 supersede 它

### 2. 重要关系要 typed，不要只说相关

以后尽量少写“相关页面”，多在正文、表格和 frontmatter 里明确：

- depends on
- competes with
- supersedes
- benchmark for
- deployed in

### 3. 探索结果要 crystallize

聊天、调研、分析结束后，不只是“回答完了”，而是要问：

- 这是不是 durable page
- 这是不是 thesis
- 这是不是 comparison
- 这是不是 output 素材

## 你下一步最值得做的迁移

### 第一批

- 给 `20_Research/` 下高时效页补 `last_confirmed`
- 给 geography、政策、玩家页里变化快的页面补 `source_count`
- 给明显被替代的页面加 supersession 标记

### 第二批

- 给 map / thesis 页补更清楚的 typed relationship 写法
- 把“值得回写”的判断做成固定操作模板

### 第三批

- 如果页数继续快速增长，再考虑更强的 search / graph 层

## 一句话结论

这次更新的核心，不是把规则拆成两套，而是把它压成 `一份 Karpathy-first、但足够适配当前规模的单文件 schema`。
