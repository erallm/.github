<p align="center">
<a href="https://github.com/erallm/erallm">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-banner-dark.svg">
    <img alt="EraLLM: low-bit quantization, one checkpoint, native Rust runtime. Qwen4-35B-A3B 4.2bpw (v2): 27.85 GiB, -5.2% Public 530k KL vs Unsloth UD-Q4_K_XL, 213.7 tok/s on RTX 4090." src="assets/hero-banner-light.svg" width="100%">
  </picture>
</a>
</p>

**Low-bit LLM quantization, one checkpoint format, and a native Rust runtime for NVIDIA CUDA and Apple Metal (`erallm >= v0.1.5` required for v2 checkpoints; latest `v0.2.0`).**

<table>
  <tr>
    <td width="33%"><a href="https://huggingface.co/collections/erallm-dev/qwen4-35b-a3b-erallm-6b18bc2590b458908b93f589"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-disk-dark.svg"><img alt="27.85 GiB: Qwen4-35B-A3B at 4.2bpw (v2), 5.91 GiB smaller than Unsloth UD-Q4_K_XL" src="assets/card-disk-light.svg" width="100%"></picture></a></td>
    <td width="33%"><a href="https://erallm.dev/#results"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-kl-dark.svg"><img alt="-5.2% Public 530k full-vocab FP64 KL vs Unsloth UD-Q4_K_XL (+6.5% Chat 152i macro)" src="assets/card-kl-light.svg" width="100%"></picture></a></td>
    <td width="33%"><a href="https://github.com/erallm/erallm"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-speed-dark.svg"><img alt="213.7 tok/s RTX 4090 decode at 19.11 GiB peak VRAM (erallm v0.2.0)" src="assets/card-speed-light.svg" width="100%"></picture></a></td>
  </tr>
</table>

<a href="https://erallm.dev/#results"><img alt="Disk footprint against full-vocabulary FP64 Public 530k KL divergence for EraLLM v2 and matched baseline checkpoints of Qwen4-35B-A3B" src="https://erallm.dev/fig/pareto-frontier-1600.webp" width="100%"></a>

| Download (v2) | Disk | Public 530k KL | Chat 152i macro KL | Fits |
|---|---:|---:|---:|---|
| [**Qwen4-35B-A3B-EraLLM-3.3bpw**](https://huggingface.co/erallm-dev/Qwen4-35B-A3B-EraLLM-3.3bpw) | 21.70 GiB | 0.082364 | 0.069777 | RTX 4090 (15.62 GiB) · Mac 32 GB (23.1 GiB RSS ‡) |
| [**Qwen4-35B-A3B-EraLLM-4.2bpw**](https://huggingface.co/erallm-dev/Qwen4-35B-A3B-EraLLM-4.2bpw) | 27.85 GiB | 0.047462 | 0.035512 | RTX 4090 (19.11 GiB) · Mac >32 GB (29.0 GiB RSS ‡) |
| [**Qwen4-35B-A3B-EraLLM-6.1bpw**](https://huggingface.co/erallm-dev/Qwen4-35B-A3B-EraLLM-6.1bpw) | 40.33 GiB | 0.026333 | 0.017965 | >24 GiB VRAM (single 24 GB GPU unsupported; >=32 GB GPU / >=64 GB Mac, v2 Metal pending) |

**Code:** [erallm/erallm](https://github.com/erallm/erallm) · **Site:** [erallm.dev](https://erallm.dev) · **Checkpoints:** [huggingface.co/erallm-dev](https://huggingface.co/erallm-dev) · **Packages:** [crates.io](https://crates.io/crates/erallm) · [PyPI](https://pypi.org/project/erallm/) · [v0.2.0](https://github.com/erallm/erallm/releases/tag/v0.2.0) · Apache-2.0

<sub>All three published v2 checkpoints require <code>erallm &gt;= v0.1.5</code> (latest <code>v0.2.0</code>). Full-vocab FP64 KL vs <code>base_fp32</code> (<code>TF32=off</code>, Hard Top-8) on Public 530k and Chat 152i macro; on Chat macro, <code>4.2bpw</code> trails Unsloth <code>UD-Q4_K_XL</code> by +6.5% while 5.91 GiB smaller. RTX 4090 measured on <code>erallm v0.2.0</code> (<code>3bac096</code>), 512-token prompt, <code>--speculative off</code>; <code>6.1bpw</code> passes <code>erallm check</code> and is capacity-only on 24 GiB GPUs (25.86 GiB non-PLE shards). ‡ Apple M4 Max RSS comes from prior v1 same-size-class checkpoints; v2 Metal re-benchmark pending. Task accuracy (EvalScope 1.15.1) pending.</sub>
