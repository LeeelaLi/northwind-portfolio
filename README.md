# northwind-profolio
# Northwind：订单系统上云与平台运维作品集

> 一个模拟企业场景的云基础设施运维作品集：把订单系统从机房迁移到 Azure，并建立可重复、可观测、可审计的运维体系。

## 场景
Northwind 是一家虚构的 50 人公司，内部订单系统 orders-app 运行在一台手工配置的机房服务器上。我以平台运维工程师的身份完成：标准化旧环境 → 设计并建设 Azure 平台 → 迁移与演练 → 建立运营体系 → 评估容器化。

详细需求见 [需求与 SLO](docs/01-requirements.md)。

## 项目路线
| 阶段 | 内容 | 状态 | 代码与文档 |
|---|---|---|---|
| 0 | 需求、规范、预算、决策记录 | 进行中 | 本仓库 |
| 1 | Linux 基线、Ansible、故障演练、迁移评估 | 未开始 | [northwind-platform](https://github.com/你的用户名/northwind-platform) |
| 2 | Azure 平台建设、高可用、备份、迁移与回滚 | 未开始 | 同上 |
| 3 | CI/CD、漂移检测、监控告警、SLO、事故复盘 | 未开始 | 同上 |
| 4 | 容器化与 AKS 评估（可选） | 未开始 | 同上 |

## 架构
| 现状 | 目标 |
|---|---|
| ![current](diagrams/current-state.png) | ![target](diagrams/target-state.png) |

## 技术栈
Azure（VNet、VM、Load Balancer、PostgreSQL Flexible Server、Key Vault、Backup、Update Manager、Policy、Monitor）· Terraform · Ansible · GitHub Actions（OIDC）· Python · Bash/PowerShell · KQL · Docker/AKS（可选）

## 关键成果（随项目回填）
详见 [实测结果汇总](docs/04-results.md)。

## 文档索引
- [需求与 SLO](docs/01-requirements.md)
- [命名与标签规范](docs/02-naming-and-tagging.md)
- [预算与成本控制](docs/03-budget.md)
- [实测结果](docs/04-results.md)
- [边界说明](docs/05-scope-and-limitations.md)
- 架构决策记录：[ADR 目录](docs/adr/)

## 工作方式
所有变更通过 Issue → PR → 合并 完成，见主仓库的 CONTRIBUTING.md。

## 边界
未覆盖混合网络、混合身份、多订阅治理等内容，原因与设计思路见 [边界说明](docs/05-scope-and-limitations.md)。
