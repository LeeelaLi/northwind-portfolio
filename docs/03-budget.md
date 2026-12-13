# 预算与成本控制

## 1. 预算设置
- 订阅类型：【免费试用 / 按需付费 / 其他】
- 月度预算：£【X】
- 告警：实际花费 50%、80%、100%，预测花费 100%
- 通知邮箱：专用邮箱

![预算告警](img/budget-alerts.png)

> 预算告警只通知，不会自动停止资源。因此必须配合下面的控制规则。

## 2. 预计资源与成本
价格用 Azure Pricing Calculator 估算，区域 UK South，以估算当日官方报价为准。

| 资源 | 规格 | 计划运行时长 | 预估成本 | 备注 |
|---|---|---|---|---|
| Linux VM × 2 | 小规格 B 系列 | 练习时开启，每周约【X】小时 | £【】 | 不用就 deallocate |
| 托管磁盘 | Standard SSD | 持续存在 | £【】 | 销毁时一并删除 |
| PostgreSQL Flexible Server | 最低规格（Burstable） | 仅在项目二、三练习时 | £【】 | 可停止，但有自动重启上限 |
| Load Balancer | Standard | 练习时 | £【】 | |
| 公网 IP | Standard | 练习时 | £【】 | 悬空 IP 也会计费 |
| Log Analytics | 按量 | 持续 | £【】 | 设每日上限 |
| Recovery Services Vault | 备份存储 | 持续 | £【】 | |
| Key Vault | Standard | 持续 | £【】 | 费用很低 |
| ACR + AKS（项目四） | Basic + 最小节点 | 仅演示 | £【】 | 用完立即销毁 |
| **月度合计（估算）** | | | **£【】** | 须低于预算上限 |

## 3. 成本控制规则
1. 先建预算，再建资源
2. 每次练习结束执行 `terraform destroy`（按 workload → network → foundation 顺序）
3. Log Analytics 设置每日数据上限
4. 开发环境 VM 用完 deallocate（项目三用脚本定时关停）
5. 禁止使用 Azure Firewall、Bastion、ExpressRoute
6. 每周五检查 Cost Analysis 和孤立资源（磁盘、公网 IP、快照），记录在下表
7. 销毁后确认资源组已删除

## 4. 实际花费记录
| 日期 | 阶段 | 本周花费 | 累计 | 主要来源 | 采取的措施 |
|---|---|---|---|---|---|
| | 阶段 0 | £0 | £0 | | |

## 5. 成本相关的设计取舍
- 不使用 Firewall 和 Bastion：见 ADR-0003
- 数据库使用最低规格：满足 50 人规模，性能测试时短时升配
- 生产环境两台 VM 只做演练，不长期运行
