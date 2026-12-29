---
title: "QLoRA Fine-Tuning on a Constrained GPU: A Practical Guide (and the Dependency Hell Nobody Warns You About)"
date: 2026-11-30
draft: true
tags: ["ai", "llm", "fine-tuning", "qlora", "pytorch", "machine-learning", "python"]
description: "You don't need an H100 to fine-tune a small LLM — a 4 GB GPU will do it with QLoRA. The training is the easy part; getting a working environment on older hardware is the real fight. Here's the exact, working version matrix, the memory-frugal config, and the mistakes to skip."
showToc: true
---

Here's the thing nobody tells you about fine-tuning your first model: the training works on the first real try. It's getting to the point where you *can* run the training that eats your afternoon.

I set out to QLoRA-fine-tune a small LLM on a deliberately constrained setup — a single **4 GB** GPU, and an older one at that (NVIDIA Pascal, compute capability 6.1). The goal was modest and clear: take a 0.5B base model, teach it a custom identity with a handful of examples, and prove the full fine-tuning pipeline runs end to end. It did — the loss dropped cleanly from 5.1 to 0.06, and the model learned exactly what I taught it.

But the actual training script was about 20 lines and ran in one go. The part that took real work — five version downgrades and a dependency conflict pip's resolver flatly cannot solve — was **making the environment exist at all.** This post is the practical guide I wish I'd had: the working version matrix, the memory-frugal config for a tiny GPU, and the specific walls so you can walk past them.

If you've been intimidated by fine-tuning, the real message is this: the ML part is more approachable than you think. The environment part is where you'll actually spend your time — so let's make that part fast.

## What QLoRA actually is (in one paragraph)

Fine-tuning normally means adjusting a model's billions of weights — enormous memory. **LoRA** sidesteps that: freeze the whole base model, and train a small set of "adapter" weights bolted onto it (often <2% of the parameters). **QLoRA** adds one more trick: load the frozen base model in **4-bit** quantization, slashing its memory footprint, while the small adapters train in higher precision. The combination is what lets a multi-hundred-million (or even multi-billion) parameter model fine-tune on a consumer GPU. On my 4 GB card, a 0.5B model in 4-bit plus LoRA adapters fit with room to train.

The ceiling is real and worth stating up front: **a 4 GB GPU realistically trains ~0.5B models with QLoRA.** Training needs roughly 3–4× the memory of inference (gradients, optimizer state, activations), so the 7B or 14B models you can happily *run* for inference on the same card are out of reach for *training*. Scale your ambitions to your VRAM.

## The real obstacle: the dependency matrix

Here's the trap. The modern ML stack — PyTorch, transformers, PEFT, TRL, bitsandbytes — assumes current GPUs and current library versions. The moment your hardware is a generation or two old, the newest-everything defaults break, and they break in ways that *look* like they're working until they don't.

The clearest example: after a clean install, `torch.cuda.is_available()` returned `True`. Looks fine. But any real operation failed, because the installed PyTorch had **no compiled kernels for my GPU's architecture** — it shipped kernels for newer cards only. `is_available()` sees the device; it does not promise there's code that can run on it. The only honest test is to run a real GPU operation:

```python
import torch
x = torch.randn(1000, 1000, device="cuda")
y = (x @ x).sum().item()   # a REAL op — fails loudly if kernels are missing
print("GPU matmul OK")
```

That single check — a real matmul, not `is_available()` — would have saved me the first hour. **Lesson one: never trust `cuda.is_available()` alone on older hardware. Run a real op.**

From there it cascaded. Each fix exposed the next conflict, because the libraries all have interlocking version requirements:

- Newer **transformers** requires PyTorch ≥ 2.6 — but the PyTorch versions that still ship kernels for older GPUs are 2.4.x. So transformers silently *disabled* its PyTorch integration ("PyTorch was not found") and everything downstream collapsed.
- **TRL** pinned `numpy < 2.0`. But the **pyarrow** that `datasets` pulled in required `numpy >= 2.0`. A direct, mutually-exclusive conflict — pip's resolver cannot satisfy both at those versions.

