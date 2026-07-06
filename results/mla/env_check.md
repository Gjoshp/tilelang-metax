# MLA 环境检查记录

GPU: MetaX C500 16GB
平台: 模力方舟 C500 实例

当前进展:
1. mx-smi 可以识别 C500 GPU。
2. 已 Fork 官方 tilelang-metax 仓库。
3. 已创建本地工作分支 flashinfer-mla-work。
4. 当前主要问题是 PyTorch 版本与 metax torch2.4 相关包存在不匹配。

环境现象:
- flashinfer 版本为 metax3.0.0.3torch2.4。
- xformers、flash-attn 等包也为 torch2.4 适配版本。
- 当前 python 环境中 torch 显示为 2.12.1+cu130。
