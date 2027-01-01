[![Blackwellboy](https://blackwellboy.github.io/blackwellboy-1400.jpg)](https://blackwellboy.github.io)

# Co-founder of BloodEngine. I build inference engines for large AI models.

GPU kernels, quantization, speculative decoding and multi-node serving, from a single graphics card to a cluster. I have hands-on data-centre experience with B200 and B300 systems and NVL72 racks.

**[Website](https://blackwellboy.github.io)** · **[BloodEngine](https://github.com/jjang-ai/bloodengine)** · **[Hugging Face](https://huggingface.co/BlackwellBoy)** · **[X](https://x.com/Blackwellboy)**

![merged pull requests](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fblackwellboy.github.io%2Fstats.json&query=%24.prs.TOTAL&label=merged%20pull%20requests&color=f0a92e)

## Main projects

| Project | Role | Merged | My work |
|---|---|---|---|
| [BloodEngine](https://github.com/jjang-ai/bloodengine) | Co-founder | ![merged](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fblackwellboy.github.io%2Fstats.json&query=%24.prs.BLOODENGINE&label=merged&color=f0a92e) | Native inference engine in the Blood language for Apple Silicon, DGX Spark and NVIDIA Blackwell. I work mainly on the DGX Spark engine |
| [janght-cuda](https://github.com/jjang-ai/janght-cuda) | Co-author | ![merged](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fblackwellboy.github.io%2Fstats.json&query=%24.prs.JANGHT&label=merged&color=f0a92e) | CUDA engine for very large models: kernels, drafting, multi-Spark serving and API servers |
| [jangq](https://github.com/jjang-ai/jangq) | Contributor | ![merged](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fblackwellboy.github.io%2Fstats.json&query=%24.prs.JANGQ&label=merged&color=f0a92e) | Quantization toolkit: calibration, conversion and pruning |
| [Model Serving Minefield](https://github.com/Blackwellboy/model-serving-minefield) | Author | | Public registry of faults that make a good model look broken or a bad benchmark look good |

I also have merged work in [ALDRISE](https://github.com/Aldrise/aldrise-qwen4-spark), [TensorFold](https://github.com/bertholomus/TensorFold) and others. [All engine work, with measured gains](https://blackwellboy.github.io/engines.html).

## Builds you can run

| Build | Model | Needs | Engine |
|---|---|---|---|
| [Ling 3.3 Vector Zero](https://github.com/Blackwellboy/Ling-3.3-Uncensored-TP1-Vector-Zero) | Ling-3.3-flash | DGX Spark | janght-cuda |
| [Ocean's 11](https://github.com/Blackwellboy/dsv41-1214-oceans11-be) | DeepSeek-V4.1-Flash | DGX Spark | janght-cuda |
| [Ocean's 12](https://github.com/Blackwellboy/dsv41-1214-oceans12-be) | DeepSeek-V4.1-Flash | 2 DGX Sparks | janght-cuda |
| [Ocean's 14](https://github.com/Blackwellboy/dsv41-1214-oceans14-be) | DeepSeek-V4.1-Flash | 4 DGX Sparks | ALDRISE DSV41 |
| [Optimus Crime](https://github.com/Blackwellboy/qwen4-optimus-crime) | Qwen4-35B-A3B | RTX 5090 | qwengine |
| [Swift Getaway](https://github.com/Blackwellboy/qwen4-swift-getaway-release) | Qwen4-35B-A3B | DGX Spark | ALDRISE V8.3.2 |
| [The Italian Job](https://github.com/Blackwellboy/qwen4-the-italian-job-release) | Qwen4-35B-A3B | DGX Spark | ALDRISE V8.1 |
| [BE two-Spark](https://github.com/Blackwellboy/qwen4-be-spark-tp2) | Qwen4-35B-A3B | 2 DGX Sparks | vLLM |

Several builds use community fine-tunes with fewer refusals. Each repository names its weights, their licence and the engine's author. [Current benchmark standings](https://blackwellboy.github.io/work.html#standings).

## Studies and tools

- [qwen38-27b-is-not-one-number](https://github.com/Blackwellboy/qwen38-27b-is-not-one-number): one model across engines and quants on RTX 5090 and DGX Spark
- [laguna-s21-lab](https://github.com/Blackwellboy/laguna-s21-lab): tuning sweep, 12-hour soak and controlled reasoning studies, with raw data
- [MiniMax-M3 on the stock driver](https://github.com/Blackwellboy/MiniMax-M3-2x-DGX-Spark-stock-driver): a 428B model on DGX Spark, and the driver trap on the way
- [hermes-minefield](https://github.com/Blackwellboy/hermes-minefield): the Minefield checks inside Hermes Agent
- [hf-vanished](https://github.com/Blackwellboy/hf-vanished): tracks models that disappear from Hugging Face
- [little-chits](https://github.com/Blackwellboy/little-chits): a small civilisation run by any LLM you plug in

## Hardware

I work with DGX Spark, RTX 5090, RTX 3090 and Apple Silicon (MLX), and B200 and B300 systems in the data centre.

I also test GPUs, AI workstations, networking, storage and cooling on large models and publish the results with their settings. **[How it works](https://blackwellboy.github.io/hardware.html)**.

## Support

My public builds, tools and results are free. If they help you, you can support the work through **[GitHub Sponsors](https://github.com/sponsors/Blackwellboy)** or **[Buy Me a Coffee](https://buymeacoffee.com/blackwellboy)**. [What support pays for](https://blackwellboy.github.io/support.html).
