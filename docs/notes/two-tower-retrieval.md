---
description: "Two-tower retrieval on real shopping clicks: why the loss matters more than the network, and when item co-occurrence is enough."
---

# Two-Tower Retrieval: Fix the Loss First

The same two-tower network found the right item for 14% of clicks with one loss, and for 84% with another. A simple count of items clicked together reached 82%.

## In one minute

- A store cannot run a large ranking model on every item. **Retrieval** first selects a short list, for example 100 items.
- A **two-tower model** turns the shopper's session into one vector and each item into another. Items with the closest vectors go on the list.
- The training loss decides if the model works. Two details matter most: a **temperature** and the **logQ correction**.
- Compare the model with **item co-occurrence** before you deploy it. In this study, co-occurrence was almost as good and much cheaper.

## How it works

<figure class="diagram">
<svg viewBox="0 0 360 300" role="img" aria-label="A session tower turns recent clicks into one vector. An item tower turns each item into one vector. The dot product of the two vectors gives a score, and the 100 highest scores are returned." fill="none" stroke="currentColor" stroke-width="1.5" font-size="14" text-anchor="middle">
<g><rect x="10" y="10" width="160" height="44" rx="6"/><rect x="190" y="10" width="160" height="44" rx="6"/>
<path d="M30 84h120l-24 50H54zM210 84h120l-24 50h-72z" stroke="var(--bar)" stroke-width="2"/>
<rect x="30" y="164" width="120" height="36" rx="6"/><rect x="210" y="164" width="120" height="36" rx="6"/>
<rect x="80" y="246" width="200" height="44" rx="6"/>
<path d="M90 54v26m-4-6 4 6 4-6M270 54v26m-4-6 4 6 4-6M90 134v26m-4-6 4 6 4-6M270 134v26m-4-6 4 6 4-6M90 200v20h90v22M270 200v20h-90m-4 16 4 6 4-6"/></g>
<g fill="currentColor" stroke="none"><text x="90" y="37">Recent clicks</text><text x="270" y="37">One item</text><text x="90" y="113">Session tower</text><text x="270" y="113">Item tower</text><text x="90" y="187">Vector</text><text x="270" y="187">Vector</text><text x="180" y="273">Dot product, top 100</text></g>
</svg>
</figure>

The two towers do not see each other's input. You can compute all item vectors before a request arrives. At request time, you compute one session vector and compare it with the item vectors.

## What the study measured

The task is to predict the next item that a shopper clicks. The data is YooChoose, a public set of clicks from one online store in 2014. The models trained on 26 days and were tested on the next 3 days, with 86,871 predictions.

<figure class="bars">
<figcaption>Right item in the top 100, out of 17,870 items</figcaption>
<ul>
<li><span>Two-tower: softmax, logQ correction</span><div><i class=main style="--v:0.8370000000000001" title="Two-tower: softmax, logQ correction: 83.7%"></i><b>83.7%</b></div></li>
<li><span>Two-tower: binary loss, temperature</span><div><i style="--v:0.8240000000000001" title="Two-tower: binary loss, temperature: 82.4%"></i><b>82.4%</b></div></li>
<li><span>Item co-occurrence</span><div><i style="--v:0.823" title="Item co-occurrence: 82.3%"></i><b>82.3%</b></div></li>
<li><span>Two-tower: in-batch softmax</span><div><i style="--v:0.7859999999999999" title="Two-tower: in-batch softmax: 78.6%"></i><b>78.6%</b></div></li>
<li><span>Matrix factorization</span><div><i style="--v:0.695" title="Matrix factorization: 69.5%"></i><b>69.5%</b></div></li>
<li><span>Popularity</span><div><i style="--v:0.40399999999999997" title="Popularity: 40.4%"></i><b>40.4%</b></div></li>
<li><span>Two-tower: binary loss, no temperature</span><div><i style="--v:0.14400000000000002" title="Two-tower: binary loss, no temperature: 14.4%"></i><b>14.4%</b></div></li>
</ul>
</figure>

Two-tower results are averages of three runs. All four two-tower rows use the same network. Only the loss is different.

## Why the temperature matters

The model normalizes both vectors, so each score is a cosine between -1 and 1. The binary loss passes the score through a sigmoid to get a probability. Look at the best and worst scores that are possible:

```python
import torch

for temperature in (1.0, 0.05):
    best = torch.sigmoid(torch.tensor(1.0) / temperature).item()
    worst = torch.sigmoid(torch.tensor(-1.0) / temperature).item()
    print(f"temperature {temperature}: best {best:.2f}, worst {worst:.2f}")

# temperature 1.0: best 0.73, worst 0.27
# temperature 0.05: best 1.00, worst 0.00
```

Without a temperature, a perfect match gets a probability of only 0.73. The model can never be confident, so the loss gives it a weak signal. In this study, that model was worse than a list of popular items.

## Why the logQ correction matters

In-batch softmax uses the other items in the batch as wrong answers. This is fast, but popular items are in more batches. They are used as wrong answers more often, so the model learns to score them too low.

The correction subtracts the log of each item's frequency from its score during training:

```text
training score = cosine / temperature - log(item frequency)
```

For an item in 1% of the training examples, the correction adds 4.6. For an item in 0.01%, it adds 9.2. This removes the effect of how often each item was sampled. Do not apply the correction when you serve the model.

In this study, the correction increased recall@100 from 78.6% to 83.7%.

## Which one to use

| | Item co-occurrence | Best two-tower |
| --- | --- | --- |
| Right item in the top 100 | 82.3% | 83.7% |
| Right item in the top 20 | 62.9% | 65.6% |
| Training time, 4 CPUs | About 2 seconds | About 110 seconds |
| Median time for one request, 1 CPU thread | 123 µs | 459 µs |

For this task, start with item co-occurrence. A two-tower model can use inputs that co-occurrence cannot, such as the text of a new item or a long user history. That can justify its cost, but this study did not test it.

## Limits

- The data is from one store, in one month of 2014. Sessions have no user identity.
- The settings had only light tuning. Better two-tower results may be possible.
- The time for one request is for Python code on a shared cloud machine. It does not include feature lookup or the network.

## Check yourself

<details>
<summary>Why can you compute the item vectors before a request arrives?</summary>
<p>The item tower uses only item data. It does not use the session.</p>
</details>
<details>
<summary>What goes wrong if you use cosine scores in a binary loss without a temperature?</summary>
<p>The highest possible probability is 0.73, so the model cannot separate good items from bad items clearly.</p>
</details>
<details>
<summary>Which items does in-batch softmax treat unfairly, and why?</summary>
<p>Popular items. They are in more batches, so they are used as wrong answers more often.</p>
</details>

## Sources

- [Sampling-Bias-Corrected Neural Modeling for Large Corpus Item Recommendations](https://research.google/pubs/sampling-bias-corrected-neural-modeling-for-large-corpus-item-recommendations/) (Yi et al., RecSys 2019): the logQ correction for two-tower models
- YooChoose clicks, from the RecSys Challenge 2015

## Code for this note

- [Two-tower candidate generation](https://github.com/DJ92/applied-ml/tree/main/recommendation-systems/01-two-tower-candidate-generation): all results, limits, and steps to reproduce
