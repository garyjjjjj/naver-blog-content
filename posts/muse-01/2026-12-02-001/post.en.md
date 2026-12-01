---
post_id: "2026-12-02-001"
muse_account: "muse-01"
language: "en"
revision: 1
status: "ready"
title: "Seed Audio 1.5｜One Voice Across Every Clip, Up to 6 Minutes"
category: "AI 뉴스"
targets: ["wordpress-en", "blogger-en"]
tags: ["SeedAudio", "AIVideo", "AIAudio", "ByteDance", "Dreamina", "CapCut", "AIDubbing", "VoiceConsistency", "ShortDrama", "ArtificialIntelligence"]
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

![노트북 화면 속 AI 영상에서 소리 파형이 하나의 목소리로 모이는 장면](images/01-hero-en.jpg)

The era of changing only the voice in an AI video has arrived.
Seed Audio 1.5, unveiled by ByteDance on November 30, is an audio model that creates sound by watching the video.
It splits dialogue, sound effects, and background music into separate tracks and can generate up to 6 minutes in a single run.

```blog
type: text
runs:
  - text: "Seed Audio 1.5 is ByteDance's audio model that creates sound by watching the video, announced on November 30. It splits dialogue, music, and effects into separate tracks, generates up to 6 minutes at once, and lets a voice made once carry into other scenes unchanged."
    style: {bold: true, color: "#007aa6"}
```

