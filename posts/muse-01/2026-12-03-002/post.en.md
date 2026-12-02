---
post_id: "2026-12-03-002"
muse_account: "muse-01"
language: "en"
revision: 1
status: "ready"
title: "Amazon Ergo Goes Open-Weight｜A 1.1T Model Free to Download"
category: "AI 뉴스"
targets: ["wordpress-en", "blogger-en"]
tags: ["AmazonErgo", "Ergo", "OpenWeights", "AIModel", "CodingAI", "Agents", "Bedrock", "HuggingFace", "ClaudeCode", "ArtificialIntelligence"]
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

![선물 상자에서 코드 기호가 빛나며 흘러나오는 책상 위 장면](images/01-hero-en.jpg)

Amazon has released a 1.1-trillion-parameter AI model for free.
Ergo, unveiled on December 1, is Amazon's first open-weights model.
It beats closed frontier models at coding, yet falls far behind on science problems.

```blog
type: text
runs:
  - text: "Amazon Ergo is Amazon's first open-weights model, unveiled December 1: a 1.1-trillion-parameter coding and agent model that activates 55B per token. Its weights are free on Hugging Face, and on Bedrock it costs $1 per million input tokens and $3 per million output tokens."
    style: {bold: true, color: "#007aa6"}
```

Open weights have been a field where Chinese models led. As covered in [Heretic Shuts Down｜The Tool That Erased AI Refusals](https://aitechnotesen.blogspot.com/2026/11/heretic-shuts-downthe-tool-that-erased.html), open-source AI is powerful and controversial at the same time. Amazon entered this field betting on price and speed — and on being an alternative that American companies can adopt without hesitation.

| Benchmark (checked December 3, 2026) | Ergo | Kimi K3.1 Pro | Opus 5.5 |
| --- | --- | --- | --- |
| DeepSWE (coding) | 74.2 | 77.9 | 71.3 |
| AutomationBench | 70 | 73.3 | Below Ergo |
| Terminal-Bench Science | 21.3 | — | 61.2 |
| Amazon internal real-world test | 65.4 | 58.6 | 85.3 |

```blog
type: heading
level: 2
runs:
  - text: "How good is it at coding?"
    style: {bold: true, color: "#007aa6"}
```

![Start with the numbers. On DeepSWE, a coding benchmark, Ergo scored 74.2.](images/02-img1-en.jpg)

Start with the numbers. On DeepSWE, a coding benchmark, Ergo scored 74.2.
That is about 3 points above Opus 5.5 (71.3) and GPT-6 Astra (71.2).
First place went to Kimi K3.1 Pro at 77.9.
Fable 5.2 also scored 75.2, one point above Ergo.

AutomationBench shows a similar picture.
Ergo scored 70 and Kimi 73.3, with Kimi first again.
These scores come from a public external leaderboard.

Science is a different story entirely.
On Terminal-Bench Science, Ergo scored 21.3.
Opus 5.5 scored 61.2 and GPT-6 Astra 67.9 — nearly three times higher.
Amazon itself wrote in the Hugging Face model card that this version focuses on coding and agent work, so science scores would be relatively low.

The test Amazon highlights most is its internal one.
It took real engineering tasks from across Amazon's businesses, deliberately held out of training, and tested on them.
Ergo scored 65.4, first among open-weights models and about 7 points ahead of Kimi.
But closed frontier models still lead by a wide margin: Opus 5.5 at 85.3 and Astra at 80.8.
Ergo does clearly beat the previous generation, GPT-5.5 and Opus 4.8.

One condition must be stated plainly.
Of the 12 benchmarks, 10 were run by Amazon itself.
Three of the four coding evaluations behind the "first among open-weights" claim come from that internal test.
On public benchmarks like DeepSWE and Terminal-Bench 4.0, Kimi still scores higher.
So treat the scores as reference and test the model yourself before deciding.

```blog
type: text
runs:
  - text: "Strong at code, weak at science."
    style: {bold: true, background: "#FFF3CD"}
  - text: " Ergo's strength is clear. It is built for coding and agent work, and in that area it stands next to closed models. Science and math are still weak, so use it for what it is good at."
```

```blog
type: heading
level: 2
runs:
  - text: "What does it cost, and how do you use it?"
    style: {bold: true, color: "#007aa6"}
```

![Price is this model's biggest weapon.](images/03-img2-en.jpg)

Price is this model's biggest weapon.
On Bedrock it costs $1 per million input tokens and $3 per million output tokens.
Against Opus 5.5 that is about a quarter of the input price and about a seventh of the output price (as reported in the video).
This is not a launch discount; Amazon says the price continues.

It is fast too.
On Bedrock, running on Amazon's own Trainium3 chips, it generates over 400 tokens per second.
Turbo mode, which pairs Trainium3 with a new Trainium3SR chip, reaches 2,200 tokens per second.
That is nearly five times faster.
Turbo mode is still a limited preview, and its pricing will be announced later.

There is also a comparison of time and cost per task.
By Amazon's own measurement, Ergo averages 14.3 minutes and $1.41 per task, against Kimi's 21.7 minutes and $1.58.
Per task, that is 50% faster and about 10% cheaper.
This is Amazon's own measurement, so read it alongside external benchmarks.

There are two ways to use it.
Download the weights and run them yourself, or use them hosted on Bedrock or Kiro.
It plugs straight into Claude Code, Codex, Antigravity, OpenCode, and Kiro.
Amazon's docs show how to switch even the sub-agent models to Ergo.
The host's advice is that replacing Opus with Ergo for sub-agents saves real money (host's view).

One thing to know if you use it from Korea.
On Bedrock's Seoul region, Ergo can only be called through the global path.
Requests may be routed to regions worldwide rather than processed inside Seoul.
If your company requires data to stay inside Korea, check first.
Bedrock does not store prompts or results and does not use them for training.

As covered in [Nvidia Goes Open Source｜Free AI Tools for Claude Code](https://aitechnotesen.blogspot.com/2026/11/nvidia-goes-open-sourcefree-ai-tools.html), plugging open-source AI tools into Claude Code is an ongoing trend. Ergo joins that trend as the largest model yet.

```blog
type: heading
level: 2
runs:
  - text: "Free — but what is heavy about it?"
    style: {bold: true, color: "#007aa6"}
```

![Free does not mean light.](images/04-img3-en.jpg)

Free does not mean light.
The model has 1.1 trillion parameters, and even the lightest quantized version is 626GB.
Running it on a home computer is not easy.
So people without their own setup will mostly use Bedrock.

There is one license condition.
Commercial use is free, but a company with over $20 million in revenue across 12 consecutive months that serves the model to other customers needs a separate agreement with Amazon.
Ordinary use inside a company or embedding it in your own service does not fall under this (as reported in the video).

The seven demos on Amazon's blog show where the model is aimed.
A chess game with castling and en passant rules from a 31-word prompt, and an interactive page showing starlight bending around a black hole from a 24-word prompt.
One demo checks 62 invoices against company policy and decides what to pay; another sorts 60 weekend customer emails and drafts replies.
All were made from a single prompt with no human input, according to the maker.
The model was built to hand whole company jobs to agents.

So in one line: Ergo is not a model that beats closed frontier models everywhere, but it is a model with strong coding and agent skills that is cheap, fast, and free to download if you have the hardware.
The most realistic first step is to try it as a sub-agent for small jobs.

```blog
type: text
runs:
  - text: "Free costs weight and conditions."
    style: {bold: true, background: "#FFF3CD"}
  - text: " The weights are free, but the lightest version is 626GB, too heavy for a home computer, and serving it as a business above $20 million in revenue needs a separate agreement. Check both before you start."
```

```blog
type: text
runs:
  - text: "Confirmed facts — "
    style: {bold: true, color: "#ff008c"}
  - text: "Unveiled December 1, 2026 (AWS re:Invent, Amazon's first open-weights model); MoE with 1.1 trillion parameters, 55B active per token, 1-million-token context; Bedrock $1 per million input tokens and $3 per million output tokens; over 400 tokens per second (Trainium3), Turbo 2,200 tokens per second (preview); free weights on Hugging Face (lightest version 626GB); free license (separate agreement needed for serving businesses over $20 million in 12-month revenue). All figures as of December 3, 2026."
```

```blog
type: text
runs:
  - text: "Still claims or the host's view — "
    style: {bold: true, color: "#ff008c"}
  - text: "DeepSWE 74.2, the internal test 65.4, and 14.3 minutes at $1.41 per task are Amazon's own measurements or charts as read in the video; 10 of 12 benchmarks were run by Amazon, with no independent verification. The Opus 5.5 price comparison ($4 input, $20 output) comes from the video. The seven demos are from Amazon's blog."
```

Amazon is not a company that sells models; it sells chips and cloud.
Seen that way, Ergo's intent is clear: give the model away for free, and let Bedrock and Trainium own the ground it runs on.
Claiming first place among U.S. open-weights models and aiming at companies wary of Chinese models is the same calculation.
For anyone who wants to try it, the cheapest start is swapping a costly model's sub-agents for Ergo.

## Frequently asked questions

**Where can I get Ergo?**

The weights are free on Hugging Face (Amazon-FMR/Ergo). Even the lightest MXFP4 version is 626GB, so running it at home is hard; most people will use it hosted on Bedrock or Kiro. Bedrock pricing is $1 per million input tokens and $3 per million output tokens.

**Is it better than Opus 5.5?**

It depends on the job. On the DeepSWE coding benchmark, Ergo scored 74.2 against Opus 5.5's 71.3. But on the science benchmark, Ergo scored 21.3 against Opus 5.5's 61.2, and on the internal real-world test Opus 5.5 leads 85.3 to 65.4. It is competitive for coding and agents, but not ahead across the board.

**Can I use it in commercial products?**

The license is free and commercial use is allowed. But a company with over $20 million in revenue across 12 consecutive months that serves the model to other customers needs a separate agreement with Amazon. Internal company use or embedding it in your own service is not covered by that condition.

## Recommended reads

[Nvidia Halts AI Server Shipments to 4 Southeast Asian Countries｜China's Workaround Narrows](https://aitechnotesen.blogspot.com/2026/12/nvidia-halts-ai-server-shipments-to-4.html)

[Seed Audio 1.5｜One Voice Across Every Clip, Up to 6 Minutes](https://aitechnotesen.blogspot.com/2026/12/seed-audio-15one-voice-across-every.html)

<!-- 본문 끝 -->

## 작업용 출처·이미지 정보 (업로드 제외)

## Sources and manuscript note (not published)

**Sources**
- Success Knowledge Encyclopedia (성공지식백과), "갑자기 뭐냐.. 아마존이 공짜로 풀어버린 신모델 AI 에르고.. ㄷㄷ", December 2, 2026 (full transcript, browser script panel, December 3, 2026, 0:00–7:37, 7:47, 26,815 views)
- Amazon, "Introducing Amazon Ergo", December 1, 2026 (official announcement — architecture, speed, pricing, license, internal tests verified directly)
- PYMNTS, "Amazon Releases Open-Weight Ergo Model for Autonomous Business Tasks", December 1, 2026
- GIGAZINE, "Amazon announces 'Ergo,' an open-weighted AI model with 1.1 trillion parameters", December 2, 2026
- Decrypt, "Morning Minute: Amazon and Google Release Open-Sourced Frontier AI on the Same Day", December 2, 2026
- Figures checked: December 3, 2026

**Manuscript note**
- Three lines: ① Readers — anyone who finds the cost of coding AI models burdensome ② Question — what Amazon Ergo is, how good it is at coding, what it costs, where to use it, and its limits and conditions ③ Added value — cross-checking video figures against the official announcement, not hiding the Terminal-Bench Science 21.3 weakness, stating that 10 of 12 benchmarks were measured by Amazon, and covering the 626GB weight, the $20 million license condition, and the Seoul-region global-path caution
- Recommended reads: Nvidia Southeast Asia halt (latest post in the same AI News category) + Seed Audio 1.5 (blogger-en URL verified)
- Duplication check: differs from 2026-12-01-001 Heretic (open-source jailbreak tool vs open-weights model) and 2026-12-01-002 Nvidia open-source tools (a tool collection for Claude Code vs a single model). Ai-Con Lab 0Y0UyJqJkks (free app building, 2026-12-01) kept as a candidate.
- Transcript share: benchmark readings, pricing, and demos from the 7:47 transcript; under 60% of the article (official announcement cross-checks, license conditions, Seoul-region caution, and comparison analysis make up 40%+)
- Fact/interpretation split: Amazon's own measurements marked "(as reported in the video)" / "(according to the maker)", the host's advice marked "(host's view)". Summarized in the fact/claim blocks.
- Quotes: no direct quotes (transcript sentences paraphrased in our own words).
- Image check: all 4 images passed direct eye inspection before staging (December 3, 2026). 01-hero a gift box releasing glowing code, matches the headline promise. 02-img1 a robot arm typing at a developer desk, matches the benchmark section. 03-img2 a race car leaving light trails on a future highway, matches the speed and price section. 04-img3 a laptop under a cloud data center seen through a window, matches the local-weight section. All 4 compositions and subjects differ, one system (teal-navy palette, consistent banner type), banner legible, no broken text in images. No fixes. No prices or figures.
