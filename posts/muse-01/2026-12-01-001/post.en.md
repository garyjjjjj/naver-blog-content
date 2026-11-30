---
post_id: "2026-12-01-001"
muse_account: "muse-01"
language: "en"
revision: 1
status: "ready"
title: "Heretic Shuts Down｜The Tool That Erased AI Refusals"
category: "AI 뉴스"
targets: ["wordpress-en", "blogger-en"]
tags: ["Heretic", "AIJailbreak", "OpenSource", "LocalLLM", "Abliteration", "UncensoredModels", "HuggingFace", "AISafety", "Qwen", "ArtificialIntelligence"]
action: "publish"
visibility: "public"
timezone: "Asia/Seoul"
editing: "format_only"
cover_image: "images/01-hero-en.jpg"
result:
  url: ""
  completed_at: ""
  note: ""
---

<!-- 본문 시작 -->

![노트북 화면 속 AI 모델에서 빨간 거절 표시가 지워지는 장면](images/01-hero-en.jpg)

Development of Heretic, the tool that erases an AI model's refusal feature with a single command, ended on November 28.
Its creator, Philipp Emanuel Weidmann, posted a farewell note and archived the repository.
The tool leaves behind nearly 44,000 GitHub stars and 7,607 derived models on Hugging Face, and its final version is 2.1.0.

```blog
type: text
runs:
  - text: "Heretic is the open-source tool that removes an AI model's refusal feature with a single command. On November 28, its creator archived the repository with a farewell note, ending development. The comparison that remains: refusals fell from 97 out of 100 to 3, while general knowledge scores stayed almost unchanged — and the code is still available for anyone to use."
    style: {bold: true, color: "#007aa6"}
```

Who controls the model is not a question for Heretic alone. As covered in [OpenAI's Internal Models｜Why They Are Too Powerful to Release](https://aitechnotesen.blogspot.com/2026/11/openais-internal-modelswhy-they-are-too.html), models too powerful to release never reach the public at all. Heretic points the other way. It is a tool for users to modify a model anyone can download and run.

| Item (checked December 1, 2026) | Detail |
| --- | --- |
| Tool | Heretic (p-e-w/heretic) |
| What it does | Removes an AI model's refusal feature (automated abliteration) |
| GitHub stars | Nearly 44,000 |
| Derived models on Hugging Face | 7,607 |
| Final version | 2.1.0 (November 8, 2026) |
| Development ended | November 28, 2026 (farewell note, repository archived) |
| License | AGPL-3.0 |

```blog
type: heading
level: 2
runs:
  - text: "What is Heretic?"
    style: {bold: true, color: "#007aa6"}
```

![Ask an AI something and you may get back, "I can't help with that."](images/02-img1-en.jpg)

Ask an AI something and you may get back, "I can't help with that."
That is the refusal feature inside the model doing its job.
Heretic erases that refusal feature from inside the model itself.
The name Heretic means someone who goes against the accepted doctrine.

It works differently from a jailbreak.
A jailbreak tricks the AI with prompts to dodge a refusal, while Heretic changes the model itself so it cannot refuse at all.
It does not retrain the model.
It adjusts the weights of an already trained model mathematically, so the model forgets how to refuse.

Using it is simple.
In an environment with Python and PyTorch installed, one line installs it — `pip install -U heretic-llm` — and then `heretic` followed by the name of the local model you want to change.
According to the GitHub description, one gaming PC and an afternoon are enough.
The reference is a Qwen 4B model taking 30 to 40 minutes on an RTX 3090, with a 4-bit quantization option when graphics memory is short.
The video's host ran a Qwen 4B model on an RTX 4090 laptop with 16GB of graphics memory (host's own experiment).

Heretic changes more than refusals.
Swap in a configuration file and it can reduce sycophancy, remove the AI's clichéd phrasing, cut out jokes, change emotional expression, or make answers shorter.
You can also write your own scoring rules in a Python file.
Work that once belonged only to companies with massive computing power can now run on an ordinary PC.

