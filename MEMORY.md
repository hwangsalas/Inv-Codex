# Inv-Codex 项目记忆

## 项目概述

德勤中国区电脑库存与租赁混合管理预测系统。在 20,000 名员工统一使用联想笔记本的背景下，另有 2,000 台联想旧库存，未来转向不同人群使用不同终端（Win Laptop / Desktop / MacNeo / VDI）的租赁模式。

## 当前状态

- 设计方案已定型，记录在 `DESIGN.md`。
- 已创建 GitHub 仓库：`https://github.com/hwangsalas/Inv-Codex`
- 本地已克隆到 `C:\Work\03.ITS\inv-codex`
- 已初始化 `AGENT.md`、`MEMORY.md`、`README.md`

## 已做决定

1. 系统管理粒度到每个员工。
2. 组织架构：ECS 3 层（BU → Offering Portfolio → Offering），ICS 2 层（EA → 部门）。
3. 4 个 ECS BU：TT（Technology & Transformation）、SRT（Strategy, Risk and Transaction）、AA（Audit and Assurance）、TAX（Tax）。
4. 终端类型：Win Laptop、Desktop、MacNeo、VDI。
5. 优先消耗旧联想库存，按需租赁。
6. 强制使用目标策略职级：合伙人、总监、高级经理。
7. 两种 Swap 机制：
   - Swap A：新员工入职时，若库存富余则先分配旧联想，标记待切换。
   - Swap B：库存告急时，让当前使用旧联想但目标策略非联想的人群切换为新租赁，释放旧联想。
8. 库存压力指数重定义：数值越大压力越大。
9. 月度滚动预测，红黄绿 Alert。
10. 交互原型采用 HTML + Tailwind CSS。
11. 所有关键参数可配置。

## 待解决问题

- [ ] 提供 ECS 各 BU 下的 Offering Portfolio / Offering 完整映射
- [ ] 提供 ICS EA 部门列表
- [ ] 提供每个 Offering / EA 部门的目标电脑策略
- [ ] 提供员工台账样例
- [ ] 提供当前 2,000 台库存信息
- [ ] 提供故障率曲线指导参数
- [ ] 提供租赁价格（Win Laptop / Desktop / MacNeo / VDI）
- [ ] 提供未来 12 个月入职/离职预测样例

## 下一步计划

1. 创建输入数据模板。
2. 实现 HTML 可交互原型。
3. 用模拟数据跑通月度滚动预测。
4. 验证输出与 Alert 逻辑。

## 会话记录

### 2026-06-29

- 项目初始化，连接 GitHub，创建 `AGENT.md` / `MEMORY.md` / `README.md`。

### 2026-07-01

- 明确业务场景：德勤电脑库存与租赁混合管理。
- 确定 ECS 4 个 BU：TT、SRT、AA、TAX。
- 确定 ICS EA 部门结构。
- 确定优先消耗旧库存、按需租赁的核心策略。
- 确定两种 Swap 机制（Swap A / Swap B）。
- 确定月度滚动预测 + 红黄绿 Alert 的交互模式。
- 确定 HTML + Tailwind CSS 原型方案。

## 相关文件

- `DESIGN.md`：完整设计文档
- `AGENT.md`：Agent 角色定义
- `README.md`：项目总览
