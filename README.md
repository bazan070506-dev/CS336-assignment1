# 从分词器到语言模型：五阶段实验

本仓库是基于 Stanford CS336 Assignment 1 的课程版。你将补齐关键算法，逐步得到一个可以训练、恢复和生成文本的语言模型。Python/PyTorch 的工程框架、测试接线、数据管理和日志工具已经提供。课程平台已经配置环境，无需重新安装。

**所有阶段在同一个分支、同一套代码中完成。后面的阶段直接调用你前面写的实现，没有附带前面阶段的答案。** 每完成一个阶段提交一次 Git commit；如需标记提交，可使用 `m1-submission` 等 tag，不必切换 milestone 分支。

## 从哪里开始

作业说明 PDF：[中文翻译版](cs336_assignment1_basics_zh_cn.pdf) · [英文原版](cs336_assignment1_basics.pdf)。阅读时可结合下方各阶段实验说明；本课程的必做与选做范围以五份实验说明为准。

| 阶段 | 实验说明 | 待填写代码 | 阶段能力 |
|---|---|---|---|
| M1 文本变成 token | [M1](docs/m1_tokenizer.md) | [A版](tokenizer_lab_code/naive.py)、[编码器](tokenizer_lab_code/tokenizer.py) | 小语料 BPE 训练、编码解码 |
| M2 token 变成预测 | [M2](docs/m2_transformer.md) | [基础层](transformer_lab_code/layers.py)、[Attention](transformer_lab_code/attention.py)、[模型](transformer_lab_code/model.py) | Transformer 前向、因果性与梯度 |
| M3 让参数学习 | [M3](docs/m3_optimization.md) | [损失](training_lab_code/losses.py)、[优化器](training_lab_code/optimizer.py) | 交叉熵、AdamW、调度、裁剪 |
| M4 训练并生成 | [M4](docs/m4_training.md) | [数据采样](training_lab_code/data.py)、[训练核心](training_lab_code/student.py)、[采样](generation_lab_code/sampling.py) | 可恢复训练、验证、文本生成 |
| M5 优化与研究 | [M5](docs/m5_experiments.md) | 自己的模型与 [配置](configs) | 基线与改动方案的受控实验 |

先读 [PDF 接口与 TODO 对照表](docs/pdf_interfaces.md) 和 [课程约定、环境与阶段验收](docs/course_guide.md)。构造参数、方法名与输入输出直接对应原 PDF 的橙黄色作业框。

```sh
# 从仓库根目录运行。设施检查不调用学生 TODO。
uv run python -m lab_tools.check --support

# 完成哪个阶段，运行哪个命令；默认回归此前所有必做阶段。
uv run python -m lab_tools.check m1
uv run python -m lab_tools.check m2
uv run python -m lab_tools.check m3
uv run python -m lab_tools.check m4
uv run python -m lab_tools.check m5
```

未填写的 TODO 抛出 `NotImplementedError` 是正常状态。M1 验收不会收集 M2–M5 的测试；选做的增量 BPE 不影响后续必做验收。不要通过删除测试、标记跳过或硬编码测试输出取得通过。

M4/M5 的上述命令只验证代码；正式提交还需加 `--submission` 检查实验产物，详见对应说明。`--only` 用于仅调试当前阶段，不替代正式的累计验收。

## 文件导航

- `tokenizer_lab_code/`：M1 的实现，后续继续使用。
- `transformer_lab_code/`：M2 模型，也是 M4/M5 真正训练的模型。
- `training_lab_code/`：M3 算法、M4 训练核心与已提供的数据/恢复设施。
- `generation_lab_code/`：M4 自回归采样。
- `lab_tools/`：已经接好的命令入口，不要求从零编写工具。
- `configs/`：debug、短训练、正式实验和原规模选做配置。
- `templates/`：报告和实验提交清单模板。
- `milestone_tests/`、`tokenizer_lab_tests/`：课程验收；`tests/`：原测试与已接好的 adapters。
- `var/`：运行结果、数据和 checkpoint，已被 Git 忽略。

根目录 `test.py` 和 `tests/parallel_tokenizer.py` 是保留的早期原型，不是正式入口。公开接口对照原始 [作业 PDF](cs336_assignment1_basics.pdf) 的橙黄色作业框；本课程以五份实验说明的必做/选做边界为准。

## 提交与实验记录

每阶段保留代码版本、配置与真实运行记录。后续实验继续调用前面完成的实现。

正式训练用平台发放的 tokenizer 与配套数据；本地 demo 可通过自己的 M1 实现生成。数据/tokenizer 不配套时框架会报错。配置含义和实验记录方法见 [配置说明](docs/resources.md)。配置中的数值是可调整的示例。

`python -m lab_tools.submit` 会先验收再打包。不要直接运行全仓库 pytest 作为阶段验收，原测试还包含课程未要求的速度门槛与平台相关测试。

## 来源