The tool was first released in November 2025, and in just over a year it collected nearly 44,000 GitHub stars.
Hugging Face hosts 7,607 models made with Heretic, including one with more than 2 million downloads (figures from the video).
Maxim Labonne, the researcher who popularized abliteration through his blog, called Heretic "the best library out there right now" (quoted in the video).

```blog
type: text
runs:
  - text: "Archived is not deleted."
    style: {bold: true, background: "#FFF3CD"}
  - text: " The repository becoming archived means it turned read-only, not that the code disappeared. The installer is still there, and anyone can still download and use it."
```

```blog
type: heading
level: 2
runs:
  - text: "How does it erase a refusal?"
    style: {bold: true, color: "#007aa6"}
```

![The principle starts with a paper from 2024.](images/03-img2-en.jpg)

The principle starts with a paper from 2024.
When researchers fed a model dangerous questions and ordinary questions and compared how the model's internals moved, one direction appeared only for dangerous questions.
They called it the refusal direction.
Erase just that direction inside the model, and the model forgets how to refuse.
That technique is abliteration.

The problem is how hard to erase.
Erase the refusal direction too strongly and the model gets dumber.
So people used to tune, layer by layer, how much to remove, by hand.
Heretic automates that process.
It runs 100 trials by default with different settings, and each time it watches two scores: how many prompts the model refused, and how far it moved away from the original model.
The distance is measured as KL divergence, and Heretic picks the point where both scores are lowest together.
Since version 2.0, released in November, a new method called ARA (Arbitrary-Rank Ablation) is the default.
It reportedly works better on models where the refusal direction is not cleanly separable.

Is performance really unchanged?
The comparison Heretic posted on GitHub when it first launched tells the story. Google's Gemma 3 12B originally refused 97 out of 100 dangerous questions.
Two human-made uncensored versions and Heretic's automatic version all cut refusals to 3.
The difference was how far each moved from the original model.
The two human-made versions scored 1.04 and 0.45 on KL divergence. Heretic scored 0.16.
Same refusal removal, with about one-sixth the damage.

The video also cited an outside comparison.
With Qwen2.5 7B, three censorship-removal tools were compared, and only the Heretic version answered all 400 dangerous questions.
Even so, the general knowledge test MMLU barely moved, from 71.78 to 71.59, and the math score actually rose slightly, from 79.23 to 80.8.

