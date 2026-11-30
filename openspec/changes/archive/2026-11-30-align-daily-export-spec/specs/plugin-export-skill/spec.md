# Spec Delta

## ADDED Requirements

### Requirement: 默认只导日常预算
用户未明确指定其他预算或全量时,Agent SHALL 只导出预算为「日常」的交易。Agent SHALL 用 `list_budgets(ledger_id)` 按名称确定该账本的日常预算 id,通过 `search_transactions` 的 `budget_id` 筛选,SHALL NOT 硬编码预算 id 或将其他预算及未分配预算的交易混入文件。用户明确指定其他预算或全量时,Agent SHALL 按其要求导出,并说明本次采用的预算范围。

#### Scenario: 时间范围内存在多个预算
- **WHEN** 用户只指定导出时间范围,其中含日常、固定、专项、突发、转账或未分配预算的交易
- **THEN** agent 按名称查到日常预算 id,只取回并导出日常预算下符合收支范围的交易,交付时说明其他预算未导出

#### Scenario: 用户明确要求其他预算或全量
- **WHEN** 用户明确要求本次导出固定预算、专项预算或全部预算
- **THEN** agent 按用户指定的预算范围取数、对账和导出,不继续套用默认日常筛选,并在交付时说明范围

#### Scenario: 账本没有日常预算
- **WHEN** 用户未指定其他预算范围,但 `list_budgets` 没有返回名称为「日常」的预算
- **THEN** agent 说明无法应用默认范围并向用户确认导出哪个预算,不猜测预算 id 或自动改为导出全量

## MODIFIED Requirements

### Requirement: 导出是只读操作
导出 SHALL 只使用读类工具(`search_transactions`、`get_financial_summary`、`list_categories`、`list_sources`、`list_budgets`、`list_ledgers`、`open_transaction_timeline`)读取既有交易及汇总,SHALL NOT 新增、修改或删除 tally 中的任何交易、分类、来源或预算。

#### Scenario: 导出过程中发现分类需要调整
- **WHEN** agent 认为某笔交易的分类名不适配目标服务,导出时会更容易导入
- **THEN** agent 不修改该交易,按 skill 规定的映射原样导出,并在回复里说明差异

### Requirement: 导出前划定范围并取回全量
Agent SHALL 在导出前把用户给出的范围换算成明确的时间窗口(相对表达用 shell `date` 计算,不心算),确定默认日常或用户明确指定的预算范围,SHALL 用 `next_cursor` 翻页直到取全该范围内的所有交易,SHALL NOT 只导出第一页。翻页 SHALL 保持账本、时间、预算等筛选条件与排序方向一致。存在多个账本且用户未指明时,Agent SHALL 先用 `list_ledgers` 让用户选择。

#### Scenario: 用户要某个月的账单
- **WHEN** 用户说"导出十月的账",未另行指定预算
- **THEN** agent 以 10-01 00:00:00 到 10-31 23:59:59 为时间范围,筛选日常预算并翻页取全交易,从完整清单记录笔数,用相同预算和时间范围的汇总记录支出合计

#### Scenario: 结果超过一页
- **WHEN** `search_transactions` 返回的 `next_cursor` 不为空
- **THEN** agent 用该游标和不变的筛选条件、排序方向继续翻页,直到没有更多结果,不把第一页当作全量

### Requirement: 交付前对账
交付前 Agent SHALL 核对 CSV 数据行数等于相同账本、时间和预算范围的完整分页清单中待导出交易的笔数,排除不导出的收入;金额合计 SHALL 按币种与相同账本、时间和预算范围的 `get_financial_summary` 支出合计一致。`get_financial_summary` 不提供笔数,Agent SHALL NOT 从该工具获取或臆造笔数,也 SHALL NOT 用未筛选预算的时间线摘要对账日常文件。不一致时 SHALL NOT 交付,先查原因。交付说明 SHALL 包含笔数、合计、实际预算范围、被排除的笔、以及日期提前一天这一提示。

#### Scenario: 行数与摘要不符
- **WHEN** 生成的 CSV 数据行数与完整分页清单计算出的待导出交易笔数摘要不一致
- **THEN** agent 不交付文件,先定位是分页没取全、分类映射丢行还是过滤条件写错,修好并重新对账

#### Scenario: 时间范围内混有非日常支出
- **WHEN** 本次只导出日常预算,同一时间范围还存在固定或专项等其他预算支出
- **THEN** agent 从日常预算完整分页清单计算导出笔数,用相同 `budget_id` 与时间范围的 `get_financial_summary` 核对支出合计,不把其他预算的笔数或金额计入对账基准

#### Scenario: 金额与同范围汇总不符
- **WHEN** CSV 某币种的支出合计与相同账本、时间和预算范围的汇总支出不一致
- **THEN** agent 不交付文件,先检查查询范围、预算筛选与金额取值,修好并重新对账
