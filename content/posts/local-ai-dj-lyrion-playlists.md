---
title: "A Local AI DJ for My Whole-House Audio: Rebuilding Streaming Playlists From My Own Library"
date: 2026-11-12
draft: true
tags: ["homelab", "ai", "llm", "ollama", "lyrion", "self-hosted", "audio", "python"]
description: "I built a whole-house hi-res audio system on Lyrion Music Server. The one thing it couldn't do was pick the music. So I added a local LLM that rebuilds any streaming playlist from my own library — and learned that the hard part of LLM matching isn't the matching, it's the guardrail that makes it honest."
showToc: true
---

A while back I [built a whole-house hi-res audio system](/posts/whole-house-audio-lyrion/) — Lyrion Music Server streaming 24-bit FLAC to every room, synchronized, no cloud, no lock-in. It plays anything, anywhere, at the quality it was recorded. I was happy with it.

But a system that plays *anything* still leaves you with the oldest problem in music: **what do I actually play?** My library has 6,838 tracks — decades of Ghazals, Bollywood soundtracks, Marathi film music, English pop. Browsing it by artist and album is fine when you know what you want. It's useless when you have a *mood*, or when you've got a playlist on a streaming service and wish you had the same thing from your own files.

So I added one more piece to the system: **a local AI DJ.** Two small tools, both running against a self-hosted LLM — no OpenAI, no cloud, no data leaving the house — that do two things:

1. **Describe a mood, get a playlist** curated from my library.
2. **Hand it a list of songs** (say, a screenshot of a Tidal playlist) and it **rebuilds that playlist from tracks I actually own** — and tells me honestly which ones I don't have.

The second tool is where the interesting engineering lives, and it taught me the most useful lesson I've learned about building with LLMs this year: **the hard part isn't getting the model to match things. It's getting it to admit when it can't.**

This post is about that.

## The setup: a local LLM, not a cloud API

The whole point of the original audio system was *no cloud dependency*. Bolting a call to OpenAI onto it would defeat that — my listening habits and library are nobody's training data. So the AI runs locally.

I won't go deep on the hardware here (that's its own story), but the short version: an **Ollama** instance runs on a box in the rack with a modest GPU, serving two models:

| Model | Role |
|-------|------|
| `llama3.2:3b` | General reasoning — "which genres fit this mood?" |
| `qwen2.5-coder:7b` | Structured output — "return exactly these track IDs" |

The key realization that shaped everything: **a chat model and a coding model are good at different jobs.** When I asked Llama 3.2 to "return only a comma-separated list of IDs," it replied:

> *"I'm not capable of directly returning a comma-separated list of numbers. However, I can provide you with the numbers..."*

...and then returned them anyway, wrapped in prose. A coding model (`qwen2.5-coder`) just returns the list. For anything that has to be parsed by code, the coding model is the right tool. That distinction matters more than model size.

LMS has a JSON-RPC API (`http://<server>:9000/jsonrpc.js`) — the same one its own web UI and mobile apps use. It can query the library and create playlists programmatically. That's the integration surface. Everything below is a Python script talking to that API and to Ollama.

## Tool one: mood to playlist

The simple one first. You give it a mood; it builds a playlist.

```bash
python3 mood-playlist.py "romantic ghazal evening" 20
```

The pipeline:

{{< mermaid >}}
flowchart LR
    A["Mood: 'romantic<br/>ghazal evening'"] --> B["LLM picks genres<br/>from the real<br/>49-genre list"]
    B --> C["Pull candidate<br/>tracks from<br/>those genres"]
    C --> D["LLM selects ~20<br/>track IDs for<br/>the mood"]
    D --> E["Validate IDs<br/>exist in library"]
    E --> F["Write .m3u<br/>playlist to LMS"]
{{< /mermaid >}}

Two passes, both grounded in the actual library: first the LLM picks relevant genres *from my real genre list* (not from its imagination), then it selects tracks *from those genres* by ID. The validation step guarantees it can't invent a song that doesn't exist.

It works, and the results are genuinely good — ask for "romantic ghazal evening" and it comes back with Ghulam Ali and Mehdi Hassan, which is exactly right. But it has a real limitation I want to be honest about: **the LLM's taste is only as good as its training data.** Ask for a mood in English and it leans toward music it knows. For my Marathi and regional tracks — which it has barely seen — it guesses from genre tags and sometimes picks English songs for a request that wasn't English at all.

