# ADR-0002：数据库使用 PostgreSQL Flexible Server 而不是 VM 自建

- 状态：已采纳
- 日期：YYYY-MM-DD

## 背景
orders-app 使用 PostgreSQL。迁移后需要决定数据库的运行方式。目标 RPO 4 小时、RTO 1 小时，单人维护。

## 备选方案
1. **VM 自建 PostgreSQL**：成本可控、完全自主，与项目一一致。缺点：备份、补丁、高可用都要自己运维，增加单人负担。
2. **PostgreSQL Flexible Server**：托管备份与时间点恢复、自动补丁、可选高可用，运维负担低。缺点：成本高于自建，部分配置受限。
3. **Azure SQL / 其他引擎**：需要改应用，超出迁移范围。

## 决策
选择 Flexible Server（最低规格）。迁移的价值之一就是把数据库运维交给平台，且更贴近企业实际做法。

## 影响
- 项目一在 VM 上自建 PostgreSQL 作为"现状"，项目二迁移到托管服务，迁移工作包含 dump/restore
- 需要在预算文档中评估成本，演练结束后销毁或停止
- 若成本超出预算上限，退回 VM 自建并更新本 ADR
