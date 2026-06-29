# Inv-Codex 项目记忆

## 项目概述

构建一个智能库存预测 Agent / 系统，支持需求预测、库存模拟与补货策略评估。

## 当前状态

- 已创建 GitHub 仓库：`https://github.com/hwangsalas/Inv-Codex`
- 本地已克隆到 `C:\Work\03.ITS\inv-codex`
- 仓库初始仅包含 `README.md`
- 已修正 `README.md` 编码问题
- 已初始化 `Agent.md` 与 `memory.md`

## 已做决定

1. 使用 **Python + pandas + numpy + matplotlib** 作为核心技术栈。
2. 项目初期以命令行脚本形式运行，不引入复杂前端或数据库。
3. 支持三种预测方法：简单移动平均（SMA）、指数移动平均（EMA）、按星期几分组（Seasonal）。
4. 模拟要素包括：当前库存、再订货点、订货量、安全库存、提前期、缺货。
5. 输出格式：CSV 明细表、JSON 指标、PNG 趋势图。

## 待解决问题

- [ ] 是否接入真实历史数据，还是先用模拟数据验证逻辑？
- [ ] 预测方法是否需要更高级（如 Prophet、ARIMA、机器学习）？
- [ ] 是否需要 Web 界面（如 Streamlit / Gradio）？
- [ ] 是否需要持久化数据库或仅文件输出？

## 下一步计划

1. 实现基础版库存模拟预测脚本。
2. 运行脚本并验证输出结果。
3. 根据验证结果调整默认参数与预测方法。
4. 补充使用说明与示例数据。

## 会话记录

### 2026-06-29

- 用户提出想要一个简单库存模拟预测程序。
- 讨论了技术方案，决定使用 Python。
- 连接了 GitHub 仓库。
- 初始化 `Agent.md`、`memory.md`，并修正 `README.md` 编码。
- 已初始化 `Agent.md` 与 `memory.md`
- 初始化 `AGENT.md`、`MEMORY.md`，并修正 `README.md` 编码。
