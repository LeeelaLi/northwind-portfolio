# ADR-0004：Terraform 状态分层管理

- 状态：已采纳
- 日期：2026-12-【】

## 背景
单一 state 会让一次错误的变更影响全部资源，plan 变慢，也无法体现平台团队与应用团队的职责划分。

## 备选方案
1. **单一 state**：简单。缺点：爆炸半径大，销毁时无法保留共享部分。
2. **按环境拆分**：dev 与 prod 分开，但每个 state 内部依然很大。
3. **按层拆分（foundation / network / workload）**：缩小影响范围，层间通过 outputs 或 data source 衔接。缺点：需要管理依赖顺序，目录和流水线更复杂。

## 决策
采用方案 3：`foundation`（治理与共享服务）→ `network` → `workload`（应用与数据）。每层独立 state，存放在同一远程后端的不同 key。

## 影响
- apply 顺序：foundation → network → workload；destroy 反向
- 流水线使用 matrix 处理多层 plan
- 层间引用使用 `terraform_remote_state` 或 data source，并在 README 说明