That limitation is a knowledge gap — the model doesn't *know* my library — and the obvious temptation, especially once I'd just taught myself to **fine-tune** a model with **LoRA/QLoRA** on a small local GPU, was to train it on my own music so it would learn my taste. That turned out to be the wrong instinct, and understanding *why* QLoRA was the wrong tool here — even though I'd just learned it — is the most useful engineering lesson in the whole project. I'll come back to it in detail at the end. First, the fix that actually worked: a second tool that doesn't rely on the model *knowing* the music at all.

## Tool two: rebuild a playlist from songs I name

This is the one I actually use. The idea: I have a playlist somewhere — a Tidal playlist, a list in my head, a screenshot — and I want the same thing from my own library. So I give the tool the song list, and it finds each one in my 6,838 tracks.

Crucially, this flips the LLM's job from **recall** (which it's bad at for my library) to **matching** (which it's good at): "here is a song I want, here are candidates from my library — which one is it?" The model doesn't need to *know* the song. It needs to reconcile *my* messy request against *my* messy tags. That plays to its strength — fuzzy reconciliation across spelling and transliteration variants, which Indian film music has in abundance. "Awaargi," "Aawargee," and "Awargi" are the same song.

```bash
python3 match-playlist.py songs.txt "Timeless Classics"
```

Input is a text file, one song per line:

```
# Title | Artist | optional album hint
Zindagi Jab Bhi | Talat Aziz | Umrao Jaan
Shairana Si Hai Zindagi | Alka Yagnik | Phir Teri Kahani Yaad Aayee
Arze Niyaze Ishq Ke | Mehdi Hassan | Mehdi Hassan Ghazals 
```

I generated that file by screenshotting a Tidal playlist and extracting the text. (Streaming playlists are JavaScript-rendered behind a login, so you can't just scrape the page — but a screenshot and a little parsing works fine.)

Then the matcher runs, and prints an honest report:

```
  OK   Zindagi Jab Bhi   -> matched (high-confidence): Zindagi Jab Bhi / Talat Aziz
  OK   Shairana Si Hai Zindagi -> matched (high-confidence): Shairana Si Hai Zindagi / Anu Malik
MISS   Arze Niyaze Ishq Ke  -> not in library
```

That's the goal. Getting there was not a straight line.

## The part nobody tells you: the model is too eager

My first version was naive: for each requested song, search the library for the title words, hand the candidates to the LLM, ask "which one matches?"

On a 13-song test it reported 13 matches. I was impressed — until I checked them. **Five were wrong.** Not subtly wrong — "Jhanak Jhanak Tori Baje Payelia" had been matched to "Aao Twist Karen." Both are Manna Dey songs. The real song wasn't in my library, so the keyword search had filled the candidate list with *other Manna Dey tracks*, and the LLM — told to pick the best match — dutifully picked one. It would not say "none of these."

This is the thing I want other developers to internalize: **an LLM asked to match will almost always match.** Tell it "same artist isn't enough, return NONE if there's no real match," and it still rationalizes a loose one. It is optimized to be helpful, and "I couldn't find it" doesn't feel helpful to it. Left alone, it produces confident, plausible, wrong answers — the worst kind, because they look right until you audit them.

You cannot fix this by asking the model more nicely. I tried. The fix is architectural.

## The fix: let the LLM propose, let code decide

The working design inverts the trust relationship. The LLM is allowed to *suggest* a match, but a deterministic code gate decides whether to *accept* it. Three layers:

**1. Rank candidates by word rarity, not just presence.**

The first bug was that common words flooded the candidate pool. Searching "O Duniya Ke Rakhwale," the word "Duniya" returned 48 tracks and "Rakhwale" returned 2. Treating them equally buried the real match (which contained the rare word) under 48 songs that merely shared the common one — and it fell off the end of the candidate cap before the LLM ever saw it.

The fix is textbook information retrieval: **weight candidates by how rare their matched words are.** A word returning ≤5 results is gold; a word returning 48 is noise. "Rakhwale" (2 hits → high weight) rockets the real track to the top; "Duniya" (48 hits → low weight) barely moves the needle. This is TF-IDF logic applied to a music library, and it was the single highest-leverage fix.

```python
# Each title word is searched; matches are weighted by how RARE the word is.
# A word returning few results is distinctive (high weight); a common word is noise.
for w in title_words:
    hits = search(w)                       # LMS returns tracks containing this word
    weight = 100 if len(hits) <= 5 else (10 if len(hits) <= 15 else 1)
    for track in hits:
        pool.setdefault(track["id"], [track, 0])[1] += weight
# Keep the highest-scoring candidates — the real match floats to the top.
candidates = [t for t, score in sorted(pool.values(), key=lambda x: -x[1])][:40]
```

**2. Search the full title as a phrase.**

Some titles are built *entirely* from common words — "In Ankhon Ki Masti," "Tum Jo Mil Gaye Ho." No rare word to latch onto. The fix: before searching individual words, search the **whole title as a phrase.** "In Ankhon Ki Masti" as one query is far more selective than four common words separately — it finds basically just that song and shortcuts straight to a confident match.

**3. A deterministic gate verifies the LLM's answer.**

This is the layer that makes the whole thing trustworthy. After the LLM returns an ID, code checks that the matched title *actually shares enough distinctive words* with what was requested — stopwords and format noise ("version," "from," Hindi filler like *hai*, *mein*, *ke*) stripped out first. If the request's distinctive words aren't really there, the match is rejected regardless of what the LLM said.

This is what caught the false matches. "Toote Huye Khwabon Ne" → "Badan Pe Sitare Lapete Huye" shares only the throwaway word "huye" — gate rejects it. The LLM's confidence is irrelevant; the code has the final say.

```python
STOP = {"the","from","hai","hain","mein","ke","ka","si","version","original", ...}
def tokens(s):
    return {w.lower() for w in re.findall(r"\w+", s) if len(w) > 2 and w.lower() not in STOP}

def gate(requested_title, matched_title):
    req, got = tokens(requested_title), tokens(matched_title)
    overlap = req & got
    first = next((w for w in requested_title.split() if len(w) > 3), "").lower()
    # Require the distinctive first word present AND enough shared meaningful words.
    need = len(req) if len(req) <= 2 else max(2, (len(req)+1)//2)
    return bool(req) and len(overlap) >= need and any(first in g for g in got)
# If gate() is False, the match is rejected — no matter what the LLM returned.
```

The combined architecture:

{{< mermaid >}}
flowchart TD
    A["Requested song"] --> B["Phrase search<br/>(whole title)"]
    A --> C["Word search,<br/>rarity-weighted"]
    B --> D["Ranked candidates"]
    C --> D
    D --> E{"Top candidate<br/>high-confidence?"}
    E -->|"Yes: rare word<br/>matched exactly"| G["Accept<br/>(skip the LLM)"]
    E -->|"No: ambiguous"| F["Ask the LLM<br/>to pick"]
    F --> H{"Code gate:<br/>real title<br/>overlap?"}
    H -->|"Yes"| G
    H -->|"No"| I["MISS<br/>(reject)"]
    G --> J["Playlist"]
{{< /mermaid >}}

Notice what happened to the LLM's role: **it shrank.** When a rare distinctive word matches exactly, code accepts the result directly and never calls the model at all. The LLM is now only consulted for the genuinely ambiguous middle cases — and even then, its answer is checked. On my real test, **7 of 8 matches resolved without the LLM needing to decide.**

That is the lesson, stated plainly: *use the LLM only where deterministic code can't decide, and never let it be the final authority on correctness.* The magic isn't the model. The magic is knowing when not to trust it.

## The real test: 106 songs

Toy tests prove nothing. The real test was a 106-song classic Hindi film playlist — exactly the messy, transliterated, regional material the mood tool struggled with.

First run: **89 of 106.** Good, but when I spot-checked the 17 misses, most were *false negatives* — songs that were genuinely in my library but hadn't been found. They were all titles built from high-frequency words, where even rarity-weighting had nothing rare to grab. That's the failure mode the phrase-search layer was built to fix.

I added it, plus one more fix I'd never have found without a specific case: a single-word title like "Oh Hansini" was being rejected because my gate required *two* overlapping words — mathematically impossible for a title with one meaningful word. (Caught, embarrassingly, only because I recognized the song and asked why it missed. Good guardrails still need their own edge cases tested.)

Second run: **105 of 106.** The one remaining "miss" turned out to be correct — it was a duet version that genuinely isn't a separate track in my library, and the matcher rightly declined to fabricate a duplicate rather than force a wrong match.

So: **effectively 100% of what actually exists, zero false positives, on 106 messy transliterated titles, entirely on local hardware.** And the misses it *does* report are a feature — they're an accurate shopping list of what I don't own yet.

## Why local matters here

I could have done all of this with a cloud API in an afternoon. I didn't, for the same reason I didn't buy a Sonos: the system is mine, and it stays mine.

- **Privacy.** My library and my listening are not sent anywhere. The LLM runs on my hardware.
- **No dependency.** The audio system already has no cloud dependency. Adding a *cloud* AI brain would have reintroduced exactly the fragility the whole build was meant to avoid. A local model keeps the property that it works as long as the hardware runs.
- **Cost.** It's free to run against my own GPU, forever, at any volume. No per-token metering on my own music library.
- **It's genuinely good enough.** A 7B model, properly harnessed with deterministic guardrails, hit effectively 100% on a hard real-world task. You do not need a frontier model to do useful work — you need the right model in the right harness.

That last point is the one I'd most want a skeptical engineer to take away. Local, open models are not a toy. Pointed at a well-scoped problem, wrapped in code that compensates for their weaknesses, they do real work.

## What I'd tell someone building this

- **Match-type tasks need a verification gate.** An LLM asked to match will match. Decide acceptance in code, not in the prompt.
- **Use the cheapest model that can do the job, and the right *type* of model.** A coding model for structured output beat a larger chat model handily.
- **Classic IR techniques still earn their keep.** Rarity-weighting (TF-IDF) and phrase search did more for accuracy than any prompt tweak.
- **Shrink the LLM's role until it's only doing the genuinely ambiguous part.** If deterministic code can decide, let it.
- **Honest failure output is a feature.** "Not in your library" is the correct, useful answer — and getting the model to say it reliably was the whole project.

## The loose end: why I didn't just fine-tune it

Back to that temptation. The mood tool's blind spot — it barely knows my Marathi and regional music — landed right when I'd just taught myself to fine-tune a model: QLoRA, LoRA adapters, the whole thing, on a small local GPU. So the obvious move presented itself: *fine-tune the model on my music so it learns my library's taste.* New skill, real problem, perfect match. Right?

I didn't do it — and deciding not to was more useful engineering than doing it would have been.

Here's the reasoning. The mood tool's weakness is a **knowledge problem** — the model lacks information about *which specific tracks exist in my library and what each one is like.* Fine-tuning is the wrong instrument for that, for three concrete reasons:

- **The library isn't static.** I add and remove music. A fine-tuned model is frozen at training time — add an album and it knows nothing about it until I retrain. I'd be re-baking the model every time my collection changed.
- **Fine-tuning teaches *patterns*, not *facts*, and does the latter unreliably.** When I fine-tuned a model to adopt a fixed identity, my first attempt learned the *style* of my examples but not the underlying *fact* — it took more data and more epochs to make a single fact stick. Now imagine trying to reliably bake in thousands of individual song facts that way. It's a fragile, enormous effort to teach something the model would still get wrong.
- **There's a boring tool that already solves it.** Giving a model knowledge of *your* specific data at query time is exactly what retrieval is for — and the second tool in this post already does a form of it: it pulls real candidate tracks from the library and has the model work only with those. The fix for the mood tool's blind spot isn't a smarter model; it's feeding it the right candidates (better genre/metadata filtering, or embeddings over the actual tracks) — the same *retrieve-then-reason* shape, not a retrained brain.

The rule of thumb I took away: **fine-tuning changes how a model *behaves*; retrieval changes what it *knows*.** If your problem is "it doesn't follow my format / respond in my style / do the task the way I want," fine-tuning is a real answer. If your problem is "it doesn't know my data" — which is most problems, honestly — retrieval is almost always the right, cheaper, more maintainable tool. Reaching for fine-tuning there is a classic case of using the technique you just learned instead of the one the problem calls for.

Learning to fine-tune was worth it precisely because it let me recognize, with specifics, when *not* to use it.

## Conclusion

The whole-house system could already play anything, anywhere, in perfect quality. Now it can also *pick* — from my own library, by mood or by name, with a local model that never phones home. That's the extension I wanted: not AI as a bolt-on novelty, but AI applied to the one problem the system actually had left.

If you're running Lyrion and want to try something similar, the LMS JSON-RPC API is well-documented and the [Lyrion community forums](https://forums.lyrion.org) are excellent. The two tools are a couple hundred lines of Python each — the snippets above are the parts that carry the lessons; the **full scripts are on GitHub** [`<add your gist/repo link>`]. The LMS-specific plumbing (JSON-RPC calls, writing the `.m3u`) is the boring part — the ideas above are what transfer. The hard part — and the fun part — was never the code. It was learning exactly how much to trust the model, and building the thing that decides when not to.
