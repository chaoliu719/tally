# Tasks

## 1. 核对已有实现

- [x] 1.1 核对 export skill 按名称查日常预算、默认筛选日常及允许用户显式指定其他预算;已检查 `plugin/skills/export/SKILL.md` 与提交 `c7e342c`。
- [x] 1.2 核对完整分页计数与同预算汇总对账;已检查提交 `387f99e`,并核对本次实际导出的 21 笔日常支出合计 472.00 元,与筛选清单、汇总一致。

## 2. 补录规格

- [x] 2.1 在 `plugin-export-skill` delta 中新增默认日常预算场景,更新只读工具、范围取全与交付前对账要求;已对照现有 skill 和工具参数检查。
- [x] 2.2 运行 `openspec validate align-daily-export-spec --strict`,确认补录 change 无规格校验错误。

## Workflow follow-up

- 将 delta 同步至主规格,保留不受本次修改影响的要求与场景。
- 完整性与任务状态检查通过后归档,再校验主规格并提交推送。
