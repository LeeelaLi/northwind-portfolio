# 命名与标签规范

## 1. 基本约定
- 区域：UK South，缩写 `uks`
- 全部小写，用连字符分隔（存储账户例外，见下）
- 格式：`<类型>-<工作负载>-<环境>-<区域>-<序号>`
- 环境取值：`dev`、`prod`
- 缩写参考微软 Cloud Adoption Framework，具体缩写以官方当前文档为准

## 2. 资源命名
| 资源 | 缩写 | 示例 | 限制 |
|---|---|---|---|
| 资源组 | rg | rg-orders-dev-uks-001 | |
| 虚拟网络 | vnet | vnet-orders-dev-uks-001 | |
| 子网 | snet | snet-web-dev-uks-001 | |
| NSG | nsg | nsg-web-dev-uks-001 | |
| 虚拟机 | vm | vm-orders-web01-dev | Linux 主机名 ≤ 64 字符 |
| 负载均衡器 | lb | lb-orders-dev-uks-001 | |
| 公网 IP | pip | pip-orders-lb-dev-uks-001 | |
| Key Vault | kv | kv-orders-dev-a1b2 | 3–24 字符，全局唯一，加随机后缀 |
| 存储账户 | st | stordersdevuks001 | 3–24 位，仅小写字母和数字，全局唯一 |
| PostgreSQL | psql | psql-orders-dev-uks-001 | 全局唯一 |
| Log Analytics | log | log-orders-dev-uks-001 | |
| Recovery Services Vault | rsv | rsv-orders-dev-uks-001 | |
| 托管标识 | id | id-orders-app-dev-uks-001 | |
| 容器注册表 | cr | crordersdevuks001 | 仅字母数字，全局唯一 |
| AKS | aks | aks-orders-dev-uks-001 | |

Terraform 中用 `random_string` 生成全局唯一资源的后缀，不要手写。

## 3. 标签规范
| 标签 | 必填 | 说明 | 示例 |
|---|---|---|---|
| app | 是 | 所属应用 | orders |
| env | 是 | 环境 | dev / prod |
| owner | 是 | 负责人 | LeeelaLi |
| cost-center | 是 | 成本归属 | it-ops |
| managed-by | 是 | 管理方式 | terraform |

## 4. 执行方式
- Terraform：在 provider 层设置 `default_tags` 或在各模块统一传入 `tags`
- Azure Policy（项目二）：缺少上述标签的资源组和资源将被拒绝创建
- 合规脚本（项目三）：每日检查缺标签资源并出报告

## 5. GitHub 命名
- 分支：`feat/`、`fix/`、`docs/`、`ci/`、`chore/` + 短横线描述
- 提交：`feat:`、`fix:`、`docs:`、`ci:`、`chore:` 前缀
- Issue 标签：`task`、`change`、`incident`
