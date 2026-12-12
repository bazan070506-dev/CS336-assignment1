# M1–M5 实验原始证据索引

## 来源与边界

除 `m1_retest/M1_AB_retest.json` 外，此目录中的实验文件是从已提交的 M5 ZIP 中的 `var/` 目录原样复制，去掉开头的 `var/`。M1 的 A/B JSON 为提交后的独立 CPU 补充复测，预分词环境差异和测试方法见该 JSON/综合 PDF。

训练时尚无 Git commit；首次最终代码提交为 `9fae3c03d720e8a6ef49a89be1478aed5ca76411`。训练代码 SHA256 见各次 provenance.json。M4/M5 原始阶段 report.md 保留历史原文（M4 中“尚未建立 Git commit”指训练、记录当时），最终版本以上述提交和综合报告为准。缺失的原验收终端全文不作虚构补录。所有数据表、曲线、原始 JSON/JSONL 均保持原始内容。

这里只包含可核查的小型证据、词表和配置，不含训练语料、train.npy/valid.npy、checkpoint 或 ZIP 本体；不是一份可独立运行的训练目录。

## 阶段导航

- **M1**：[正式词表及数据清单](course_data_tinystories/)，[A/B 独立复测](m1_retest/M1_AB_retest.json)。原 M1/M2 单独终端验收全文未保留。
- **M2**：模型结构和正确性依据仓库代码、测试与后续累计验收；本归档无单独 M2 运行日志。
- **M3**：[toy_results.json](m3/toy_results.json)、[schedule.svg](m3/schedule.svg)。
- **M4**：[debug](m4_debug/)、[CUDA debug](m4_debug_cuda/)、[resume](m4_resume/)、[固定 batch/恢复验证](m4_tinystories_checks/verification.json)、[正式训练](m4_tinystories_pilot/)、[submission](m4_submission/)、[原始生成](m4_tinystories_sample.json)。
- **M5**：[Baseline](m5_baseline/)、[No RoPE](m5_no_rope/)、[Theta1000](m5_theta1000/)、[试跑](m5_demo/)、[曲线与清单](m5_submission/)、生成：[Baseline](m5_baseline_sample.json)、[No RoPE](m5_no_rope_sample.json)、[Theta1000](m5_theta1000_sample.json)。

`SHA256SUMS.txt` 中的路径以本目录为根。可运行 `cd results/m1-m5 && sha256sum -c SHA256SUMS.txt` 校验。
