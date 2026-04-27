# 设计文档

## 1. 系统架构

系统采用三层管道架构，遵循“解析 → 计算 → 渲染”的流程，与具体数据格式解耦。

Markdown 文件
│
▼
┌─────────────┐
│ Parser │ 解析 Markdown，输出 WorkEntry[] 等原始数据
└─────────────┘
│
▼
┌─────────────┐
│ Core │ 纯计算引擎，输入 WorkEntry[]，输出各级 Summary 对象
└─────────────┘
│
▼
┌─────────────┐
│ Writer │ 将 Summary 对象写回 Markdown 的 SCRIPT 区域
└─────────────┘
│
▼
更新后的 Markdown 文件

**关键设计原则**：

- Parser 和 Writer 是唯一与 Markdown 交互的模块。
- Core 完全无副作用，不依赖文件系统，便于测试。
- 未来若更换数据源（如直接读取 ONES API），只需重写 Parser；若更换输出（如生成网页），只需重写 Writer。

## 2. 核心数据结构

所有数据结构使用 TypeScript 类型定义（见 `src/types.ts`），这里用简化的形式描述。

### 2.1 WorkEntry（日工作条目）

每日记录列表中的一条，是最小数据单元。

| 字段           | 类型                                                       | 说明                                   |
| -------------- | ---------------------------------------------------------- | -------------------------------------- |
| date           | string                                                     | 工作日期，ISO 格式 `YYYY-MM-DD`        |
| type           | `'需求' \| '缺陷' \| '重构' \| '会议' \| '协助' \| '日常'` | 任务类型                               |
| taskId         | string \| null                                             | 任务 ID（如 ONES 单号），没有则为 null |
| title          | string                                                     | 简短标题                               |
| url            | string \| null                                             | 任务链接                               |
| estimatedHours | number \| null                                             | 预估工时（小时），null 表示计划外      |
| actualHours    | number \| null                                             | 登记工时（小时），null 表示未记录      |
| isDone         | boolean                                                    | 是否已完成（复选框 `[x]`）             |
| notes          | string                                                     | 备注文本                               |

**派生属性**：
- `status`: 由 `isDone` 和 `actualHours` 推导：已完成 / 进行中 / 未开始。
- `isPlanned`: `estimatedHours !== null`。
- `deviation`: 当两个工时都存在时，`(actual - estimated) / estimated * 100`。

### 2.2 DaySummary（日总结）

| 字段                  | 说明                                               |
| --------------------- | -------------------------------------------------- |
| date                  | 日期                                               |
| entries               | 当天所有 WorkEntry                                 |
| typeStats             | 按类型分桶统计：完成数、进行中数、未开始数、总工时 |
| totalActualHours      | 当日总登记工时                                     |
| plannedCompletionRate | 计划任务完成比例（有预估工时任务的完成率）         |
| unplannedRatio        | 计划外工时 / 总工时                                |
| highCostTasks         | 实际工时 > 2h 的任务                               |
| unfinishedTasks       | 未完成的任务列表                                   |

### 2.3 WeekSummary（周总结）

继承日聚合的统计，另含：
- `weekRange`: 周起止日期
- `taskDetails`: 按 `taskId` 合并后的任务列表（用于生成周任务详情表）
- `weeklyCompletionRate`: 周计划完成率
- `weeklyDeviation`: 周工时偏差
- `risks`: 从人工区块提取的风险列表
- `achievements`: 从人工区块提取的成就列表
- `carryOver`: 遗留任务（未完成且需要转入下周）

### 2.4 MonthSummary（月总结）

- `monthlyGoalCompletionRate`: 月目标完成率
- `weeklyTrends`: 周趋势数组
- `risks`, `achievements`: 汇总的月度风险与成就

## 3. 模块设计

### 3.1 Parser（解析器）

职责：读取 Markdown 文本，输出：
- 元信息（YAML front matter）
- 按周、日分组的原始条目列表
- 人工填写的周级信息（问题与风险、成就）
- 人工填写的月目标勾选状态