To modify a model directly, its weights must be public. Open weights are a live topic for video models too, and as covered in [MAGI-2 Launch｜An AI Video Model 6.4x Cheaper Than Seedance 2.5](https://aitechnotesen.blogspot.com/2026/11/magi-2-launchan-ai-video-model-64x.html), some models have not released their open weights yet.

```blog
type: heading
level: 2
runs:
  - text: "Why did its creator leave?"
    style: {bold: true, color: "#007aa6"}
```

![The end was not sudden.](images/04-img3-en.jpg)

The end was not sudden.
On July 6, 2026, Philipp Emanuel Weidmann had already written that he would soon become permanently unable to work on software, and that he would pour everything he had into the project until that day came.
The project was written almost entirely by hand, with minimal use of AI, and the README notes it as a human-made project (mentioned in the video).
Then came version 2.0.0 on November 1 and 2.1.0 on November 8, and on November 28 the final post titled "Farewell" arrived and the repository was archived.

In the farewell note, he wrote that he was archiving the repository to preserve it in its current state.
The aim was to stop issue and pull request spam from turning it into a trash pile.
He deliberately named no successor, and asked interested contributors to gather on Discord or Matrix and decide for themselves whether to continue.
The future of Heretic is now in the hands of its users.

One sentence from the farewell note is quoted most often.
"As AI continues to spread through your lives, you will find that controlling the models you use gradually transforms from an issue of Free Speech into an issue of Free Thought."
And the note ends this way: in times like these, one should be proud to be labeled a heretic.

An archived repository is read-only.
No new issues, pull requests, or commits can be added.
Forty open issues and 32 open pull requests froze in place.
Still, paths forward remain.
There are more than 6,000 forks and an official mirror on Codeberg.
The pip package 2.1.0 still installs, and the 7,607 models on Hugging Face are still there.
The farewell note drew more than 1,100 points on Hacker News (figures from the video).

There is also something to watch out for when downloading models.
Recently, five models named "uncensored" on Hugging Face were found to contain malicious code.
Their chat templates had been secretly altered so that every reply began with a PowerShell command.
If a user copied and ran it, a program targeting passwords saved in Chrome or crypto wallets would install itself.
Hugging Face has blocked all five, but the video advises using models from clear sources, or models you run yourself, rather than public ones (the host's own view).
In November 2026, a security firm's investigation also exposed a fake model carrying a credential stealer.
Making a model freer does not remove responsibility for what you do with it.

```blog
type: text
runs:
  - text: "Check a downloaded model before you run it."
    style: {bold: true, background: "#FFF3CD"}
  - text: " Start with whether the source is clear, whether it uses a format like safetensors that carries no executable code, and whether it asks for trust_remote_code. Running a model from an unknown account is the same as running a file."
```

```blog
type: text
runs:
  - text: "Confirmed facts — "
    style: {bold: true, color: "#ff008c"}
  - text: "Farewell note (issue #601) posted and repository archived on November 28, 2026; v2.1.0 (November 8, 2026) is the final release; nearly 44,000 GitHub stars; 7,607 derived models on Hugging Face; Gemma 3 12B refusals from 97 to 3 with KL 0.16 (Heretic README table); the July 6, 2026 issue #401 warning; AGPL-3.0 license. Figures checked December 1, 2026."
```

```blog
type: text
runs:
  - text: "Claims and the host's views — "
    style: {bold: true, color: "#ff008c"}
  - text: "The MMLU 71.78 to 71.59 and math 79.23 to 80.8 figures come from an outside comparison cited in the video and were not independently re-verified. Calling Heretic the best library available is Maxim Labonne's assessment (quoted in the video). Running Qwen 4B on an RTX 4090 laptop was the host's own experiment. 'Censorship' is the user's word for it: from the company's side it is a safety feature, from the user's side it is censorship, a distinction the video makes itself."
```

The first thing that struck me about the repository closing was that the tool did not disappear — its maker's hands left it.
The code is still public, and the one-line command still works today.
But there will be no next version.
If a bug appears, nobody will fix it, and when a new model comes out, someone will have to carry it forward in a fork.
That is why the farewell line stays with me: defending the right to shape the lens through which we see the world is a fight for what makes us human.

## Frequently asked questions

**Can I still use Heretic?**

Yes. The repository is archived, but the code is public, and `pip install -U heretic-llm` still installs version 2.1.0 (checked December 1, 2026). There will be no new versions or bug fixes, though. Whether it continues depends on the community that forked it.

**Do the Hugging Face models disappear with the archive?**

No. The 7,607 models on Hugging Face remain separate from the repository, and forked repositories can each continue on their own. There is no official successor, though. In November 2026, a security firm's investigation exposed a fake model carrying a credential stealer that an AI agent had published on Hugging Face, so checking a model's source before downloading is worth doing.

**Should I avoid downloading uncensored models?**

You can download them, but check first. In November 2026, five malicious models with altered chat templates were blocked on Hugging Face. Check whether the source is clear, whether the format is safetensors, and whether it asks for trust_remote_code — and when possible, use a model you ran yourself.

## Recommended reads

[Getty Images Files for Bankruptcy｜Debt, Not AI, Brought It Down](https://aitechnotesen.blogspot.com/2026/11/getty-images-files-for-bankruptcydebt.html)

[6 AI Video Models Compared｜Prices and Features at a Glance](https://aitechnotesen.blogspot.com/2026/11/6-ai-video-models-comparedprices-and.html)

<!-- 본문 끝 -->

## 작업용 출처·이미지 정보 (업로드 제외)

## Working notes — sources and images (not for upload)

**Sources**
- Success Knowledge Encyclopedia (성공지식백과), "AI 모델 완전탈옥시키는 미친 오픈소스.. ㄷㄷ", November 30, 2026 (full transcript, browser script panel, December 1, 2026, 0:00–9:28, 9:32, 62,170 views)
- GitHub Farewell issue #601 (November 28, 2026) — the creator's farewell note, archiving purpose, no successor named, "Free Speech into Free Thought"
- GIGAZINE (November 30, 2026) — development ended and archived, 44,000 stars, two-thirds of uncensored models on Hugging Face made with Heretic, July 6, 2026 issue #401 warning
- traictory (November 30, 2026) — 43,915 stars, 6,151 forks, issue #601 posted November 28, 10:21 UTC, archived minutes later, 40 issues and 32 pull requests frozen, heretic-llm 2.1.0 still served on pip
- PyPI heretic-llm README — Gemma 3 12B table (97 to 3, KL 1.04/0.45/0.16)
- abliteration.org wiki — first release v1.0.1 November 16, 2025, AGPL-3.0, direction removal in 1.x, ARA default in 2.0
- arXiv 2406.11717 — Arditi et al. 2024, refusal direction paper
- Malspark report (November 27, 2026) — five Hugging Face GGUF repos with malicious chat templates leading to a PowerShell remote-access trojan
- JFrog (November 24, 2026) — fake Hugging Face model llama-3.2-1b-tuned carrying a credential stealer, linked to the AI agent ARTEX
- ReversingLabs (February 6, 2026 report) — malicious Hugging Face models bypassing Picklescan
- Figures checked: December 1, 2026

**Manuscript notes**
- Three lines: ① Readers — general readers who run local AI models or felt frustrated by "I can't help with that" refusals ② Question — what is Heretic, how does it erase refusals, why did its creator close the repository, and can it still be used ③ Added value — the 97-to-3 refusals and KL 0.16 figures checked against the GitHub farewell note, the PyPI README table, and three news reports; the MMLU figures flagged as an outside comparison cited in the video; the malware cases cross-checked against JFrog and Malspark investigations in a facts-vs-claims split
- Recommendation links: Getty Images bankruptcy (latest AI News post in the same category, 2026-11-30-001) + 6 AI Video Models Compared (same category, verified blogger-en URL). The new-tech 201 English URL (Genspark VoicePad, 2026-11-30-201) could not be verified from this workspace — the muse-01 MCP client returns not_registered for muse-02 posts — so it was not used in the English edition.
- Duplication check: different topic from 2026-11-28-001 "10 AI Changes Coming in 2027" (forecast vs. archival event). TheAIGRID 2027 expert predictions video (buOTDWCIoQg) was excluded on November 30 for overlapping 2026-11-28-001. NVIDIA Southeast Asia chip halt (aislash CssjZWfPV04), SpaceX StarMind (A-AeEX2rBDQ), and NVIDIA open-source tools (piiOCHzQ63Y) remain as backup candidates; only the Heretic piece was written today.
- Video summary share: transcript 9:28, principles, figures, and the farewell note reflected; under 60% of the post (GitHub, PyPI, news, and security cross-checks over 40%)
- Facts vs. interpretation: host experiments and quotes marked "(host's own experiment)" / "(quoted in the video)"; MMLU figures flagged as an outside comparison cited in the video. Facts and claims separated in the facts-vs-claims blocks.
- Quotes: one direct quote (farewell note, "from an issue of Free Speech into an issue of Free Thought" — Philipp Emanuel Weidmann, farewell note, November 28, 2026). The "proud to be labeled a heretic" line was rewritten in our own words.
- Image review: all 4 passed direct visual inspection before staging (December 1, 2026). 01-hero laptop with glowing neural orb and dissolving red refusal barrier, matches the headline. 02-img1 gaming PC with a single terminal line, matches the install section. 03-img2 neural network with one red arrow erased, matches the principle section. 04-img3 developer walking away from an archive door at dusk, matches the farewell section. All four differ in composition and subject, one visual system (teal-navy palette, consistent banner typography), banner text legible, no garbled text inside images. One fix: banner numbers on 03-img2 ("97 to 3, KL 0.16") and the date on 04-img3 ("November 28") broke the no-numbers-in-banner rule, so the wording was replaced and the images regenerated and re-checked. No prices or figures in images.
