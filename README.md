### Hi, I'm Edward 👋

CS undergrad at UC Irvine. I like making computation fast on the hardware it runs on, from
FPGA accelerators written in HLS to GPU inference for LLMs. I also work on machine learning
when data is messy and spread across sites, such as federated learning where some modalities
are missing. Either way, I measure results instead of assuming them.

#### Systems & hardware

| Project | What it is | Highlight |
|---|---|---|
| [**hls-gemm-accelerator**](https://github.com/Edwads-so/hls-gemm-accelerator) | 38 versions of a GEMM accelerator on a Zynq-7020 in Vitis HLS, each one a single change tested against a written prediction | **329×** fewer cycles than the baseline; found a tool-version regression and a false-PASS in co-simulation |
| [**TinyInfer**](https://github.com/Edwads-so/TinyInfer) | Single-GPU LLM inference engine for Qwen2.5 with its own forward pass, continuous batching and a paged KV cache | **4.3×** throughput from batching, every path checked token by token against Hugging Face |

#### Machine learning research

| Project | What it is | Highlight |
|---|---|---|
| [**A-PFPA**](https://github.com/Edwads-so/A-PFPA) | Federated vision–language learning for chest X-rays when hospitals hold different modalities (research prototype) | Frozen BioMedCLIP/PubMedBERT with ~0.6M trainable params per client, 14 disease prototypes, cross-missing consistency loss |
| [**TrackNet-promoted-version**](https://github.com/Edwads-so/TrackNet-promoted-version) | Lightweight, motion-aware TrackNetV3 variant for tracking small, fast objects in video | MaSA attention bottleneck **halves the parameters** (11.3M → 5.7M) for −0.4 pt validation accuracy |

#### Tools

C++ · Python · PyTorch · Vitis HLS · Hugging Face Transformers · Linux
