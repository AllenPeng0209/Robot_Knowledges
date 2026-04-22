# Schema

## 这份文件是什么

这是这套知识库唯一的主规则文件。  
目标是保持 Karpathy 原版 LLM Wiki 的轻骨架，同时补进你当前这套几百页知识库真正需要的少量增强规则。

它主要解决三件事：

- ingest
- query
- lint

## 一、三层结构

### 1. Raw Sources

位置：

- `02_Sources/`

规则：

- 这里是原始资料层
- 资料尽量保持原貌
- LLM 可以读取，但不应把这里当 wiki 正文来改写

### 2. Wiki

位置：

- `10_Wiki/`
- `20_Research/`

规则：

- `10_Wiki/` 放稳定知识
- `20_Research/` 放会变动的判断、比较、推演、deep dive
- wiki 是持久资产，回答里的重要结论应优先回写这里

### 3. Schema

位置：

- `00_System/Schema.md`

规则：

- schema 负责定义目录、命名、页面契约和工作流
- 你和 LLM 应持续共同进化这套规则

## 二、顶层目录职责

- `00_System/`：控制面、索引、规则、日志
- `02_Sources/`：原始资料
- `10_Wiki/`：稳定知识层
- `20_Research/`：研究与判断层
- `30_Operations/`：日常维护与运营动作
- `40_Outputs/`：面向外部或汇报的输出层

## 三、命名规则

- 中文标题为主
- 关键概念、公司、技术保留英文别名
- 标题统一加类型后缀，避免冲突

常用后缀：

- `｜地图`
- `｜公司`
- `｜概念`
- `｜赛道`
- `｜场景`
- `｜系统`
- `｜软件`
- `｜硬件`
- `｜专题`
- `｜方法`

新建前必须先搜索：

- 中文名
- 英文名
- 缩写
- 常见别名

默认优先：`更新旧页 > 新建重复页`

## 四、页面放置规则

### 放进 `10_Wiki/`

当内容满足以下条件时，优先放稳定知识层：

- 长期有效
- 可复用
- 主要是定义、框架、结构、taxonomy、长期样本

### 放进 `20_Research/`

当内容满足以下条件时，优先放研究层：

- 随新证据会变化
- 带明显判断
- 带竞争比较
- 带阶段性推演
- 带战略建议

## 五、页面最小契约

所有 durable page 至少要满足：

- 标题清晰
- 类型清晰
- 有 `summary`
- 有交叉链接
- 不是只有定义没有判断

### 推荐 frontmatter 最小集

#### map

- `type`
- `status`
- `updated`
- `summary`

#### thesis

- `type`
- `status`
- `confidence`
- `updated`
- `summary`

#### company

- `type`
- `status`
- `name_cn`
- `name_en`
- `updated`
- `summary`

#### scenario

- `type`
- `status`
- `updated`
- `summary`

### 高时效页面推荐补充

如果页面变化快、判断重、容易过时，建议逐步补：

- `last_confirmed`
- `source_count`
- `supersedes`
- `superseded_by`

先从：

- `20_Research/`
- `19_Geographies/`
- 高时效公司页

开始补，不要求全库一次性迁移。

## 六、轻量生命周期规则

页面状态默认按以下口径理解：

- `working`：新观察，证据还弱
- `active`：当前有效
- `stale`：可能过期，需要复核
- `superseded`：已被新结论替代，但保留历史
- `archived`：不再活跃维护

什么时候应主动把页面从 `active` 降级：

- 长时间未确认
- 新证据冲突
- 原结论只依赖单一弱来源
- 行业状态已经明显变化

## 七、核心工作流

### 7.1 Ingest

当新 source 进入时，默认流程：

1. 读取 source
2. 提炼关键信息
3. 更新相关 wiki / research 页面
4. 如果出现新实体或新框架，再新建页
5. 需要时更新 `Index.md`
6. 追加 `Log.md`

原则：

- source 是事实层
- wiki 是综合层
- 不要把原始资料直接复制成 wiki

### 7.2 Query

回答问题时，默认流程：

1. 先看 map / MOC / 目录
2. 再用文本搜索定位相关页面
3. 读相关页后综合回答
4. 判断这次回答是否值得回写

满足任一条件时，建议回写：

- 形成了新判断
- 补了明显空白
- 形成了可复用框架
- 纠正了旧结论

### 7.3 Lint

定期做 wiki health check：

- 孤儿页
- 断链
- 过时页
- 重复页
- 关键概念缺页
- map 缺入口
- 该 stale / superseded 但还没处理的页面

执行入口：

- [[30_Operations/Weekly/Wiki_Lint_Checklist]]

## 八、Index 与 Log

### Index

- `00_System/Index.md` 是内容目录
- 供人类快速浏览，也供 LLM 作为高层入口
- 但它不是唯一检索方式

### Log

- `00_System/Log.md` 是时间线
- 用来记录 ingest、结构调整、规则更新、批量整理
- 涉及 durable 变更时应写 log

## 九、检索规则

随着页数增长，不要只靠 `Index.md`。

默认顺序：

1. 目录结构
2. map / MOC
3. `rg` 搜索中文、英文、缩写、别名
4. 再进入具体页面

这套 repo 当前采用：

- 目录导航
- 地图页导航
- 文本搜索

而不是依赖独立 RAG 基础设施。

## 十、typed relationship 规则

尽量不要只写“相关页面”。

如果关系重要，优先写清：

- `uses`
- `depends_on`
- `competes_with`
- `supersedes`
- `enabled_by`
- `deployed_in`
- `benchmark_for`
- `upstream_of`

当前 repo 里的落地方式：

- frontmatter 数组
- 表格列
- map / thesis 中的显式关系句

## 十一、冲突与 supersession

发现冲突时，不要只写“待确认”。

至少做四件事：

1. 标明冲突点
2. 比较来源新旧
3. 比较来源权威性与支持数量
4. 给出当前更可信的暂定判断

如果新结论已经明显替代旧结论：

- 更新原页
- 或者显式标成 `superseded`

## 十二、crystallization 规则

聊天、调研、分析、debug 结果都可以视作 source。

当一次探索完成后，优先判断它是否应沉淀为：

- 更新旧页
- thesis
- comparison
- map
- checklist
- output 素材

原则：

- 过程不是资产
- digest 才是资产

## 十三、输出规则

wiki 是知识中间层，不是唯一输出层。

根据问题不同，结果可以推进为：

- markdown page
- comparison table
- memo
- briefing
- slide outline

但默认原则是：

- 先回写 wiki
- 再决定是否推进到 `40_Outputs/`

## 十四、治理与安全最小规则

进入 wiki 前要过滤：

- API keys
- tokens
- passwords
- private 内容
- 不应长期保留的 PII

涉及结构变更、规则变更、批量整理、重要新增主题时，必须写：

- `00_System/Log.md`

## 十五、操作原则

- 先更新已有结构，再新建新结构
- 先做 durable knowledge，再做 presentation layer
- 先修断链和重复页，再追求高级治理
- 规则尽量轻量、可执行、可持续
- 主规则只有这一份，不再维护平行 schema
