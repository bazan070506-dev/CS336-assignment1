# M1–M5 实验原始证据索引

## 来源与边界

代码首次提交为 `9fae3c03d720e8a6ef49a89be1478aed5ca76411`。包含 README 和实验记录的提交为 `5b8e697668680944bf093c9efae53c3c73b113c6`。

M1–M5 的验收结果依次为 49、68、77、86、91 passed。M2–M5 为累计验收，M4 和 M5 使用了 `--submission`。

训练日志、曲线、配置和样本来自提交包的 `var/` 目录。M4、M5 的阶段报告已补充版本与验收结果。M1 的 A/B 对照来自单独的 CPU 复测。

这里只包含可核查的小型证据、词表和配置，不含训练语料、train.npy/valid.npy、checkpoint 或 ZIP 本体；不是一份可独立运行的训练目录。

## 阶段导航

- **M1**：[正式词表及数据清单](course_data_tinystories/)，[A/B 独立复测](m1_retest/M1_AB_retest.json)。原 M1/M2 单独终端验收全文未保留。
- **M2**：模型结构和正确性依据仓库代码、测试与后续累计验收；本归档无单独 M2 运行日志。
- **M3**：[toy_results.json](m3/toy_results.json)、[schedule.svg](m3/schedule.svg)。
- **M4**：[debug](m4_debug/)、[CUDA debug](m4_debug_cuda/)、[resume](m4_resume/)、[固定 batch/恢复验证](m4_tinystories_checks/verification.json)、[正式训练](m4_tinystories_pilot/)、[submission](m4_submission/)、[原始生成](m4_tinystories_sample.json)。
- **M5**：[Baseline](m5_baseline/)、[No RoPE](m5_no_rope/)、[Theta1000](m5_theta1000/)、[试跑](m5_demo/)、[曲线与清单](m5_submission/)、生成：[Baseline](m5_baseline_sample.json)、[No RoPE](m5_no_rope_sample.json)、[Theta1000](m5_theta1000_sample.json)。

`SHA256SUMS.txt` 中的路径以本目录为根。可运行 `cd results/m1-m5 && sha256sum -c SHA256SUMS.txt` 校验。
