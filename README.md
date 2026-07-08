## Qin Muyan · 秦沐言

华中科技大学 · 语音转换与语音匿名化 —— 都是在动「音色」，一个换、一个藏。

**换音色** → [voxmorph](https://github.com/loganbail/voxmorph)
任意到任意零样本语音转换：内容与音色解耦，把 A 说的话用 B 的音色说出来。

**藏身份** → [voxhush](https://github.com/loganbail/voxhush)
面向隐私的语音匿名化：替换 / 扰动音色以隐藏说话人身份，同时保留语言内容与可懂度。

核心都是 **内容与音色的解耦**：留住「说了什么」，改变「谁在说」。

纯 NumPy / SciPy 内核，无 GPU、无网络也能跑核心与单测。离线优先，CI 全绿。
