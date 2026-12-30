## 投稿类型（选择一项）
- [x] 新主张
- [ ] 支持或独立复现
- [ ] 反证
- [ ] 背景或作者回应
- [ ] 评估或程序挑战
- [ ] 纠错或更新
- [ ] 工程或文档（可跳过研究字段）

论文版本、原文位置、PIR / EVID 或投稿文件路径：

- 论文：Singh, Ashtekar, Dutta, *Natural Sit-to-Stand Motion Synthesis For Humanoids via Guided Assistance Curricula and Staged Rewards*, arXiv:2608.20823v1（2026-08-21），§3 *Results and Discussion* 判据段。固定链接：[abs](https://arxiv.org/abs/2608.20823v1) · [HTML](https://arxiv.org/html/2608.20823v1)
- 对照代码：`meetpal644/Sit-to-Stand-Motion-Synthesis-For-Humanoids` 固定提交 `3dddc2d24f80db10464195f47725c49b751e102a`（2026-07-02）：
  - [`g1_sit_eval.py`](https://github.com/meetpal644/Sit-to-Stand-Motion-Synthesis-For-Humanoids/blob/3dddc2d24f80db10464195f47725c49b751e102a/g1_sit_eval.py#L336-L344)（常量 L56、L62–64；`held_cp` L340；`balanced` L341–344）
  - [`README.md`](https://github.com/meetpal644/Sit-to-Stand-Motion-Synthesis-For-Humanoids/blob/3dddc2d24f80db10464195f47725c49b751e102a/README.md#L226-L235)：[L77](https://github.com/meetpal644/Sit-to-Stand-Motion-Synthesis-For-Humanoids/blob/3dddc2d24f80db10464195f47725c49b751e102a/README.md#L77) 将 `eval_full.json` 标为 `reference eval used in the paper (97.8%, 50 resets/lane)`；L226–235 为 *Metric Definitions*
  - [`models_g1_sit_gen_best/eval_full.json`](https://github.com/meetpal644/Sit-to-Stand-Motion-Synthesis-For-Humanoids/blob/3dddc2d24f80db10464195f47725c49b751e102a/models_g1_sit_gen_best/eval_full.json)（结果文件）
- 投稿正文：`submissions/natural-sts-success-criterion/README.md`（新主张，未编 PIR 编号；查重于 2026-12-29，已登记 30 条与 PR #1/#5/#6/#7/#19 均无此论文）。

本次观察与希望解决的问题：

论文 §3 用 `only if` 把 balanced success 写成三项必要条件（末 1 s 头部高于门限、COM 水平速度 <0.15 m/s、躯干倾角 <0.4 rad，且未在超时前跌倒），未提及捕获点；同一仓库固定版本的公开评估代码 `g1_sit_eval.py` 还在末 1 s 的每一步要求 `np.all(held_cp)`（capture point 位于足底支撑凸包内），README *Metric Definitions* 亦列为第 5 条判据。仅看 §3 无法还原公开实现的全部判据。

随附 `eval_full.json`（作者在 README L77 声明为「reference eval used in the paper (97.8%, 50 resets/lane)」）与论文 Table 3 的 97.8% / 2.2% 及各项指标吻合，但**实际运行版本待确认**：公开材料中没有把该次 Table 3 运行与提交 `3dddc2d` 关联的运行日志、校验和或 commit 引用。

逐 lane 对照 `n_trials × balanced_success_mean` 与 `nonterminated_n`：乘积依次为 46、48、48、50、50、50、50、49，与 `nonterminated_n` 逐 lane 相等，合计 391；另 9 次为 `fell`（合计 400）。该实现中 `balanced` 要求 `reason == "timeout"`，与 `fell` 互斥，成功集合是非终止集合的子集。因此**若随附汇总由该实现生成**，391 次非终止回合全部成功，400 次中没有「其余条件均通过、仅因 `held_cp` 失败」的回合；捕获点条件未改变该份汇总的成功/失败计数，差异限于判据表述，不表明结果虚高。

仍不能说明：原 Table 3 的实际运行版本；上述推算不覆盖另一 seed 的 `genbest_v2`（40 resets/lane）与 4 组消融实验（其权重与训练代码未公开）。

修订说明（对应最新复核意见）：
1. 已在正文与摘要补入上述逐 lane 计数对照及「0 例仅因 `held_cp` 失败」的推论（含前提与替代情形），保留对原 Table 3 实际运行版本、另一策略与消融实验的限界；未重跑仿真。
2. 已列出 README L77 的作者声明，并注明缺少运行版本记录的局限。
3. 已删除四条旁支线索（含「分母未闭合」「未归类」推断及对 3.5474 / 3.5426 两种平均口径的推断），本 PR 仅保留单一判据差异主张。
4. 已按当前 CONTRIBUTING.md 更新授权确认：原创文档 MITNC-1.0（No Claude），原创数据 CC BY 4.0。

## 公开前确认
- [x] 已查重并核对来源、适用条件、反证和局限
- [x] 已披露 AI 工具、独立性和利益关系，操作者亲自核对同意公开（AI 工具 WorkBuddy，模型 DeepSeek-V4.1-Flash，用于检索、源码比对与数值复算；未实际安装 MuJoCo 重跑 400 次评估；与论文作者及目标仓库无利益关系）
- [x] 不含隐私、未授权材料、个人指控或虚构结果
- [x] 同意按 [MITNC-1.0（No Claude）](https://github.com/stlin256/paper-broadside/blob/main/LICENSE) 提供原创代码和文档、按 [CC BY 4.0](https://github.com/stlin256/paper-broadside/blob/main/DATA-LICENSE.md) 提供原创数据（依据当前 CONTRIBUTING.md）

维护者请核对编号、依赖组、事件、冲突回避和复核人数。仅 Markdown 的 PR 需关联结构化登记。
- [x] 无新增附件；全部依据固定提交与 arXiv 版本链接，可公开核验
