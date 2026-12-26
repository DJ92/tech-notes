---
description: "Two written ML system designs: news feed ranking and a commerce recommendation stack."
---

# ML System Designs

Two written designs for ranking and recommendation systems. The full documents are on GitHub. Their scale and latency figures are design targets, not measured results.

## Commerce recommendation stack

How to connect candidate generation, a deep ranking model, online features, and ONNX serving in one request path. Two-tower retrieval selects a few hundred products, and a DCN-style model ranks them. The design also covers fallbacks, monitoring, and rollout.

- **Target:** p99 latency under 100 ms for retrieval and ranking together
- **Read it:** [Commerce recommendation stack](https://github.com/DJ92/ml-system-design/blob/main/designs/02-commerce-recommendation-stack.md)
- **Related notes:** [Two-Tower Retrieval](two-tower-retrieval.md) and [ONNX vs PyTorch Latency](onnx-vs-pytorch-latency.md)

## News feed ranking

How to select about 1,000 posts for each request, rank them, and then adjust the order for diversity. The design covers features, training, serving, A/B tests, and trade-offs.

- **Target:** 100M+ daily users, with p99 latency under 100 ms
- **Read it:** [News feed ranking](https://github.com/DJ92/ml-system-design/blob/main/designs/01-newsfeed-ranking.md)
