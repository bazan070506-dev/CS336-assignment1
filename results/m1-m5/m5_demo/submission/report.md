# M5 管线演练报告（不是正式 M5 结果）

## 目的与版本

本报告只验证 M5 的训练、曲线、生成和提交清单设施。数据为 `var/demo_data`：288 词表、1,119 个训练 token、391 个验证 token。它不是课程统一发放的 `var/course_data`，因此下面的 loss 和样本不能作为 RoPE 研究结论，也不能与其他组比较。

## 假设与计划

- 演练问题：在本 demo 数据上关闭 RoPE，验证 loss 是否会变化。
- 只改变 `model.use_rope`：baseline 为 `true`，candidate 为 `false`。
- 固定：demo 数据与 tokenizer、模型 2 层 / D=64 / 4 头 / F=192、上下文 32、batch 4、梯度累积 1、100 步、12,800 训练 token、验证窗口 2×4×32、种子 42、FP32。
- 主指标：验证 loss；辅助记录耗时、吞吐和峰值显存。

## 配置与结果

| 运行 | 改动 | 参数量 | 训练 tokens | 时间 | 验证 loss | 吞吐 | 峰值显存 |
|---|---|---:|---:|---:|---:|---:|---:|
| baseline | RoPE 开启 | 143,680 | 12,800 | 31.33 s | 4.0412 | 408.6 tok/s | 21,244,416 B |
| candidate | 关闭 RoPE | 143,680 | 12,800 | 39.88 s | 4.1159 | 321.0 tok/s | 21,232,128 B |

两轮数据身份相同，验证 token 数均为 256。曲线见 `curve.svg`（tokens 横轴）和 `time_curve.svg`（wall_seconds 横轴）。耗时包含启动、训练、验证和保存，不能当作正式吞吐基准。

## 生成比较

固定 prompt `Once upon a time`、`max_new_tokens=64`、temperature=1.0、top_p=0.9、seed=42：

- baseline：`, very upon a a f<replacement>Q]5<replacement>erMent home. toy wa. gappy a, a<replacement>l<replacement>Xt hallome. <replacement>O a f<replacement>at to<replacement><replacement><replacement>ncece a ti`
- candidate：`, <|endoftext|>`

两段都是仅训练 100 步的小模型输出，出现乱码和提前 EOS 属正常现象；这里只证明同一采样设置下生成记录可落盘，不做质量比较。

## 解释与局限

demo 语料极小，训练 loss 与验证 loss 的差距主要来自过拟合和分布差异。baseline 与 candidate 的 0.075 loss 差异不能归因于 RoPE，也不能外推到课程数据。正式 M5 需要在拿到 `var/course_data` 后，用 `configs/m5_baseline.json` 与 `configs/m5_no_rope.json` 各训练 40,960,000 token，保持相同数据、种子、验证窗口，再重新生成报告、曲线和样本。
