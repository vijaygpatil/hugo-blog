---
title: "The Hard Part of Building With LLMs Isn't the Model — It's the Guardrail"
date: 2026-11-29
draft: true
tags: ["ai", "llm", "engineering", "rag", "python", "production-ai"]
description: "An LLM asked to match things will almost always match — confidently, plausibly, and sometimes wrongly. The real engineering isn't the prompt; it's the deterministic check that decides when NOT to trust the model. A measured case study that went from 84% to effectively 100% accuracy by shrinking the LLM's authority, not expanding it."
showToc: true
---

I'll start with the failure, because it's the whole point.

I built a small tool with a simple job: take a list of songs and find each one in a music library of ~6,800 tracks. A local LLM would do the matching — reconciling messy, inconsistent names against the library's equally messy tags. The kind of fuzzy, human-ish matching LLMs are supposed to be good at.

The first version reported **13 matches out of 13**. I was impressed for about thirty seconds — until I checked them. **Five were wrong.** Not subtly wrong. One requested song had been matched to a completely different track by the same artist. The real song simply wasn't in the library, so the keyword search had handed the model a list of *other* songs by that artist, and the model — asked "which of these matches?" — dutifully picked one.

It would not say "none of these."

That single behavior is the most important thing I've learned building with LLMs this year, and it generalizes far beyond music: **an LLM asked to produce an answer will almost always produce one — confident, plausible, and sometimes wrong.** The failure mode isn't that it errs. It's that it errs *convincingly*, which is the worst kind, because the output looks correct until someone audits it.

This post is about the discipline that fixes that. The example is a music matcher, but the lesson is about any system where an LLM's output feeds something that matters.

## Why "just prompt it better" doesn't work

My first instinct was the wrong one, and I suspect it's a common one: fix it in the prompt. I told the model, explicitly, "the title must genuinely be the same song — same artist is not enough — if there's no real match, return NONE, do not force a match."

It still forced matches.

This is not a prompt-quality problem, and no amount of prompt-whispering reliably solves it. An instruction-tuned model is optimized to be *helpful*, and "I couldn't find it" does not feel helpful to it. Asked to choose, it chooses. Told it may decline, it still leans hard toward answering, because declining feels like failing the task. You can reduce the tendency with careful prompting; you cannot eliminate it. Treating the prompt as your safety mechanism means your correctness depends on the model's mood.

The fix had to be architectural: **stop letting the model be the final authority on whether its own answer is correct.**

## The pattern: the LLM proposes, deterministic code decides

The design that worked inverts the trust relationship. The LLM is allowed to *suggest* an answer. Plain, boring, deterministic code decides whether to *accept* it. Three layers made the matcher trustworthy — and each one is a general technique, not a music-specific trick.

### 1. Give the model a good candidate set (classic retrieval beats cleverness)

The first bug wasn't the model at all — it was what I fed it. Searching for a song built from common words ("duniya," which appeared in 48 tracks) buried the real match under dozens of songs that merely shared a frequent word. The distinctive word in the title ("rakhwale," in only 2 tracks) was the signal, and it was getting drowned out.

The fix is textbook information retrieval: **weight candidates by how rare their matched terms are.** A term that returns 2 results is gold; a term that returns 48 is noise. This is TF-IDF logic, and it did more for accuracy than any prompt change. The lesson: before reaching for the model to be clever, make sure the *retrieval* feeding it isn't the actual bottleneck. Most "the LLM got it wrong" failures are really "the LLM never saw the right option."

### 2. Verify the model's answer with code it can't argue with

This is the layer that makes the whole thing trustworthy. After the LLM returns a choice, code checks whether that choice *actually* shares enough distinctive content with the request — stopwords and formatting noise stripped out first. If the overlap isn't there, the match is rejected, no matter how confident the model was.

This is what caught the convincing-but-wrong matches. When the model matched a request to a track that shared only a single throwaway word, the gate threw it out. The model's confidence was irrelevant; the code had the final say. **The verification doesn't need to be smart — it needs to be deterministic.** A dumb, reliable check that the model cannot talk its way past is worth more than a clever one the model influences.

### 3. Let code handle the clear cases without the model at all

Here's the part that surprised me: once the retrieval was good, **the model's role shrank dramatically.** When a rare, distinctive term matched exactly and passed the verification gate, the code just accepted it — and never called the LLM. On the real test, the large majority of matches resolved this way, deterministically, with the model only consulted for the genuinely ambiguous middle cases.

That is the actual shape of a robust LLM system: *use the model only where deterministic logic can't decide, and even then, check it.* The magic isn't the model doing everything. The magic is knowing exactly how little to trust it with.

## The result: from 84% to effectively 100%, by removing certainty

I tested the finished matcher on a real 106-song list.

The first run matched 89. When I checked the 17 misses, most were false negatives — songs that *were* in the library but got buried by the common-word problem. Fixing the retrieval (and a gate bug that made single-distinctive-word titles impossible to match) took it to 105 of 106. The one remaining "miss" turned out to be correct: it was a duplicate the tool rightly declined to invent rather than force a wrong match.

So: **effectively 100% of what actually existed, with zero false positives.** And — this is the part that matters — the misses it *does* report are now trustworthy. "Not found" is a real answer. Getting the model to reliably *say* "not found" was the entire project.

That reframes what "better" even means. The naive version scored 13/13 and was dangerous. The disciplined version scores lower on paper in some runs — because it *admits* what it can't do — and is actually usable. **An honest system that declines is worth more than a confident one that fabricates.**

## What transfers to your work

Strip away the music and this is a checklist for anyone putting an LLM in front of something that matters:

- **An LLM asked to answer will answer.** Design for that. Never make the prompt your safety mechanism — the model's willingness to decline is not reliable enough to depend on.
- **Verify the output in deterministic code.** The LLM proposes; code with no opinion decides whether to accept. The check doesn't need to be clever, it needs to be un-arguable.
- **Fix retrieval before blaming the model.** Most wrong answers are the model never seeing the right option. Classic techniques (rarity weighting / TF-IDF, good candidate generation) often beat any prompt tweak.
- **Shrink the model's authority to the smallest ambiguous core.** Let deterministic logic handle everything it can. The LLM should be the exception path, not the default.
- **Treat "I don't know" as a feature, and engineer for it explicitly.** A model that confidently fabricates is a worse outcome than one that honestly declines. Build the system that lets it decline — and verify that it does.

The industry is in a rush to wire LLMs into everything, and the hard-won lesson keeps being the same: the model is the easy part. The engineering is in the guardrails that decide when not to trust it. The teams who ship reliable AI aren't the ones with the best prompts. They're the ones who assumed the model would be confidently wrong, and built the checks to catch it.
