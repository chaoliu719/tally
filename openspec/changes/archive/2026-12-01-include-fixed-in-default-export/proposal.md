# Proposal

## Why

用户将默认导出范围从仅日常改为日常与固定。skill、主规格和金额核对必须采用同一范围,同时继续遵从“仅固定”等明确指令。

## What Changes

- 默认按名称选择日常与固定两个预算,分别完整分页查询、按时间合并。
- 对两个预算分别汇总并按币种合计核对;用户指定单一预算时只查询、核对该预算。
- 同步仓库及安装的 export skill,保留既有 CSV 列、一级分类、备注和日期规则。

## Capabilities

### New Capabilities

无。

### Modified Capabilities

- `plugin-export-skill`: 默认预算范围改为日常与固定,同步取数和对账要求。

## Impact

修改 `plugin/skills/export/SKILL.md` 和相应主规格,同步两个已安装副本。服务端与工具协议保持现状;提交后按用户明确要求单独导出 2026 年 11 月固定支出。
