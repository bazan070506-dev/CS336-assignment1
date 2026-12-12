# M5 RoPE位置编码消融及旋转基数研究

## 研究问题

探究RoPE位置编码及其旋转基数对小规模Transformer语言模型预测性能的影响。

## 实验设计

设置三组实验：

1. Baseline：启用RoPE，theta=10000。
2. No RoPE：关闭RoPE。
3. Theta1000：启用RoPE，theta=1000。

三组实验均使用相同数据、词表、模型参数量、训练步数、学习率日程、随机种子和验证设置。

每组训练5000步，累计处理40960000个Token，验证使用131072个Token。训练随机种子为42，精度为FP32。

代码首次提交为 `9fae3c03d720e8a6ef49a89be1478aed5ca76411`。包含 README 和实验记录的提交为 `5b8e697668680944bf093c9efae53c3c73b113c6`。

实验运行时的代码SHA256：

2b7fc7b4309054bbed4bd18989f0384b47346a65c6307ad34f1c2f6385f4fa79

## 实验结果

| 模型 | 参数量 | 训练Token数 | 耗时(s) | 验证Loss | PPL | 吞吐(tokens/s) |
|---|---:|---:|---:|---:|---:|---:|
| Baseline | 8333568 | 40960000 | 1029.09 | 1.851429 | 6.3689 | 39802 |
| No RoPE | 8333568 | 40960000 | 1018.98 | 1.985412 | 7.2821 | 40197 |
| Theta1000 | 8333568 | 40960000 | 1022.38 | 1.852142 | 6.3735 | 40063 |

三组模型峰值CUDA allocated memory分别为742438400、743093760、742438400字节。

![Token对比曲线](tokens_curve.svg)

![时间对比曲线](time_curve.svg)

## 结果分析

与Baseline相比，关闭RoPE后验证Loss增加7.24%，困惑度明显增大，说明RoPE在当前实验条件下有助于提升语言模型的预测性能。

将theta由10000降低为1000后，最终验证Loss仅增加约0.0385%，两组模型表现接近，尚无充分证据证明旋转基数调整带来明显改善。

No RoPE模型吞吐量略高，但预测效果下降，反映出模型性能与计算效率之间的权衡。

## 局限性

实验仅使用单一随机种子、固定上下文长度及有限训练规模，无法证明某一旋转基数在其他模型和数据集上同样最优。后续可以增加随机种子、上下文长度及训练规模，开展进一步验证。

M5 正式累计验收（`check m5 --submission`）为 91 passed。

## 文本生成对比

- prompt: Once upon a time
- temperature: 0.8
- top_p: 0.9
- seed: 42
- max_new_tokens: 128

### m5_baseline

Once upon a time, there was a big, impressive tree. It was so tall that it couldn't stand on anything. One day, a little girl named Amy went to the park with her mom.
At the park, Amy saw a girl named Lily. She was sad because her toy was stuck in a tree. Amy wanted to help her mom, so she gave her a big piece of paper. She took a bite and smiled. "Thank you, Amy," said her mom.
Later that day, Amy's friend, Tom, came to visit. "You need to help me!" she said. They both looked at the paper and decided

### m5_no_rope

Once upon a time, there was a big, heavy man. He had a long line. He was going to carry things. One day, he saw a big box. It was a small, strong man.
The tall man was very curious. He wanted to see what was inside. He asked his friend, a bird, for help. The bird said, "You can both take the box and ask me for help."
The tall man was very happy. He said, "Yes, you can help me." He took the box and climbed up. He was very happy. But the box was not too big for him.
The man

### m5_theta1000

Once upon a time, there was a big cat. The cat was very competitive. He wanted to win the race. The cat was not happy. He wanted to race with the cat.
One day, the cat tried to pass the race to the cat. But the cat was very fast. The cat was scared. The cat tried to run away, but the cat was too fast. The cat fell down from the finish line.
The cat was sad. He lost his friend. The cat tried to get the cat out, but it was too late. The cat had to go away. The cat was very sad. The end.
<|endoftext|>
