### Hi, I'm Edward 👋

CS undergrad at UC Irvine. I like making computation fast on the hardware it runs on, from
FPGA accelerators written in HLS to GPU inference for LLMs, and I care about measuring
results rather than assuming them.

#### Selected projects

| Project | What it is | Highlight |
|---|---|---|
| [**hls-gemm-accelerator**](https://github.com/Edwads-so/hls-gemm-accelerator) | 38 versions of a GEMM accelerator on a Zynq-7020 in Vitis HLS, each one a single change tested against a written prediction | **329×** fewer cycles than the baseline; found a tool-version regression and a false-PASS in co-simulation |
| [**TinyInfer**](https://github.com/Edwads-so/TinyInfer) | Single-GPU LLM inference engine for Qwen2.5 with its own forward pass, continuous batching and a paged KV cache | **4.3×** throughput from batching, every path checked token by token against Hugging Face |
| [**TrackNet-promoted-version**](https://github.com/Edwads-so/TrackNet-promoted-version) | Lightweight, motion-aware TrackNetV3 variant for tracking small, fast objects in video | Depthwise-separable encoder, adaptive motion module, improved MaSA attention |

#### Tools

C++ · Python · PyTorch · Vitis HLS · Linux