实现策略：
- 使用 `remark-parse` 解析 Markdown 为 AST。
- 遍历 AST，识别层级：`## 月记录` → `### 第X周` → `#### 日记录` → `##### YYYY-MM-DD` → `###### 日记录` 下的列表。
- 解析列表项，提取复选框状态、类型标记、ID、标题，再解析缩进子列表的键值对字段。
- 容错：字段名大小写、中英文兼容（`工时`、`预估工时`、`登记工时`），数值格式容错（整数/小数+h）。

### 3.2 Core（计算引擎）

纯函数集合，核心接口：
```typescript
function computeDaySummary(entries: WorkEntry[]): DaySummary;
function computeWeekSummary(entries: WorkEntry[], weekRange: string, ...): WeekSummary;
function computeMonthSummary(weeks: WeekSummary[], monthGoals: Goal[]): MonthSummary;
```

计算规则：

- 计划完成率：有预估工时的条目中，`isDone` 为 true 的比例。
- 偏差：`(actual - estimated) / estimated`，仅当两者都有值时计算。
- 任务合并（周/月）：以 `taskId` 为主键，无 ID 则以 `type+title` 弱去重；合并时累加实际工时，预估工时取首次出现值或最大值（可配置）。

### 3.3 Writer（渲染器）

职责：接收 Summary 对象，生成 Markdown 字符串，替换原有 SCRIPT 区块。

实现策略：

- 通过正则或 AST 定位 `<!-- SCRIPT:START -->...<!-- SCRIPT:END -->`。
- 使用模板字符串构建表格和关注项。
- 只替换对应区块的内容，保持其他部分完全不变。

### 3.4 Writer（渲染器）
**使用模板驱动，与展示格式彻底解耦。**

- 模板文件存放于 `src/templates/` 目录，使用 Handlebars 语法。
- 每种总结（日、周、月）对应一个 `.template.md` 文件。
- Writer 接受 Summary JSON 和原始 Markdown 文本，渲染模板后，替换对应 `<!-- SCRIPT:START/END -->` 区块。

**设计理由**：
- 数据此时完全结构化、无异常，模板仅做填充和循环，稳定高效。
- 用户可以独立修改模板来定制输出，无需改动脚本核心。
- 未来可轻松生成 HTML、邮件等其他格式。

### 3.5 CLI 入口
提供全局命令 `worklog`，支持 `update` 子命令：

```bash
worklog update <markdown_file> [--today | --week | --all]
```

- `--today`：仅刷新当前（或最近）日期的日总结。
- `--week`：刷新当前日所属周的周总结。
- `--all`：刷新全部日总结、周总结、月总结（默认行为）。

该命令被设计为可直接在 Typora 的「自定义运行命令」中调用，实现一键刷新。如

```txt
/usr/local/bin/worklog update "${currentFile}" --all
```

## 4. 文件组织

```txt
worklog/
├── README.md
├── docs/
│   ├── requirements.md
│   ├── design.md
│   └── markdown-spec.md
├── src/
│   ├── templates/
│   │   ├── day-summary.template.md
│   │   ├── week-summary.template.md
│   │   └── month-summary.template.md
│   ├── types.ts
│   ├── parser.ts
│   ├── core.ts
│   ├── writer.ts
│   ├── cli.ts
│   └── utils.ts
├── package.json
└── tsconfig.json
```

## 5. 未来扩展点

- **数据源替换**：实现 `NotionParser`、`OnesAPIParser` 等。
- **输出多样化**：实现 `HTMLWriter`、`EmailWriter`。
- **GUI 看板**：基于 Core 搭建简单的 Web 仪表盘。
- **自动 Git 提交**：在生成总结后自动 commit，形成完整的时间胶囊。
- **Reader 模板化**：当前 Reader 使用专用代码解析 Markdown；未来若需要支持多种格式可引入提取规则配置，暂不实现。

