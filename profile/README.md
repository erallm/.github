<p align="center">
<a href="https://github.com/erallm/erallm">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-banner-dark.svg">
    <img alt="EraLLM: low-bit quantization, one checkpoint, native Rust runtime. Qwen4-35B-A3B 4.2bpw: 27.85 GiB, -5.38% mean KL vs UD-Q4_K_XL, 214.0 tok/s on RTX 4090." src="assets/hero-banner-light.svg" width="100%">
  </picture>
</a>
</p>

**Low-bit LLM quantization, one checkpoint format, and a native Rust runtime for NVIDIA CUDA and Apple Metal.**

<table>
  <tr>
    <td width="33%"><a href="https://huggingface.co/collections/erallm-dev/qwen4-35b-a3b-erallm-6b18bc2590b458908b93f589"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-disk-dark.svg"><img alt="27.85 GiB: Qwen4-35B-A3B at 4.2bpw, 7.77 GiB smaller than Unsloth UD-Q4_K_XL" src="assets/card-disk-light.svg" width="100%"></picture></a></td>
    <td width="33%"><a href="https://erallm.dev/#results"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-kl-dark.svg"><img alt="-5.38% mean KL vs Unsloth UD-Q4_K_XL over 530k tokens" src="assets/card-kl-light.svg" width="100%"></picture></a></td>
    <td width="33%"><a href="https://github.com/erallm/erallm"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-speed-dark.svg"><img alt="214.0 tok/s RTX 4090 decode at 18.62 GiB peak VRAM" src="assets/card-speed-light.svg" width="100%"></picture></a></td>
  </tr>
</table>

<a href="https://erallm.dev/#results"><img alt="Disk footprint against 530k-token mean KL divergence for EraLLM and baseline checkpoints of Qwen4-35B-A3B" src="https://erallm.dev/fig/pareto-frontier-1600.webp" width="100%"></a>

| Download | Disk | Mean KL vs BF16 | Fits |
|---|---:|---:|---|
| [**Qwen4-35B-A3B-EraLLM-4.2bpw**](https://huggingface.co/erallm-dev/Qwen4-35B-A3B-EraLLM-4.2bpw) | 27.85 GiB | 0.049016 | RTX 4090 · Mac >32 GB |
| [**Qwen4-35B-A3B-EraLLM-3.3bpw**](https://huggingface.co/erallm-dev/Qwen4-35B-A3B-EraLLM-3.3bpw) | 21.70 GiB | 0.079905 | RTX 4090 · Mac ≥32 GB |

**Code:** [erallm/erallm](https://github.com/erallm/erallm) · **Site:** [erallm.dev](https://erallm.dev) · **Checkpoints:** [huggingface.co/erallm-dev](https://huggingface.co/erallm-dev) · **Packages:** [crates.io](https://crates.io/crates/erallm) · [PyPI](https://pypi.org/project/erallm/) · [v0.1.3](https://github.com/erallm/erallm/releases/tag/v0.1.3) · Apache-2.0

<sub>KL over 530k tokens against BF16. RTX 4090 decode at a 512-token prompt. Task accuracy (EvalScope 1.15.1) pending.</sub>
