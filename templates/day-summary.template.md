###### 日总结
<!-- SCRIPT:START -->

| 今日概览 | 需求               | 缺陷               | 会议               | 协助               | 日常               | 总工时                |
| -------- | ------------------ | ------------------ | ------------------ | ------------------ | ------------------ | --------------------- |
|          | {{typeStats.需求}} | {{typeStats.缺陷}} | {{typeStats.会议}} | {{typeStats.协助}} | {{typeStats.日常}} | {{totalActualHours}}h |

| 状态              | 类型     | 任务                       | 登记工时         | 预估工时            | 预估偏差      | 计划          |
| ----------------- | -------- | -------------------------- | ---------------- | ------------------- | ------------- | ------------- |
| {{#each entries}} |          |                            |                  |                     |               |               |
| {{statusIcon}}    | {{type}} | [{{shortTitle}}])({{url}}) | {{actualHours}}h | {{estimatedHours}}h | {{deviation}} | {{isPlanned}} |
| {{/each}}         |          |                            |                  |                     |               |               |

📊 计划完成 {{plannedCompletionRate}}% | 计划外占比 {{unplannedRatio}}%  
⏱️ {{#each typeDistribution}}{{type}} {{hours}}h（{{percentage}}%）· {{/each}}  
🔶 耗时 >2h：{{#each highCostTasks}}{{shortTitle}}（{{actualHours}}h） {{/each}}  
⚠️ 未完成：{{#each unfinishedTasks}}{{shortTitle}}（已用{{actualHours}}h） {{/each}}

<!-- SCRIPT:END -->