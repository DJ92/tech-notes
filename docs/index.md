---
description: "How ML and LLM systems work, with trade-offs, examples, and code. Notes by Dheeraj Joshi."
---

# Engineering Notes

How ML and LLM systems work, with the trade-offs, examples, and code. By [Dheeraj Joshi](about.md).

## Start here

- **[Two-Tower Retrieval](notes/two-tower-retrieval.md)**: a study on real shopping clicks. The loss mattered more than the network.
- **[LLM Evaluation](notes/llm-evaluation.md)**: automated metrics, LLM judges, and how to check a judge before you trust it.
- **[Long-Context LLMs](notes/long-context-llms.md)**: when to use memory, retrieval, or both.

## LLMs

- [Transformer Architecture](notes/transformer-architecture.md): self-attention, positional encodings, and modern variants such as RoPE.
- [LLM Pre-training](notes/llm-pretraining.md): causal and masked objectives, warmup schedules, and scaling laws.
- [RLHF vs DPO](notes/alignment-rlhf-dpo.md): reward modeling, PPO, and direct preference optimization.
- [LoRA and Quantization](notes/peft-lora-quantization.md): LoRA, 8-bit and 4-bit weights, and QLoRA.
- [Long-Context LLMs](notes/long-context-llms.md): memory, retrieval, hybrids, and the "lost in the middle" problem.
- [LLM Evaluation](notes/llm-evaluation.md): metrics beyond BLEU, LLM judges, and evaluation cost.

## Agents

- [Agent Sandbox](notes/agent-sandbox.md): containing a coding agent that builds untrusted pull requests, and five attacks the tests missed.
- [AI SDLC](notes/ai-sdlc.md): rules, skills, product documents, and MCP as context for coding agents.

## ML Systems

- [Two-Tower Retrieval](notes/two-tower-retrieval.md): temperature, logQ correction, and when item co-occurrence is enough.
- [ONNX vs PyTorch Latency](notes/onnx-vs-pytorch-latency.md): why the gain depends on the batch size.
- [System Designs](notes/system-designs.md): news feed ranking and a commerce recommendation stack.
- [MLflow on Cloud Run](notes/mlflow-cloud-run.md): serverless experiment tracking and a model registry.
- [ONNX Java Serving](notes/onnx-java-serving.md): CPU and GPU inference in Java.

## Engineering

- [Cloud Cheatsheet](notes/cloud-cheatsheet.md): matching AWS, GCP, and Azure services for ML systems.
- [Zsh Setup](notes/zsh-setup.md): a macOS terminal setup.