Sound has always been an afterthought in AI video. As covered in [MAGI-2 Launch｜An AI Video Model 6.4x Cheaper Than Seedance 2.5](https://aitechnotesen.blogspot.com/2026/11/magi-2-launchan-ai-video-model-64x.html), video models have already entered a race to the bottom on price, but voices still changed from clip to clip. Seed Audio 1.5 goes after exactly that gap.

| Item (checked December 2, 2026) | Detail |
| --- | --- |
| Model | Seed Audio 1.5 (ByteDance Seed team) |
| Announced | November 30, 2026 (official blog, CapCut newsroom) |
| What it does | Creates dialogue, effects, ambience, and music from video |
| Inputs | Text, audio, and video reference, alone or combined |
| Max length | Up to 6 minutes per generation |
| Voice references | Up to 6 clips |
| Dubbing | 30+ languages, aiming to keep voice and emotion |
| Where to use it | Dreamina and CapCut (CapCut rolling out to paid users from December 2) |
| API | Volcano Engine Ark, slated for December 2 (launch unconfirmed) |
| Official price | No price list published at announcement |

```blog
type: heading
level: 2
runs:
  - text: "What changes when sound is made from video?"
    style: {bold: true, color: "#007aa6"}
```

![Until now, AI video models produced dialogue, effects, and background music in a single prompt together with the video.](images/02-img1-en.jpg)

Until now, AI video models produced dialogue, effects, and background music in a single prompt together with the video.
The audio tracks were not separated, so if one effect fired in the wrong place, even a beautiful clip became unusable.
A single bad sound meant spending expensive credits to regenerate the whole video from scratch.
The host called this the biggest problem in making AI videos today (host's view).

Seed Audio 1.5 starts from a different place.
Instead of making sound from text alone, it makes sound by watching the video and listening to the audio.
Video decides the "when": lip movement sets dialogue timing, an object touching sets the effect, a scene change sets the mood and music shift.
Text decides the "what", and the audio reference decides the "who and which voice".
The three inputs are aligned in one shared conditioning space and a single timeline (maker's explanation).

That is why the result differs from making a voice with TTS and pasting it on.
With TTS, lips and expressions often drifted away from the voice, but sound made from the video itself stays in sync.
The host's experiment shows the difference.
In the first scene of a mafia drama made with AI, the heroine Ha-yeon's Korean sounded awkward, so the host replaced only her voice with natural Korean while keeping the video untouched.
The male voice and the alley ambience stayed exactly as they were (host's experiment).

The workflow is simple.
In Dreamina, drop in the video to fix, paste a prompt that lists when each line appears plus the emotion and tone, and generate with Omni Audio.
A prompt-polish button can refine the instructions, and the voice library is there — though the host recommends letting the model build a voice from the scene rather than picking one (host's view).
Generating about 10 seconds cost 14 credits (host's experiment).

```blog
type: text
runs:
  - text: "Keep the video, change only the sound."
    style: {bold: true, background: "#FFF3CD"}
  - text: " When a scene looks right but the voice is off, replacing just the voice instead of regenerating the whole clip is this model's most practical use."
```

```blog
type: heading
level: 2
runs:
  - text: "How much does it cost, and where can you use it?"
    style: {bold: true, color: "#007aa6"}
```

![It is available now in Dreamina and CapCut.](images/03-img2-en.jpg)

It is available now in Dreamina and CapCut.
CapCut says it is rolling out to paid CapCut and Dreamina users from December 2, with US users coming "in the coming weeks".
When users in other regions, including Korea, can actually use it is unconfirmed.
The API was slated for the Volcano Engine Ark platform on December 2, but whether it actually opened that day could not be confirmed.

There is no official price list yet.
ByteDance published no price at announcement, and no official pricing page could be found as of December 1.
Only third-party API platform rates are circulating.
One platform lists scene generation at $0.0026 per second and video dubbing at $0.016 per second, while another charges $0.0025 to $0.004 per second for scene generation.
Rates differ by platform, so that caveat must stay attached.

The host's own spending in Dreamina is separate.
Voice generation with Omni Audio cost 14 credits, and two rounds of audio separation cost 6 credits — 20 credits in total (host's experiment).
Audio separation takes the original video and splits it into the male voice, the female voice, and background sound, at 3 credits per run.
The split tracks can be nudged on the Dreamina canvas timeline in 0.1-second steps.
Not a single frame of the video changes; only the voice does.

The video also says Dreamina Ultra users could use Seed Audio 1.5 at $0.03 per minute for a limited time (video claim).
That price comes from the video itself and was not directly confirmed on an official page.
Whether there is a free tier is unconfirmed.
A voiceover model, SeedTTS 3.0, launched the same day, but Seed Audio 1.5 is the star of this story.

To compare AI video models by price and features at a glance, see [6 AI Video Models Compared｜Prices and Features at a Glance](https://aitechnotesen.blogspot.com/2026/11/6-ai-video-models-comparedprices-and.html). Video got cheap; sound is only now catching up.

```blog
type: heading
level: 2
runs:
  - text: "How far does it go, and where does it stop?"
    style: {bold: true, color: "#007aa6"}
```

![The biggest change is voice consistency.](images/04-img3-en.jpg)

The biggest change is voice consistency.
A voice once made can be fed back in as an audio reference.
After getting Ha-yeon's voice, the host used it as a reference in another scene from the same episode — an emotional scene where she has her passport taken and must go to Korea — and had it act with the same voice.
The result sounded identical to the voice made earlier (host's experiment).
Set one voice file per character, and the same voice carries on when scenes change and episodes continue.

The host also tested generating all sound for a muted scene.
Coffee cup dropping on stone, a man slipping off a chair, Ha-yeon running in with her line — everything was made from the video and the prompt.
The result can be received as separate dialogue, music, and effect tracks, so if one effect sounds off, only that track needs shifting.
The male actor's voice even came out smoother, according to the host (host's view).

ByteDance, however, openly admits the limits.
Its official blog's "Looking ahead" section names four gaps: long and complex generations sometimes miss parts of the instructions; low-resource languages need more high-quality data for prosody and culturally fitting expression; sound can leak into separated tracks; and complex timestamp instructions need more polish.
Hands-on reports add cautions of their own.
A prompt with no spoken lines is rejected, stem separation without naming the music track has repeatedly errored, and a podcast file's stem separation was refused by a copyright filter.

There are performance numbers too.
By ByteDance's own evaluation, voice-separation availability exceeds 96%, timestamp control exceeds 85% availability and 73% high-quality rate, and video-conditioned generation reaches 99.02% in Chinese and 98.68% in English (maker's claim).
But these are all ByteDance's own subjective evaluations with no independent verification.
No citable blind test against competing models exists.
Treat the numbers as reference, and try making something yourself before judging.

```blog
type: text
runs:
  - text: "Treat the numbers as reference, and test it yourself."
    style: {bold: true, background: "#FFF3CD"}
  - text: " Benchmark figures are the maker's own evaluation with no independent verification. Dubbing evaluation is centered on Chinese and English, with no separate Korean figures."
```

```blog
type: text
runs:
  - text: "Confirmed facts — "
    style: {bold: true, color: "#ff008c"}
  - text: "Announced November 30, 2026 (ByteDance Seed official blog and CapCut newsroom); up to 6 minutes per generation, up to 6 voice references, 30+ languages for dubbing, stem separation; available in Dreamina and CapCut; no official price published (as of December 1, 2026); four limits openly admitted. All figures as of December 2, 2026."
```

```blog
type: text
runs:
  - text: "Still claims or the host's view — "
    style: {bold: true, color: "#ff008c"}
  - text: "Omni Audio 14 credits, audio separation 3 credits, 20 credits total, Ultra $0.03 per minute, the Ha-yeon voice swap, and the muted-scene generation come from the host's experiment and the video. The 96%, 85%, and 99.02% figures are ByteDance's own evaluation with no independent verification. Third-party platform rates are not official prices."
```

If you have ever thrown away a clip you liked because of its sound, there is now a way to bring it back.
Keeping the video and changing only the voice, keeping the same voice across scenes — these were the features AI drama makers needed most.
But no official price is out yet, and when it becomes available in Korea is still unconfirmed.
Before trying it, check whether Dreamina offers it to you right now.

## Frequently asked questions

**How do I use Seed Audio 1.5 in Dreamina?**

Drop in the video to fix, paste a prompt listing when each line appears plus the emotion and tone, and generate with Omni Audio. The result comes back as separate dialogue, music, and effect tracks, adjustable on the canvas timeline in 0.1-second steps. The host recommends letting the model build a voice from the scene rather than picking one from the voice library (host's view).

**How much does it cost?**

There is no official price list yet. Third-party API rates are the only figures available, and they differ by platform — scene generation from $0.0026 to $0.004 per second. The host spent 14 credits on voice generation and 3 credits per audio separation in Dreamina (host's experiment). The Ultra $0.03-per-minute limited offer comes from the video and was not directly confirmed on an official page.

**How good is the Korean dubbing?**

In the host's experiment, the heroine's awkward Korean was replaced with natural Korean successfully (host's experiment). But official evaluation centers on Chinese and English, with no separate Korean quality figures. A feature to dub an English original into Korean or Japanese while keeping the same voice is also said to exist.

## Recommended reads

[MAGI-2 Launch｜An AI Video Model 6.4x Cheaper Than Seedance 2.5](https://aitechnotesen.blogspot.com/2026/11/magi-2-launchan-ai-video-model-64x.html)

[6 AI Video Models Compared｜Prices and Features at a Glance](https://aitechnotesen.blogspot.com/2026/11/6-ai-video-models-comparedprices-and.html)

<!-- 본문 끝 -->

## 작업용 출처·이미지 정보 (업로드 제외)

## Sources and manuscript note (not published)

**Sources**
- Success Knowledge Encyclopedia (성공지식백과), "AI 영상 최대 약점 해결! 목소리 일관성 끝판왕 신모델 Seed Audio 1.5 미쳤습니다.. ㄷㄷ", December 1, 2026 (full transcript, browser script panel, December 2, 2026, 0:00–12:28, 12:35, 6,560 views)
- ByteDance Seed official blog, November 30, 2026 — Seed Audio 1.5 announcement, 6-minute generation, 6 voice references, 30+ dubbing languages, stem separation, four openly admitted limits
- CapCut newsroom "Introducing Dola Seed Audio 1.5", November 30, 2026 — rollout to paid users from December 2, US in coming weeks, watermark and C2PA
- TechNode, December 1, 2026 — launch coverage
- Segmind blog, December 1, 2026 — third-party pricing (scene $0.0026/sec, dubbing $0.016/sec, stem separation $0.0009/sec), 400 rejection for prompts without dialogue, 502 stem-separation cases
- GPTOnline — reading of official charts (voice separation 96.91%, video-conditioned Chinese 99.02%, English 98.68%), no independent verification noted
- Figures checked: December 2, 2026

**Manuscript note**
- Three lines: ① Readers — anyone who has thrown away an AI video clip because of its voice ② Question — what Seed Audio 1.5 is, how it differs from earlier audio models, what it costs, where to use it, and its limits ③ Added value — cross-checking the official blog, CapCut newsroom, and third-party hands-on reports to surface the missing official price and unconfirmed API launch, separating the maker's benchmark figures as self-evaluation, and separating the host's experiment (14/3/20 credits) from confirmed facts
- Recommended reads: MAGI-2 (same category AI News, same video workflow) + 6 AI Video Models Compared (blogger-en URL verified; the muse-02 post's English URL is unknown, so the video-comparison post is used instead)
- Duplication check: differs from 2026-11-29-001 MAGI-2 (video pricing vs audio model) and 2026-11-29-002 video model comparison (comparison table vs new model). Ai-Con Lab 0Y0UyJqJkks (free app building, 2026-12-01) kept as a candidate.
- Transcript share: key experiment, credits, and workflow from the 12:35 transcript; under 60% of the article (official announcement, pricing research, limits, and benchmark cross-checks make up 40%+)
- Fact/interpretation split: host experiments and quotes marked "(host's experiment)" / "(host's view)", maker figures marked "(maker's explanation)" / "(maker's claim)". Summarized in the fact/claim blocks.
- Quotes: no direct quotes (transcript sentences paraphrased in our own words).
- Image check: all 4 images passed direct eye inspection before staging (December 2, 2026). 01-hero laptop + rainy alley scene + waveform converging into one voice, matches the headline promise. 02-img1 three input streams merging into one timeline on a monitor, matches the inputs section. 03-img2 mixing console + three separated tracks, matches the stem-separation section. 04-img3 one actress in three scenes (car, rainy street, cafe) joined by one waveform, matches the consistency section. All 4 compositions and subjects differ, one system (teal-navy palette, consistent banner type), banner legible, no broken text in images. No fixes. No prices or figures.
