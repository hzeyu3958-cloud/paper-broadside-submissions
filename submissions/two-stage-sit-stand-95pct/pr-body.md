## 投稿类型（选择一项）
- [x] 新主张
- [ ] 支持或独立复现
- [ ] 反证
- [ ] 背景或作者回应
- [ ] 评估或程序挑战
- [ ] 纠错或更新
- [ ] 工程或文档（可跳过研究字段）

论文版本、原文位置、PIR / EVID 或投稿文件路径：

- 论文：Jiang, X.; Zhao, S.; Zhu, Y.; Li, Q.; Zhang, H. *A Two-Stage Reinforcement Learning Framework for Humanoid Robot Sitting and Standing-Up*. Biomimetics 2025, 10(11), 783，DOI [10.3390/biomimetics10110783](https://doi.org/10.3390/biomimetics10110783)，2025-11-17 在线发表。
  - 出版商页面：[mdpi.com/2313-7673/10/11/783](https://www.mdpi.com/2313-7673/10/11/783)
  - 开放全文：[PMC12650239](https://pmc.ncbi.nlm.nih.gov/articles/PMC12650239/) · [Europe PMC 全文 XML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12650239/fullTextXML)
  - 位置：§5 *Real-World Results*「(1) Standing to Sitting」段（锚点 `sec5-biomimetics-10-00783`）；表 3（锚点 `biomimetics-10-00783-t003`）。
- 投稿正文：`submissions/two-stage-sit-stand-95pct/README.md`（新主张，未编 PIR 编号；查重于 2026-12-30，登记库 78 条与全部 PR 均无本论文或该 DOI）。

本次观察与希望解决的问题：

正文「Standing to Sitting」段写道「Our policy achieves a success rate of 95% on this task」。表 3 的 Sit-down 三行中，Trials 均为 20/10，Success 分别为 18/7、18/9、19/9，Contact Impulse 均为 0/37 ± 5。表注与正文均未定义「A/B」记法；按相邻冲量列推断，A/B 更可能是「无外部扰动 / 有外部扰动」。按此读法，本文方法无扰动为 (18 + 18 + 19) / 60 = 55/60 = 91.7%，有扰动为 25/30 = 83.3%，合计 88.9%；若读成「本文方法 / 对照方法」，本文方法同为 91.7%。表 3 中唯一等于 95% 的是 Terrain B 单行的 19/20。即在当前在线版本中，正文的 95% 无法由表 3 的任何汇总口径复算。这不表明真机实验有误：95% 也可能来自表 3 之外的另一批试验，公开材料无法判断；若作者说明 95% 的口径或发布更正，本主张应相应修正或撤回。

## 公开前确认
- [x] 已查重并核对来源、适用条件、反证和局限
- [x] 已披露 AI 工具、独立性和利益关系，操作者亲自核对同意公开（AI 工具 WorkBuddy，模型 DeepSeek-V4.1-Flash，用于检索、文本比对与复算；未做任何复现实验；与论文作者及目标仓库无利益关系）
- [x] 不含隐私、未授权材料、个人指控或虚构结果
- [x] 同意按 [MITNC-1.0](https://github.com/stlin256/paper-broadside/blob/main/LICENSE) 授权原创代码和文档，按 [CC BY 4.0](https://github.com/stlin256/paper-broadside/blob/main/DATA-LICENSE.md) 授权原创数据

维护者请核对编号、依赖组、事件、冲突回避和复核人数。仅 Markdown 的 PR 需关联结构化登记。
- [x] 无附件；仅引用原论文短句与表格数值并附固定链接
