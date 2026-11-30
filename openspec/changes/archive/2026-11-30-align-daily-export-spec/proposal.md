# Proposal

## Why

导出 skill 已实现默认只导日常预算,但主规格仍按时间范围全量取数并用未筛选预算的时间线对账,两者不一致。本次补录已完成的规则变更,让 OpenSpec 与现有实践保持一致。

## What Changes

- 明确默认只导日常预算,通过预算名称查询 id 后筛选;用户明确要求其他预算或全量时遵从其范围。
- 明确完整分页清单提供笔数,相同账本、时间范围和预算的 `get_financial_summary` 提供支出合计;汇总工具不提供笔数。
- 将 `get_financial_summary` 纳入导出可使用的只读工具,并保持既有 CSV 格式与账本只读边界。
- 补录现有 skill 和已完成导出的核对结果,同步主规格后归档。

## Capabilities

### New Capabilities

无。

### Modified Capabilities

- `plugin-export-skill`: 补齐默认预算范围、分页计数与同预算金额对账规则。

## Impact

影响 `openspec/specs/plugin-export-skill/spec.md` 及本 change 的规划记录。`plugin/skills/export/SKILL.md` 已具备对应规则,本次无需修改服务端、工具协议、数据库或导出文件。
