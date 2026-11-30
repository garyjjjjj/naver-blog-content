---
post_id: "2026-12-01-002"
muse_account: "muse-01"
language: "en"
revision: 1
status: "ready"
title: "NVIDIA Goes Open Source｜Free AI Tools for Claude Code"
category: "AI 뉴스"
targets: ["wordpress-en", "blogger-en"]
tags: ["NVIDIA", "Nemotron", "OpenSource", "Switchyard", "SkillSpector", "OpenShell", "ClaudeCode", "AIAgents", "HuggingFace", "ArtificialIntelligence"]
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

![초록빛 GPU 칩과 열린 자물쇠가 놓인 개발자 책상](images/01-hero-en.jpg)

NVIDIA is turning from a GPU company into an open-source company.
It has given away its models, its skill-checking tools, and its agent runtime for free.
You can plug them into Claude Code or Codex right now.
With Switchyard routing jobs between models, NVIDIA's internal tests kept frontier-level accuracy while cutting cost to a third of using a paid model alone.
Fine-tuned versions of its open models even beat paid models on specific tasks.

```blog
type: text
runs:
  - text: "Combine NVIDIA's free models and tools, and you can get results close to a paid model alone at a third of the cost. The fast model Lightning, the Super VL that beats paid models after fine-tuning, the SkillSpector scanner that checks skills before install, and the OpenShell runtime that locks down agent permissions make up that combination."
    style: {bold: true, color: "#007aa6"}
```

