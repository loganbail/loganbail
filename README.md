# Qin Muyan · 语音转换与语音匿名化

华中科技大学研究生，研究方向为**语音转换（Voice Conversion, VC）**与**面向隐私保护的语音匿名化（Speaker Anonymization）**。
核心兴趣在于**语言内容与说话人音色的解耦**：既能把音色从一个人迁移到另一个人（VC），也能在保留可懂度的前提下隐去说话人身份（匿名化）。
偏好**可复现、离线优先**的开源实现——核心逻辑尽量只依赖 NumPy，无需外部数据即可跑通全流程。

![Focus](https://img.shields.io/badge/focus-voice%20conversion%20%26%20anonymization-blue)
![Approach](https://img.shields.io/badge/content%2Ftimbre-disentanglement-6f42c1)
![Python](https://img.shields.io/badge/python-3.10%20%7C%203.11%20%7C%203.12-3776ab?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/core-NumPy-013243?logo=numpy&logoColor=white)
![Offline first](https://img.shields.io/badge/offline-first-success)
![License](https://img.shields.io/badge/license-MIT-green)

---

## 🔬 研究主线

语音信号可以近似拆成两部分：**承载"说什么"的语言内容**与**承载"谁在说"的说话人音色**。
我的工作围绕这条解耦主线，从两个互补方向展开：

- **音色转换（VC）** —— 保留源语音内容，替换成目标说话人的音色。
- **语音匿名化** —— 扰动 / 替换说话人音色以隐藏身份，同时尽量维持内容与可懂度。

两者共享同一套底层直觉，也共享同一套客观评测思路（相似度、可懂度、可链接性），因此放在一起迭代。

---

## 📦 开源项目

| 项目 | 方向 | 一句话简介 |
|------|------|-----------|
| [**voxmorph**](https://github.com/loganbail/voxmorph) | 语音转换 | 任意到任意的**零样本**语音转换工具包，内容/音色解耦 + AdaIN 音色重组，NumPy 内核、可选 PyTorch 后端。 |
| [**voxhush**](https://github.com/loganbail/voxhush) | 语音匿名化 | 面向隐私保护的**说话人匿名化**框架，多种方法统一接口、可串联，内置隐私与可懂度评测。 |

### [voxmorph](https://github.com/loganbail/voxmorph) — 零样本任意到任意语音转换

把一段语音拆解为"语言内容"和"说话人音色"，转换时保留源语音的内容表示、替换为目标说话人的音色统计量，再重新合成波形。**整个流程无需训练**，对未见过的说话人也能直接工作。

- **内容 / 音色解耦**：对数幅度谱做实例归一化，去掉逐频带全局统计量，得到说话人无关的内容表示。
- **说话人嵌入**：拼接并归一化各频带的均值与标准差，作为训练无关的说话人表示。
- **AdaIN 音色重组**：用目标说话人统计量对内容做仿射变换，实现音色替换。
- **离线优先**：核心仅依赖 NumPy，WAV 读写走标准库；FFT 可选切换到 `torch.fft`，未安装时自动降级。
- **客观评价**：内置 MCD、SNR、对数谱距离、谱收敛度，以及基于说话人嵌入余弦相似度与 EER 的相似度评估。

### [voxhush](https://github.com/loganbail/voxhush) — 面向隐私保护的说话人匿名化

在尽量保留语言内容与可懂度的前提下，通过替换 / 扰动说话人音色来隐藏身份。纯 Python 参考实现，遵循「**分析—扰动—重建**」范式。

- **多种匿名化方法**，统一接口、可自由串联：`mcadams`（McAdams 系数 LPC 极点弯折，VoicePrivacy 基线思路）、`vtln`（频率弯折共振峰变换）、`pitch`（相位声码器变调）、`modulation`（谱包络扰动）。
- **隐私评测**：说话人嵌入 + ASV 打分、EER、全局可链接性 D_sys / D_max。
- **可懂度评测**：MCD、对数谱距离（LSD）、短时可懂度代理、对数梅尔包络相关。
- **零外部数据 + 纯 NumPy 内核**：STFT、LPC、相位声码器均自带实现，可离线跑通全部示例。

---

## 🛠️ 技术取向

- **可复现**：客观指标 + 可离线运行的示例，结论可被独立验证。
- **离线优先**：核心逻辑不依赖重型音频库或外部数据集，`pip install` 后即可运行。
- **工程规范**：完整类型标注、`ruff` / `mypy` 严格检查、CI 与较高的测试覆盖率。

## 🌱 正在做的事

- 深化内容与音色的解耦表示，让 VC 与匿名化共享更稳的底层表征。
- 完善隐私—可懂度权衡的量化评测，把两条主线放在同一评测框架下比较。

<sub>方向：语音转换（VC）与语音匿名化 · 内容/音色解耦 · 隐私保护 · 可复现、离线优先的开源实现</sub>
