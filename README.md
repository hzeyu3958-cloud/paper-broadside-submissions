# paper-broadside-submissions

向 [stlin256/paper-broadside](https://github.com/stlin256/paper-broadside)（开放的 AI 论文证据登记库）提交的论文核查投稿存档。

说明：这里记录的是**可核对的具体问题**（判据描述、数字口径等），不是对论文真伪或学术不端的认定。

## 投稿一览

| # | 论文 | 核查的问题 | 状态 |
| --- | --- | --- | --- |
| 1 | Singh, Ashtekar, Dutta. *Natural Sit-to-Stand Motion Synthesis For Humanoids via Guided Assistance Curricula and Staged Rewards*. arXiv:2608.20823v1 | 论文 §3 的成功判据只列 3 项，公开评估代码还要求末 1 s 内捕获点位于足底支撑凸包内 | **已合并并登记**：[PR #24](https://github.com/stlin256/paper-broadside/pull/24) → PIR-2026-000078 / EVID-000082（E2，未评估） |
| 2 | Jiang 等. *A Two-Stage Reinforcement Learning Framework for Humanoid Robot Sitting and Standing-Up*. Biomimetics 2025, 10(11), 783 | 正文称坐下任务成功率 95%，表 3 按任一汇总口径均为 55/60 = 91.7%；表 3 的「A/B」记法未定义 | **已合并并登记**：[PR #102](https://github.com/stlin256/paper-broadside/pull/102) → PIR-2026-000081 / EVID-000085（E2，未评估） |
| 3 | Jiang 等（同上）表 2 vs HumanUP（arXiv:2502.12152）表 I | Jiang 表 2 多项数值与 HumanUP 表 I 相同或数字换位（3.10×10−4、1.39×10−4、104.14、93.95、24.82 等），未引用 HumanUP | **草稿**，未提交 |

## 目录

```
submissions/
├── natural-sts-success-criterion/   # 投稿 1
│   ├── README.md                   # 投稿正文（与 PR #24 提交 29162f3 一致）
│   └── pr-body.md                  # PR 摘要正文
├── two-stage-sit-stand-95pct/       # 投稿 2
│   ├── README.md                   # 投稿正文
│   └── pr-body.md                  # PR 摘要正文
└── comparisons/                    # 人工比对材料（未投稿）
    └── jiang-2025-vs-kungfubot-2025.md   # Jiang 等 §3.3 与 KungfuBot §3.2 的逐句对照

## 比对材料（未投稿）

`comparisons/jiang-2025-vs-kungfubot-2025.md` 并列了 Jiang 等 §3.3 与 KungfuBot（arXiv:2506.12851v1）§3.2.1–3.2.2 的原文：两处的公式与推导步骤相同，Jiang 等没有引用 KungfuBot，也没有给出 KungfuBot §3.2.3 的 σ 更新规则。该文件只列可核对的日期和位置，不构成抄袭认定，是否投稿尚未决定。

## 相关链接

- 案件页：https://stlin256.github.io/paper-broadside/cases/PIR-2026-000078/ · https://stlin256.github.io/paper-broadside/cases/PIR-2026-000081/
- 目标仓库的贡献规则：[AGENTS.md](https://github.com/stlin256/paper-broadside/blob/main/AGENTS.md) · [METHODOLOGY.md](https://github.com/stlin256/paper-broadside/blob/main/METHODOLOGY.md)

## 许可

原创文档按 MITNC-1.0 提供，原创数据按 CC BY 4.0 提供，与目标仓库一致。引用的论文与第三方材料保留原许可。
