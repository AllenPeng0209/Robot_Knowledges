# Wiki Lint Checklist

## 结构检查

- [ ] 是否有孤儿页面
- [ ] 是否有 broken wikilink
- [ ] 是否有目录存在但没有内容
- [ ] 是否有地图页缺少关键链接
- [ ] 是否有同一主题被拆成多个重复页

## 生命周期检查

- [ ] 是否有高时效页面长期未更新
- [ ] 是否有页面应该从 `active` 改为 `stale`
- [ ] 是否有页面已经被新结论替代但未标 `superseded`
- [ ] 是否有需要补 `last_confirmed / source_count` 的高变化页面

## 内容检查

- [ ] 是否有只有定义没有判断的空心页
- [ ] 是否有明显过时结论
- [ ] 是否有被多次提及但未独立成页的关键概念
- [ ] 是否有关键争议尚未显式写出
- [ ] 是否有低质量 summary 无法独立成立

## 关系与图谱检查

- [ ] 是否缺少关键 typed relationship
- [ ] 是否有应该进入 map / thesis 的新实体
- [ ] 是否有页面只写“相关”但没写清关系
- [ ] 是否有高频对象缺少双向链接

## 研究检查

- [ ] 是否需要补 source
- [ ] 是否有值得回写为 thesis / comparison / deep dive 的新问题
- [ ] 是否有内容值得推进到 `40_Outputs/`
- [ ] 是否有旧判断需要因新 source 做 supersession

## 自动化与运维检查

- [ ] 本周新增是否都进入 `Daily`
- [ ] 重要结构调整是否都写入 `Log.md`
- [ ] 是否有问答结果应该 crystallize 为 durable page
- [ ] 是否有应做 monthly consolidation 但还停留在零散页里的内容

## 治理与安全检查

- [ ] 是否误写入敏感信息、token、密码或不应保留的 PII
- [ ] 是否有 bulk rename / bulk move 没留下日志
- [ ] 是否有 source 与 wiki 结论之间缺少可追溯链路
