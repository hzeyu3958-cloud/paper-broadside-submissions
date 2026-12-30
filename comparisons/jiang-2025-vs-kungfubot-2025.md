# 逐句对照：Jiang 等（Biomimetics 2025）§3.3 与 KungfuBot（arXiv:2506.12851v1）§3.2.1–3.2.2

本文件只并列两段原文并给出可核对的日期与位置，供人工比对；**不构成对抄袭或学术不端的认定**，是否构成应由期刊认定。

## 两份文本

| | KungfuBot | Jiang 等 |
| --- | --- | --- |
| 题名 | *KungfuBot: Physics-Based Humanoid Whole-Body Control for Learning Highly-Dynamic Skills* | *A Two-Stage Reinforcement Learning Framework for Humanoid Robot Sitting and Standing-Up* |
| 作者 | W. Xie, J. Han, J. Zheng, H. Li, X. Liu, J. Shi, W. Zhang, C. Bai, X. Li | X. Jiang, S. Zhao, Y. Zhu, Q. Li, H. Zhang 等 |
| 首次公开 | arXiv v1，**2025-06-15**（[abs](https://arxiv.org/abs/2506.12851v1) · [HTML](https://arxiv.org/html/2506.12851v1)）；NeurIPS 2025 | Biomimetics 2025, 10(11), 783，**2025-11-17** 在线发表（[出版商](https://www.mdpi.com/2313-7673/10/11/783) · [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12650239/)） |
| 对照位置 | §3.2.1 *Exponential Form Tracking Reward*、§3.2.2 *Optimal Tracking Factor* | §3.3 *Adaptive Motion Tracking* |
| 引用情况 | — | §3.3 内无任何引用；全文 48 条参考文献中没有 KungfuBot |

## 逐句对照

| # | KungfuBot（左） | Jiang 等（右） |
| --- | --- | --- |
| 1 | r(x) = exp(−x/σ)，式 (4) | r(x) = exp(−x/σ)，式 (3) |
| 2 | "where x represents the tracking error, typically measured as the mean squared error (MSE) of quantities such as joint angles, while σ controls the tolerance of the error, referred to as the tracking factor" | "Here, x represents the deviation from the reference trajectory, commonly quantified using the mean squared error (MSE) of variables such as joint angles. The parameter σ determines the acceptable error range and is referred to as the tracking coefficient" |
| 3 | "This exponential form is preferred over the negative error form because it is bounded, helps stabilize the training process, and provides a more intuitive approach for reward weighting." | "Unlike formulations based on negative errors, the exponential form is favored because it is bounded, contributing to training stability and offering a more intuitive way to adjust rewards." |
| 4 | "when σ is much larger than the typical range of x, the reward remains close to 1 and becomes insensitive to changes in x, while an overly small σ causes the reward to approach 0 and also reduces its sensitivity, highlighting the importance of choosing σ appropriately" | "if σ is considerably greater than the typical magnitude of x, the reward stays near 1 and exhibits low sensitivity to fluctuations in x. Conversely, when σ is too small, the reward approaches 0, also reducing its sensitivity to x. This highlights the importance of choosing an appropriate value for σ" |
| 5 | "we introduce a simplified model of motion tracking and formulate it as a bi-level optimization problem" | "we construct a simplified model of motion tracking and express the problem as a bi-level optimization task" |
| 6 | "an engineer selects a value for σ, trains a policy, observes the results, and repeats the process until satisfactory performance is attained" | "an engineer selects a candidate value for σ, trains the policy, evaluates the outcome, and repeats this cycle until satisfactory performance is obtained" |
| 7 | "Given a policy π, there is a sequence of expected tracking error x ∈ R^N_+ … where x_i represents the expected tracking error at the i-th step" | "For a given policy π, we can derive a sequence of expected tracking errors x ∈ R^N_+, where x_i represents the anticipated tracking error at the i-th rollout step" |
| 8 | "Rather than optimizing the policy directly, we treat the tracking error sequence x as decision variables." | "Instead of directly optimizing the policy, we treat the tracking error sequence x as the decision variable." |
| 9 | 式 (5)：max_x J_in(x, σ) + R(x)，J_in = Σ exp(−x_i/σ)，R(x) 表示 J_in 之外的其他影响 | 式 (4)(5)：相同形式，记号 J_in、R(x) 相同 |
| 10 | 式 (6)：max_σ J_ex(x*)，s.t. x* ∈ argmax_x J_in(x, σ) + R(x) | 式 (6)：相同 |
| 11 | 式 (7)：σ* = (Σ x_i*) / N，"Under additional technical assumptions" | 式 (7)：σ* = Σ x_i*/N，"Under a few additional technical assumptions" |

## Jiang 等没有对应内容的段落

KungfuBot §3.2.3 *Adaptive Mechanism* 给出了训练中更新 σ 的做法：维护跟踪误差的指数滑动平均，用它在线估计期望误差并更新 σ。Jiang 等 §3.3 在式 (7) 之后结束，没有给出任何更新规则；但正文多处称使用了「adaptive tracking factor」。按 Jiang 等论文本身的内容，无法还原 σ 在训练中如何取值。

## 核对范围

- 亲自核对：两篇论文的 HTML 全文（KungfuBot 为 arXiv v1；Jiang 等为出版商页面与 Europe PMC XML），参考文献列表与 §3.3 内的引用标记。
- 未做的事：未联系任何一方作者；未核对两篇论文的投稿时间，只能确认上述公开日期；未比较两篇的其他章节。
- 说明：以上引用均为短句，用于比对，版权归原作者。
