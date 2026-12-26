---
description: "Why ONNX Runtime is 4-5x faster than eager PyTorch for one row on a CPU, and why most of that gain is gone at 512 rows."
---

# ONNX Runtime vs PyTorch: It Depends on the Batch

ONNX Runtime scored one row 4-5x faster than PyTorch on a CPU. At 512 rows, it was only 1.3-1.4x faster. Most of the gain came from less work per call, not from faster math.

## In one minute

- Each call to a model has a **fixed cost**, for example Python code and operator dispatch. It is almost the same for one row and for many rows.
- With a small batch, the fixed cost is most of the time. With a large batch, the math is most of the time.
- ONNX Runtime has a much smaller fixed cost than eager PyTorch.
- **Test the batch size that you serve.** A result for one row does not tell you what happens at 512 rows.

## Where the time goes

A batch with zero rows runs the full call but has no rows to calculate. Its time is an estimate of the fixed cost.

<figure class="bars">
<figcaption>Median time to score one row, one CPU thread</figcaption>
<p class="key"><span><i class="main"></i>Fixed cost, measured with zero rows</span><span><i></i>Added by the first row</span></p>
<ul>
<li><span>PyTorch eager</span><div><i class=main style="--v:0.7125" title="Fixed cost: 57 µs"></i><i style="--v:0.2125" title="Added by the first row: 17 µs"></i><b>74 µs</b></div></li>
<li><span>torch.compile</span><div><i class=main style="--v:0.4375" title="Fixed cost: 35 µs"></i><i style="--v:0.225" title="Added by the first row: 18 µs"></i><b>53 µs</b></div></li>
<li><span>ONNX Runtime</span><div><i class=main style="--v:0.15" title="Fixed cost: 12 µs"></i><i style="--v:0.075" title="Added by the first row: 6 µs"></i><b>18 µs</b></div></li>
</ul>
</figure>

In eager PyTorch, 57 of the 74 µs were there with zero rows. That is about 77%.

## What happens with more rows

These are median times in µs on one thread. ONNX Runtime took 15 µs for one row in this test and 18 µs in the test above, because the order of the batch sizes was different. This is why the one-row gain is a range.

| Rows per call | PyTorch eager | torch.compile | ONNX Runtime | ONNX vs eager |
| --- | --- | --- | --- | --- |
| 1 | 76 | 55 | 15 | 5.0x |
| 32 | 100 | 79 | 29 | 3.4x |
| 128 | 153 | 116 | 71 | 2.2x |
| 512 | 393 | 295 | 274 | 1.4x |

With four threads and 512 rows, ONNX Runtime was no faster than eager PyTorch, and `torch.compile` was the fastest.

## A simple model of the cost

```text
time per call = fixed cost + rows x cost per row
```

The overhead test gives an average of 0.54 µs per row for eager PyTorch and 0.48 µs for ONNX Runtime.

| Rows per call | PyTorch eager | ONNX Runtime | Estimated gain |
| --- | --- | --- | --- |
| 1 | 57 + 0.54 = 58 µs | 12 + 0.48 = 12 µs | 4.6x |
| 512 | 57 + 276 = 333 µs | 12 + 246 = 258 µs | 1.3x |

The model is too simple for exact times. The measured time for one row was higher in both cases. But it shows why the gain gets smaller: the fixed cost stays the same, and the cost of the rows grows.

## What to do

- **You score one row or a few rows per call:** try ONNX Runtime. The gain can be large.
- **You score hundreds of rows per call:** compare it with `torch.compile` on your own hardware first.
- **You control the request:** send more rows per call. This spreads the fixed cost.

## Limits

- The model was a small DCN-V2 ranking model with untrained weights and random inputs. The test measures time, not ranking quality.
- The test used a shared cloud machine with 4 virtual CPUs. Other hardware can give different ratios.
- The times do not include feature lookup, the network, or parallel requests.

## Check yourself

<details>
<summary>Why does a batch with zero rows help you?</summary>
<p>It has no rows to calculate, so its time is an estimate of the fixed cost of each call.</p>
</details>
<details>
<summary>Why does the gain get smaller with more rows?</summary>
<p>ONNX Runtime saves mostly fixed cost. With more rows, the math is a larger part of the time, and its cost per row is similar in both.</p>
</details>
<details>
<summary>You serve 512 rows per call on four threads. Is ONNX Runtime the clear choice?</summary>
<p>No. In this test, torch.compile was faster. Test both on your hardware.</p>
</details>

## Code for this note

- [ONNX latency lab](https://github.com/DJ92/applied-ml/tree/main/serving-systems/01-onnx-latency-lab): all results, limits, and steps to reproduce

To serve an ONNX model from Java, see [ONNX Java Serving](onnx-java-serving.md).
