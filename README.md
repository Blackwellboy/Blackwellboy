[![Blackwellboy](https://blackwellboy.github.io/blackwellboy-1400.jpg)](https://blackwellboy.github.io)

# I design and build the engine work that makes large AI models run fast

GPU kernels, speculative decoding, multi-node networking, caching and quantization: I design it, build it and measure it, and my code is merged in engines other people use. I also have hands-on data-centre experience with B200 and B300 systems and NVL72 racks. I publish the results with their settings, including the ones that lose.

**[Website](https://blackwellboy.github.io)** · **[Send hardware for testing](https://blackwellboy.github.io/hardware.html)** · **[Hugging Face](https://huggingface.co/BlackwellBoy)** · **[X](https://x.com/Blackwellboy)**

## Highlights

- **1st of 9 on the two-Spark DeepSeek-V4.1-Flash board** of [SparkModelBench](https://enntity.github.io/sparkmodelbench/), 78.1 of 100 on 27 December 2026, with [Ocean's 12](https://github.com/Blackwellboy/dsv41-1214-oceans12-be) and its lossy speed mode on; [conditions here](https://blackwellboy.github.io/work.html#oceans12).
- **3rd of 10 on the four-Spark board**, 94.6 of 100 on the same day, after 1st place on 22 December. It was a bench build that isn't released; [conditions here](https://blackwellboy.github.io/work.html#oceans14-board).
- **248 pull requests merged in other people's projects** (27 December 2026), 190 of them in [janght-cuda](https://github.com/jjang-ai/janght-cuda), 31 in [jangq](https://github.com/jjang-ai/jangq), 7 in [ALDRISE](https://github.com/Aldrise/aldrise-qwen4-spark) and 7 in [TensorFold](https://github.com/bertholomus/TensorFold). [What they changed](https://blackwellboy.github.io/engines.html).
- **753 tok/s writing code on one RTX 5090** with [Optimus Crime](https://github.com/Blackwellboy/qwen4-optimus-crime): one user, greedy, thinking off.
- **[Model Serving Minefield](https://github.com/Blackwellboy/model-serving-minefield)**, a public registry of faults that make a good model look broken or a bad benchmark look good. ![GitHub stars](https://img.shields.io/github/stars/Blackwellboy/model-serving-minefield?style=social)

## Builds you can run

| Build | Model | Hardware | Engine |
|---|---|---|---|
| [Ocean's 14](https://github.com/Blackwellboy/dsv41-1214-oceans14-be) | DeepSeek-V4.1-Flash | 4× DGX Spark | ALDRISE DSV41 |
| [Ocean's 12](https://github.com/Blackwellboy/dsv41-1214-oceans12-be) | DeepSeek-V4.1-Flash | 2× DGX Spark | janght-cuda |
| [Optimus Crime](https://github.com/Blackwellboy/qwen4-optimus-crime) | Qwen4-35B-A3B | RTX 5090 | qwengine |
| [The Italian Job](https://github.com/Blackwellboy/qwen4-the-italian-job-release) | Qwen4-35B-A3B | 1× DGX Spark | ALDRISE V8.1 |
| [Swift Getaway](https://github.com/Blackwellboy/qwen4-swift-getaway-release) | Qwen4-35B-A3B | 1× DGX Spark | ALDRISE V5.9.2 |
| [BE two-Spark](https://github.com/Blackwellboy/qwen4-be-spark-tp2) | Qwen4-35B-A3B | 2× DGX Spark | vLLM |

Several builds use community fine-tunes with fewer refusals. Each repository names its weights, their licence and the engine's author.

## Studies and tools

- [qwen38-27b-is-not-one-number](https://github.com/Blackwellboy/qwen38-27b-is-not-one-number): one model across engines and quants on an RTX 5090 and three Sparks
- [laguna-s21-lab](https://github.com/Blackwellboy/laguna-s21-lab): tuning sweep, 12-hour soak and controlled reasoning studies, with raw data
- [MiniMax-M3 on the stock driver](https://github.com/Blackwellboy/MiniMax-M3-2x-DGX-Spark-stock-driver): a 428B model on two Sparks, and the driver trap on the way
- [hermes-minefield](https://github.com/Blackwellboy/hermes-minefield): the Minefield checks inside Hermes Agent
- [hf-vanished](https://github.com/Blackwellboy/hf-vanished): tracks models that disappear from Hugging Face
- [little-chits](https://github.com/Blackwellboy/little-chits): a small civilisation run by any LLM you plug in

## Hardware companies

I'm looking for companies to send me GPUs, AI workstations, 200G networking, fast storage and cooling to review and test on large models. You get public results, a setup others can copy and a clear report of what breaks. You see the findings before they go up, and every write-up says who sent the hardware. **[How it works](https://blackwellboy.github.io/hardware.html)**.
