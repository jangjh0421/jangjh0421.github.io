---
title: Title of the post
---

This file is a template. Files in _drafts are never published.
To publish a post, create a new file in the _posts folder named like
2026-12-06-my-title.md (date first, then the title in lowercase with dashes),
copy this file into it, and change the title above.

The post appears as a card on jaehyj.com/6 about a minute after you commit,
newest first. Its own address is jaehyj.com/6/my-title/.

Write normal paragraphs like this. Leave an empty line between paragraphs.

## A heading

Use **bold**, *italics*, `inline code`, and [links](https://example.com).

- Bulleted lists
- work like this

Numbered lists:

1. First
2. Second

Maths goes between double dollar signs. Inline: $$\hat{y} = \sigma(w^\top x + b)$$ in a sentence.

On its own line, with empty lines around it, it is shown as a block:

$$
\mathcal{L}(\theta) = -\frac{1}{N} \sum_{i=1}^{N} \left[ y_i \log p_i + (1 - y_i) \log (1 - p_i) \right]
$$

Code goes between three backticks, with the language after the first three:

```python
import torch

def accuracy(logits, labels):
    return (logits.argmax(dim=1) == labels).float().mean().item()
```

> A quote looks like this.

Images: put the file in a folder such as 6/images, then write
![What the image shows](/6/images/my-figure.png)
