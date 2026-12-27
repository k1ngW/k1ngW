# 吴宜伟 / k1ngW

中南财经政法大学 · 统计与数学学院 · 数据科学与大数据技术（2023 级 / 2027 届）

**方向：数据分析 · 风控建模 · 数据开发**

---

## 我能做什么

| | |
|---|---|
| **建模** | 分类/生存分析/排序；sklearn · LightGBM · XGBoost；分组 CV 与泄漏排查 |
| **数据** | pandas / SQL；特征工程、不平衡与分组结构、误差分析（混淆矩阵 → 攻击点） |
| **工程** | Python 包结构、pytest 自测、GitHub Actions；Kaggle kernel 管线与自动追踪 |
| **语言** | Python（主力）、R、SQL |

## 代表项目

| 项目 | 一句话 | 结果 |
|---|---|---|
| [name-that-llm 基线 + 迭代拆解](https://github.com/k1ngW/ntl-own-baseline) | 零依赖基线量出「换证据源」的收益空间（0.30→0.73），并把公开区 29 步方案拆到常量级 | 自建 **0.2993**；复现 **0.775**（top 7.0%，11638 队） |
| [Kaggle 工程笔记（经验库）](https://github.com/k1ngW/kaggle-engineering-notes) | 0.30→0.775 思路演进、V16 前沿源码解构、9 条教训/4 个复盘/3 个流程 | 52 模块源码地图 · 可校验知识库 |
| [量子电路编译](https://github.com/k1ngW/kaoyan-kaggle-projects/tree/master/kaggle_series/qcc_quantum) | 官方 verifier 下按子任务择优合并两版公开方案 | **33.96825**（top 7.9%，5729 队） |
| [Kaggle 竞赛集](https://github.com/k1ngW/kaoyan-kaggle-projects) | S6E6 / S6E7 / name-that-llm / 量子电路 | S6E6 **Top 8.34%** |
| A 股 ST 预警（整理中） | 财务与非财务特征；2×4 非对称交互因子实验 | 2027-01 上线 |

> 前沿方案 0.724→0.792 的诞生机制：[Kaggle notebook](https://www.kaggle.com/code/weywuy/ntl-frontier-anatomy) · [repo 文档](https://github.com/k1ngW/ntl-own-baseline/blob/master/docs/frontier_anatomy.md)

## 三个数字

- **0.2993** —— 零外部依赖的 char TF-IDF 基线（分组 CV）
- **0.775** —— 复现公开方案达到的 LB（11638 队，top 7.0%）
- **+0.003 / +0.001** —— 公开区「加证据通道」与「调权重」各自的量级；后者在噪声内（同码重跑 ±0.002）

## 找到了什么

- **证据源决定天花板**：同一份文本，用「风格特征」只能到 0.30，用「生成器自身的似然」能到 0.73。
- **迭代的收益递减**：0.724→0.733 是 3 个新想法；0.733→0.744 基本都是组合与权重。
- **多子任务 ≠ 加和**：每个子任务都变好，总指标未必变好（需要先确认聚合方式）。

---

📮 wuyiwei04@163.com