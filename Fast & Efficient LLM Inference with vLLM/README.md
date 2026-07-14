# Fast & Efficient LLM Inference with vLLM

Notes and materials from the DeepLearning.AI short course **[Fast & Efficient LLM Inference with vLLM](https://www.deeplearning.ai/courses/fast-and-efficient-llm-inference-with-vllm)**, built in partnership with Red Hat and taught by Cedric Clyburn (Senior Developer Advocate, Red Hat).

Intermediate level · ~1h38m · 9 video lessons · 3 hands-on code labs · 1 graded quiz.

## What this course covers

Serving open-source LLMs efficiently comes down mostly to memory management. Model weights and the KV cache compete for the same GPU memory, and the KV cache keeps growing with every request served. This course walks through the full **optimize → deploy → benchmark** workflow on a real Qwen model:

1. **Compress** a full-precision model with LLM Compressor (GPTQ, W4A16 quantization).
2. **Serve** it efficiently with vLLM, using continuous batching, PagedAttention, and prefix caching.
3. **Benchmark** the deployment under load with GuideLLM and evaluate quality with lm-eval.

## Folder contents

| File | Description |
|---|---|
| `Fast_and_Efficient_LLM_Inference_with_vLLM_Course_Overview.docx` | Full written course overview and lesson-by-lesson deep dive (Word format), including code snippets and real results from the labs. |
| `Fast_and_Efficient_LLM_Inference_with_vLLM_Course_Overview.pdf` | PDF version of the same overview. |
| `Optimizing a Model with LLM Compressor_L4.ipynb` | Lesson 5 lab notebook — quantizing Qwen3-0.6B with LLM Compressor (GPTQ, W4A16), comparing model size and perplexity before/after. |
| `Serving LLMs Efficiently with vLLM - Part II_L6.ipynb` | Lesson 7 lab notebook — connecting to a live vLLM server, exploring logprobs, and observing continuous batching and prefix caching via live metrics. |
| `Measuring What Matters Benchmarking and Evaluation_L7.ipynb` | Lesson 8 lab notebook — benchmarking the vLLM deployment with GuideLLM and evaluating model quality with lm-eval. |

## Course outline

1. Introduction *(3 min)*
2. Why Efficient LLM Deployment Matters *(6 min)*
3. Inference & Memory Fundamentals *(14 min)*
4. LLM Optimization Fundamentals *(14 min)*
5. Optimizing a Model with LLM Compressor *(11 min, code lab)*
6. Serving LLMs Efficiently with vLLM — Part I *(10 min)*
7. Serving LLMs Efficiently with vLLM — Part II *(7 min, code lab)*
8. Measuring What Matters: Benchmarking and Evaluation *(15 min, code lab)*
9. Conclusion: Putting It All Together *(4 min)*

## Key results from the labs

- **Quantization (Lesson 5):** Qwen3-0.6B shrank from 1.41 GB (BF16) to 835.3 MB (W4A16) — a 42% size reduction — for an +8.1% perplexity increase (32.79 → 35.45 on WikiText-2).
- **Serving (Lesson 7):** 5 concurrent requests completed in 9.44s (~31.8 tokens/sec) via continuous batching; prefix cache queries jumped from 128 → 443 across 5 requests sharing a system prompt.
- **Benchmarking (Lesson 8):** GuideLLM measured ~54ms mean time-to-first-token and ~42ms inter-token latency; the published W4A16 model card shows 93–100% accuracy recovery across most benchmarks versus the base model.

## Tools used

- [LLM Compressor](https://github.com/vllm-project/llm-compressor) — post-training quantization (GPTQ, AWQ, W4A16, etc.)
- [vLLM](https://github.com/vllm-project/vllm) — high-throughput LLM serving engine with an OpenAI-compatible API
- [GuideLLM](https://github.com/vllm-project/guidellm) — load-testing and benchmarking for LLM deployments
- [lm-eval](https://github.com/EleutherAI/lm-evaluation-harness) — standardized model quality/accuracy evaluation

## Who should take this course

ML engineers, platform engineers, and developers who need to deploy open-source LLMs efficiently. Familiarity with Python and basic LLM concepts (tokens, inference, GPU usage) is recommended.

## Sources

- [Course landing page — DeepLearning.AI](https://www.deeplearning.ai/courses/fast-and-efficient-llm-inference-with-vllm)
- [Announcement blog — Red Hat Developer](https://developers.redhat.com/blog/2026/06/03/learn-optimize-deploy-and-benchmark-llms-vllm-new-free-course)
- [Announcement blog — vLLM Blog](https://vllm.ai/blog/2026-06-03-deeplearning-ai-vllm-course)
