# Source Ingest Workflow

## 步骤

1. 将原始资料放入 `02_Sources/`
2. 基于 `00_System/Templates/Ingest_Record_Template.md` 创建 ingest 记录，并存放到 `30_Operations/Source_Ingests/Records/YYYY-MM-DD_<source-slug>.md`
3. 更新相关 wiki / research 页面
4. 仅在新增 durable page、category 或 registry page 时更新 `00_System/Index.md`
5. 在 `00_System/Log.md` 追加一条记录

## 记录规范

- `source-slug` 使用简短、稳定的 lowercase kebab-case 标识
- 默认文件名为 `YYYY-MM-DD_<source-slug>.md`
- 同一天同一 `source-slug` 需要二次 ingest 时，追加顺序后缀，如 `YYYY-MM-DD_<source-slug>_02.md`

## 每次 ingest 的最低产出

- 1 个 source summary
- 3 到 8 个页面更新
- 1 个新增判断或待验证问题