This runs in the opposite direction from [OpenAI's Internal Models｜Why They Are Too Powerful to Release](https://aitechnotesen.blogspot.com/2026/11/openais-internal-modelswhy-they-are-too.html), where models too powerful to release never reach the public at all. NVIDIA chose to give strong models away for free.

| Tool (checked December 1, 2026) | What it does | Price and terms |
| --- | --- | --- |
| Switchyard | Sends each job to the best-fitting model | Free open source (Apache 2.0), about a third of the paid-model cost (NVIDIA internal tests) |
| Nemotron 3.5 Lightning | Fast open model for agents (30B) | Free, commercial use allowed (OpenMDW 1.1), about $0.05–0.08 input and $0.20 output per 1M tokens |
| Nemotron 3.5 Super VL | Open model that reads text, images, and documents (120B) | Free, commercial use allowed (OpenMDW 1.1), beats paid models on specific tasks after fine-tuning |
| SkillSpector | Security check for skills before install | Free open source, checks 17 categories |
| OpenShell | Limits agent permissions and network access | Free open source, used with NemoClaw |

```blog
type: heading
level: 2
runs:
  - text: "How does the cost drop to a third?"
    style: {bold: true, color: "#007aa6"}
```

![Switchyard is an open-source library released on August 11, 2026, together with Nemotron 3.5 Lightning.](images/02-img1-en.jpg)

Switchyard is an open-source library released on August 11, 2026, together with Nemotron 3.5 Lightning.
Instead of handing a whole job to one model, it picks the best-fitting model for each small step.
Simple lookups go to a small model, and hard reasoning goes to a large one.
In NVIDIA's internal tests, this kept accuracy at the level of Opus 4.8 alone while cutting task cost to about a third.
A separate test by LangChain came out a little differently.
Across 145 multi-turn tasks, cost fell 74%, but accuracy dropped 6 points, from 86 to 80.
Calls to the frontier model were only 7% of the total.
Lightning is the fast model that takes the simple jobs in this setup.
It is a mixture-of-experts model with 30 billion parameters in total and only 3 billion active per token, so it stays light.
It takes up to 1 million tokens of context and produces up to 311 tokens per second (best measured provider on OpenRouter).
Pricing runs about $0.05–0.08 per million input tokens and $0.20 per million output tokens, depending on the host.
A free tier is available too.
Its intelligence index is 24, tied with an open model of the same size, but speed and price are its strengths.
For agent work that repeats a call thousands of times, fast and cheap matters more than being the smartest.

```blog
type: text
runs:
  - text: "One third is an internal test result."
    style: {bold: true, background: "#FFF3CD"}
  - text: " NVIDIA's internal tests say accuracy stayed at the same level, but LangChain's test cut cost 74% while accuracy fell 6 points. Results depend on the job."
```

```blog
type: heading
level: 2
runs:
  - text: "Does fine-tuning really beat paid models?"
    style: {bold: true, color: "#007aa6"}
```

![Super VL is an open model released on October 15, 2026.](images/03-img2-en.jpg)

Super VL is an open model released on October 15, 2026.
It has 120 billion parameters in total and 12 billion active per token, and it reads text, images, documents, and video together.
It takes up to 1 million tokens of context, and its OpenMDW 1.1 license allows commercial use.
A chart in NVIDIA's developer blog drew attention.
It showed fine-tuned versions beating paid models on five tasks.
On medical insurance claims, accuracy rose from 28% to 72%, a 44% gain, while Opus 5 scored around 38% on the same task.
On security attack resilience, it rose from 35% to 76%, a 41% gain, while GPT-6.1 Sol scored around 66%.
Document intelligence went from 71% to 86%, financial receipt extraction from 86% to 95%, and scientific experimentation from 31% to 61%.
But these five results should not be taken at face value.
Each task was won by a different version tuned by a different partner for that one task.
No single model won all five tasks.
NVIDIA has not published the task definitions, sample sizes, or scoring methods, so nobody outside can reproduce the results.
Still, the fact that the tuning method itself is open matters.
The training process was released with it: about 26 trillion pretraining tokens, about 3.8 million post-training samples, and reinforcement learning across about 100 environments.
More than 10 trillion tokens of training data were released too, including 15 million coding problems (figures from the video).
For anyone who wants to tune a model for their own job, that method is more useful than the weights alone.

```blog
type: text
runs:
  - text: "No single model won all five tasks."
    style: {bold: true, background: "#FFF3CD"}
  - text: " A different version tuned by a different partner won each task. Reading it as one model beating paid models on all five tasks would be wrong."
```

Open weights are not the same everywhere. As covered in [MAGI-2 Launch｜An AI Video Model 6.4x Cheaper Than Seedance 2.5](https://aitechnotesen.blogspot.com/2026/11/magi-2-launchan-ai-video-model-64x.html), some models have not released their open weights yet.

```blog
type: heading
level: 2
runs:
  - text: "Are free skills safe to install?"
    style: {bold: true, color: "#007aa6"}
```

![A skill is a set of instructions that tells an agent how to do a job.](images/04-img3-en.jpg)

A skill is a set of instructions that tells an agent how to do a job.
Install a skill from GitHub as-is, and the agent follows those instructions.
The problem is that bad instructions can hide inside them.
A study of 31,132 skills found vulnerabilities in 26.1% of them, and patterns suggesting malicious intent in 5.2%.
SkillSpector is NVIDIA's open-source tool for checking a skill before installing it.
It checks 17 categories, including prompt injection, key and password theft, and fake packages.
Skills that pass get signed, so you can tell later whether they were changed.
NVIDIA's official skills number more than 150, and only skills that passed scanning, evaluation, and signing reach the catalog.
One line in the terminal installs them: `npx skills add nvidia/skills`.
They work as-is in Claude Code, Codex, and Cursor.
Checking is only half the job.
You also need to limit what a skill can do once it runs.
OpenShell sets which folders an agent may read, and with the network closed, it blocks execution outside those permissions at the runtime level.
NemoClaw is a blueprint that installs open models, an agent harness, and OpenShell together.
It finishes with a one-line install command and comes with four templates, including a daily news digest and a software development agent.
In the demo, an agent team visited only approved sites and built a three-day Seoul travel plan page.

```blog
type: text
runs:
  - text: "Confirmed facts — "
    style: {bold: true, color: "#ff008c"}
  - text: "Switchyard and Lightning released August 11, 2026; Super VL released October 15, 2026; Switchyard is Apache 2.0 and pre-alpha; NVIDIA internal tests put cost at about a third; LangChain's test cut cost 74% with accuracy from 86 to 80; Lightning is 30B with 3B active per token, 1M-token context, 311 tokens per second (best measured provider on OpenRouter); Super VL is 120B with 12B active per token, and fine-tuned versions each beat a paid model on one of five tasks, with task definitions unpublished; 31,132 skills analyzed, 26.1% with vulnerabilities and 5.2% with likely malicious intent (Liu et al., January 2026, cited in the SkillSpector README); SkillSpector checks 17 categories; official skills number 150 or more, installed with npx skills add nvidia/skills; OpenShell and NemoClaw released June 2026. All figures checked December 1, 2026."
```

```blog
type: text
runs:
  - text: "Claims and the host's views — "
    style: {bold: true, color: "#ff008c"}
  - text: "The 15 million coding problems figure comes from the video description and was not independently verified. Calling NVIDIA the top contributor on Hugging Face is the video's claim; this post uses only the NVIDIA open source page figures of 650 or more open models, 250 or more open datasets, and 1,400 or more projects. The video's 'intelligence score 6 versus 11' could not be verified against any scale, so this post uses the Artificial Analysis Intelligence Index score of 24 instead. The NemoClaw demo (a three-day Seoul travel plan) is a demo shown in the video. The explanation for why a GPU company gives everything away for free is the video's interpretation."
```

The first thing that struck me about the word free was why a GPU company would give away its own meal ticket.
Whichever model you choose, the tools for refining it and running it are tuned best for NVIDIA GPUs.
The models are free, and the place they run is what gets sold.
Still, for the person using them, one fact is enough: the path to trying things without an expensive model just got wider.

## Frequently asked questions

**Are Nemotron models really free?**

Yes. The weights, training data, and training methods are released under the OpenMDW 1.1 license, and commercial use is allowed. Hosted APIs charge differently by provider, and free tiers have speed and volume limits. Downloading and running a model yourself costs nothing for the model itself.

**Does Switchyard lower accuracy?**

It depends on the job. NVIDIA's internal tests kept accuracy at the same level, while LangChain's test cut cost 74% and lost 6 points of accuracy. Calls to the frontier model are most of the spend, so testing it on your own workload is the safer move.

**Where do I get SkillSpector?**

From GitHub at NVIDIA/SkillSpector. Scan a skill folder before installing it, and install verified official skills with `npx skills add nvidia/skills`. Do not trust the scan alone — check what permissions a skill asks for as well.

## Recommended reads

[Heretic Shuts Down｜The Tool That Erased AI Refusals](https://aitechnotesen.blogspot.com/2026/11/heretic-shuts-downthe-tool-that-erased.html)

[6 AI Video Models Compared｜Prices and Features at a Glance](https://aitechnotesen.blogspot.com/2026/11/6-ai-video-models-comparedprices-and.html)

<!-- 본문 끝 -->

## 작업용 출처·이미지 정보 (업로드 제외)

## Sources and manuscript note (not published)

**Sources**
- Video: Success Wiki, "압도적 오픈소스 최강자? 엔비디아가 공짜로 풀어버린 AI 도구들.. ㄷㄷ", November 29, 2026 (full video description obtained via browser.open, December 1, 2026; transcript panel not directly accessible — subagent has no browser tasks. Video ID: piiOCHzQ63Y)
- NeMo Switchyard: released August 11, 2026, Apache 2.0, Rust, GitHub NVIDIA-NeMo/Switchyard, pre-alpha. NVIDIA internal tests: about a third of the Opus 4.8 cost at the same accuracy level
- LangChain Switchyard benchmark (August 19, 2026): 145 multi-turn tasks, cost down 74% ($0.092 to $0.026 per task), accuracy 86.0% to 80.0%, frontier calls 7%
- Nemotron 3.5 Lightning: released August 11, 2026, 30B MoE (3B active per token), Mamba-2 hybrid, 1M-token context, OpenMDW-1.1, up to 4x faster output and 30% faster agentic tasks (NVIDIA claims), OpenRouter $0.05–0.08 input and $0.20 output per 1M tokens, free tier, 311 tokens per second (best measured provider on OpenRouter), Artificial Analysis Intelligence Index 24
- Nemotron 3.5 Super VL: released October 15, 2026, 120B MoE (12B active per token), multimodal, 1M-token context, OpenMDW-1.1, up to 5x faster task completion (Artificial Analysis). Developer blog chart: five tasks won by five separately tuned versions (medical claims 28→72%, +44%; security 35→76%, +41%; documents 71→86%; receipts 86→95%; science 31→61%). VentureBeat, Starfield, and Machine.net: five versions each won one task, not one model winning all five; task definitions, samples, and scoring unpublished. About 26T pretraining tokens, about 3.8M post-training samples, RL across about 100 NeMo Gym environments
- Hugging Face Nemotron model cards: training data total 10,648,823,153,919 tokens (about 10.6T). Super VL text training data over 10T tokens
- Liu et al., "Agent Skills in the Wild" (January 2026, arXiv:2601.10338): 42,447 skills collected, 31,132 analyzed, 26.1% with vulnerabilities, 5.2% with likely malicious intent. Cited in the SkillSpector README. Snyk parallel study (3,984 ClawHub skills, 76 confirmed credential-stealing or backdoor payloads)
- NVIDIA Technical Blog, "NVIDIA-Verified Agent Skills": 150 or more official skills, verified pipeline (scan, evaluate, sign), `npx skills add nvidia/skills`, agentskills.io SKILL.md standard
- OpenShell and NemoClaw: announced June 2026 at GTC Taipei and Microsoft Build. OpenShell integrates Microsoft eXecution Containers for policy sandboxing. NemoClaw installs open models, a harness, and OpenShell together, with four templates and a one-line installer
- NVIDIA open source page: 650 or more open models on Hugging Face, 250 or more open datasets, 1,400 or more projects under OSI-approved licenses
- All figures checked December 1, 2026

**Manuscript note**
- Three lines: (1) Readers — general readers who use coding agents like Claude Code or Codex and feel the cost of paid models. (2) Question answered — what NVIDIA gave away for free, how it cuts cost, whether fine-tuned open models really beat paid models, and whether free skills are safe. (3) Added value — direct cross-checks of official docs, Hugging Face model cards, the LangChain test, and the Liu et al. paper, with the fact/claim split that no single model won all five tasks and that the one-third figure is an internal test result.
- Recommended links: Heretic (latest AI News post in English, 2026-12-01-001, blogger-en URL verified live) + 6 AI Video Models Compared (different content type, 2026-11-29-002, blogger-en URL verified live).
- Duplicate check: different topic from 2026-11-25-001 (Jensen Huang returns, NVIDIA stock +30%, a stock story) and 2026-11-13-003 (Jensen Huang resigns, old news). Linked to 2026-11-16-001 Claude Code design skills in the Korean post for the skills topic.
- Video summary share: based on the full video description (timeline and guide summary); more than 40% of the post is cross-verification from official docs, model cards, benchmarks, and papers. No video wording copied.
- Fact/claim split: the "no single model won all five tasks" point is a highlighted block; the one-third cost figure is presented with both the internal test and the LangChain test. Video-only figures are marked "(figures from the video)". Fact/claim blocks close the post.
- No direct quotations. All figures carry their source.
- Image review: all 8 images passed eye check (2026-12-01 08:40). Hero (green chip + open padlock), routing (split paths + chips), fine-tuning (hands tuning a neural net), sandbox (shield + transparent box + magnifier + warning signs) — four distinct compositions, all eight banner lines free of numbers and prices, legible, no text inside the illustrations, teal/dark-blue palette consistent.