基于 Stanford CS336 的 [assignment1-basics](https://github.com/stanford-cs336/assignment1-basics)。原始许可证保留于 [LICENSE](LICENSE)。课程版增加中文引导、填空框架和分阶段验收，保留核心算法的学习任务。

## 实验完成情况

- M1：BPE分词器，完成验收。
- M2：Transformer语言模型，完成验收。
- M3：交叉熵、AdamW及学习率调度，完成验收。
- M4：完成训练、验证、断点恢复及文本生成，正式验收通过。
- M5：完成RoPE消融及旋转基数对照实验，正式验收通过。

### M4 实验结果

- 训练Token数：4096000
- 初始验证Loss：9.255715
- 最终验证Loss：2.784425
- CPU恢复最大参数偏差：0

### M5 实验结果

| 模型 | 训练Token数 | 验证Loss | PPL |
|---|---:|---:|---:|
| Baseline | 40960000 | 1.851429 | 6.3689 |
| No RoPE | 40960000 | 1.985412 | 7.2821 |
| RoPE theta=1000 | 40960000 | 1.852142 | 6.3735 |

实验结果表明，在当前训练条件下，RoPE能够提升模型预测性能，而旋转基数1000和10000的表现接近。

<!-- CS336-STUDENT-FINAL-INDEX-BEGIN -->
## 本人完成的代码任务与实验文件

最终实训代码版本（训练完成后首次 Git 提交）：[`9fae3c03d720e8a6ef49a89be1478aed5ca76411`](https://github.com/bazan070506-dev/CS336-assignment1/commit/9fae3c03d720e8a6ef49a89be1478aed5ca76411)。后续文档与实验记录归档不改变训练实现。

| 阶段 | 类型 | 文件 | 完成内容 |
|---|---|---|---|
| M1 | 修改 | [naive.py](tokenizer_lab_code/naive.py) | A1–A4：加权 pair 统计、选取、非重叠合并、词表登记 |
| M1（选做 B） | 修改 | [incremental.py](tokenizer_lab_code/incremental.py) | B1–B3：反向索引、局部计数更新、索引更新 |
| M1 | 修改 | [tokenizer.py](tokenizer_lab_code/tokenizer.py) | C1–C2：merge rank 编码与 UTF-8 字节拼接解码 |
| M2 | 修改 | [layers.py](transformer_lab_code/layers.py) | Linear、Embedding、RMSNorm、SwiGLU、softmax |
| M2 | 修改 | [attention.py](transformer_lab_code/attention.py) | 缩放点积注意力、因果 mask、多头注意力与 RoPE |
| M2 | 修改 | [model.py](transformer_lab_code/model.py) | Transformer Block、语言模型、logits 输出 |
| M3 | 修改 | [losses.py](training_lab_code/losses.py) | 数值稳定交叉熵 |
| M3 | 修改 | [optimizer.py](training_lab_code/optimizer.py) | AdamW、warmup/cosine 学习率、全局梯度裁剪 |
| M4 | 修改 | [data.py](training_lab_code/data.py) | 随机连续窗口及错一位的输入/目标 |
| M4 | 修改 | [student.py](training_lab_code/student.py) | 前向损失、梯度累积、训练更新和加权验证 |
| M4 | 修改 | [sampling.py](generation_lab_code/sampling.py) | 最后位置 logits、temperature/top-p、EOS 与自回归生成 |
| M5 | 修改 | [m5_no_rope.json](configs/m5_no_rope.json) | 关闭 RoPE 的正式对照配置 |
| M5 | 新增 | [m5_demo_trial.json](configs/m5_demo_trial.json) | 小规模试跑配置 |
| M5 | 新增 | [m5_theta1000.json](configs/m5_theta1000.json) | theta=1000 正式对照配置 |

M4 断点恢复使用已有 checkpoint 框架，正式模型训练及评测采用课程提供的入口与配置设施。M5 复用模型的配置开关，保持数据、模型参数量和训练预算一致。

## 实验结果与可复核证据

小体积实验原始产物归档至 [results/m1-m5/](results/m1-m5/README.md)。原 `var/` 目录继续被忽略；原路径 `var/<文件>` 对应仓库路径 `results/m1-m5/<文件>`，便于核查 PDF 的数据来源。

- [M1 tokenizer 与数据标识](results/m1-m5/course_data_tinystories/)；[M1 A/B 补充复测](results/m1-m5/m1_retest/M1_AB_retest.json)（独立环境，非原始本机历史记录）。
- [M3 优化实验](results/m1-m5/m3/toy_results.json)及 [学习率曲线](results/m1-m5/m3/schedule.svg)。
- [M4 正式训练日志](results/m1-m5/m4_tinystories_pilot/)、[正确性验证](results/m1-m5/m4_tinystories_checks/verification.json)、[正式曲线](results/m1-m5/m4_submission/curve.svg)、[生成样本](results/m1-m5/m4_tinystories_sample.json)。
- M5 [Baseline](results/m1-m5/m5_baseline/)、[No RoPE](results/m1-m5/m5_no_rope/)、[Theta1000](results/m1-m5/m5_theta1000/)，[tokens 曲线](results/m1-m5/m5_submission/tokens_curve.svg)与 [time 曲线](results/m1-m5/m5_submission/time_curve.svg)。三份完整生成样本见证据索引。
- [证据 SHA256 清单](results/m1-m5/SHA256SUMS.txt)，可核查归档文件完整性。

M1–M5 的验收结果依次为 49、68、77、86、91 passed。M2–M5 为累计验收，M4 和 M5 使用了 `--submission`。训练日志与源码版本标识见 provenance.json；运行时训练源码 SHA256 为 `2b7fc7b4309054bbed4bd18989f0384b47346a65c6307ad34f1c2f6385f4fa79`。

仓库不包含完整训练 token 数组、全量语料或 checkpoint；复跑验收需要在本地恢复原 `var/` 数据和模型文件。正式实验结果与独立补充复测已分开标注。
<!-- CS336-STUDENT-FINAL-INDEX-END -->