The resolution to that last one is the generally-useful trick: when two packages demand incompatible versions of a shared dependency, **pin the *older* version of the thing in the middle.** An older pyarrow (15.x) is happy with numpy 1.26, which is also what TRL wants. Conflict gone. (The nuclear option, if a library is only needed for something trivial, is to drop it — I only used `datasets` to wrap a handful of examples; that's replaceable with plain Python.)

## The working version matrix

This is the payload of the post. After five pins, here is a **mutually-coherent stack** that fine-tunes on an older/constrained CUDA GPU (Pascal, CC 6.1), run inside a PyTorch CUDA container:

```
torch==2.4.1+cu121        # last line that ships kernels for older (Pascal-era) GPUs
transformers==4.44.2      # newer needs torch>=2.6; this pairs with torch 2.4
peft==0.12.0
trl==0.9.6
accelerate==0.34.2
bitsandbytes==0.43.3      # 4-bit that still supports the older arch; newer may drop it
numpy==1.26.4             # TRL needs <2.0
pyarrow==15.0.2           # old enough to accept numpy 1.26 (resolves the datasets conflict)
```

Install order matters a little (torch first, pinned; then the ML libs; then fix numpy/pyarrow last). Two verification gates to run before you waste time on a training run:

```python
# 1. Real GPU op (not just is_available)
import torch; print((torch.randn(1000,1000,device="cuda") @ torch.randn(1000,1000,device="cuda")).sum().item())

# 2. bitsandbytes 4-bit actually runs on this GPU
import torch; from bitsandbytes.nn import Linear4bit
layer = Linear4bit(64, 64, bias=False).cuda()
print(layer(torch.randn(1, 64, device="cuda", dtype=torch.float16)).shape)
```

If both pass, you're clear to train. If bitsandbytes fails on step 2, it's the next thing to downgrade — its support for older architectures drops in newer releases, same pattern as PyTorch.

(Note: exact versions will drift over time. The *lesson* is durable even as the numbers change: match the whole stack to the oldest-required pin, which on constrained/older hardware is almost always PyTorch's GPU-kernel support.)

## The memory-frugal training config

Once the environment exists, the training is almost anticlimactic. The config choices that keep a 0.5B QLoRA inside 4 GB:

- **4-bit base** via `BitsAndBytesConfig(load_in_4bit=True, bnb_4bit_quant_type="nf4", bnb_4bit_use_double_quant=True)` — the single biggest memory saver.
- **LoRA adapters** on the projection layers (`r=16`), ~1.75% trainable params.
- **`per_device_train_batch_size=1`** with **gradient accumulation** to get an effective larger batch without the memory of one.
- **`gradient_checkpointing=True`** — trades compute for memory by recomputing activations instead of storing them.
- **`optim="paged_adamw_8bit"`** — an 8-bit optimizer that offloads to CPU RAM under pressure, avoiding OOM.
- **`fp16=True`**, modest `max_seq_length` (256).

That's it. With those, a 0.5B model trained comfortably; the GPU's VRAM was the binding constraint and these settings kept it in budget.

## A lesson that applies beyond the environment: under-training is real

One genuinely instructive result. My first attempt (small adapter rank, 3 epochs, 3 examples) drove the loss down to a respectable 0.23 — and only *partially* worked. The model picked up the *style* of what I taught it but not the *fact*; it still reverted to its base identity on the key question. The loss looked fine; the behavior was half-changed.

The fix wasn't more cleverness — it was more *signal*: a higher adapter rank, more epochs, and more varied examples (including ones that explicitly contradicted the base behavior). The second run drove loss to 0.06 and fully imprinted the new behavior.

Two takeaways worth carrying into any fine-tune:

- **A falling loss is necessary but not sufficient.** Always verify with a concrete before/after: run the base model and the fine-tuned model on the same prompt and compare the actual outputs. Loss can drop while behavior only partially shifts.
- **Watch where the loss *plateaus*.** In my second run the loss flattened around epoch 5 and the remaining epochs just locked it in. The plateau tells you when you've extracted what the data has to teach — a far better stopping signal than a fixed epoch count.

## The honest bottom line

Fine-tuning a small model is genuinely accessible — you do not need a datacenter GPU to learn how the whole pipeline works, and the hands-on understanding you get from doing it once is worth far more than reading about it. A 4 GB card and an afternoon is enough.

But set your expectations in the right place: the model and the training loop are the easy, well-trodden part. The friction — the part that separates "I read about fine-tuning" from "I've actually done it" — is almost entirely in assembling a coherent environment on hardware the ecosystem has moved past. That's not a glamorous skill, but it's the real one. The teams and engineers who get these things working aren't the ones who know the fanciest technique. They're the ones who can methodically resolve a dependency graph that the tooling itself can't, verify each layer with a real test instead of a reassuring-but-empty signal, and keep going until the matmul finally runs.

Pin the matrix above, run the two verification gates, keep your model small, and you'll be past the hard part and watching a loss curve drop in less time than it took me.
