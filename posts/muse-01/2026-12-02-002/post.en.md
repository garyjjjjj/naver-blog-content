---
post_id: "2026-12-02-002"
muse_account: "muse-01"
language: "en"
revision: 1
status: "ready"
title: "Nvidia Halts AI Server Shipments to 4 Southeast Asian Countries｜China's Workaround Narrows"
category: "AI 뉴스"
targets: ["wordpress-en", "blogger-en"]
tags: ["Nvidia", "AIChips", "ExportControls", "SoutheastAsia", "ChinaAI", "DataCenters", "USCommerceDept", "Semiconductors", "AIServers", "ArtificialIntelligence"]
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

![항구에 멈춰 선 서버 랙과 적색 차단 바가 있는 선적 장면](images/01-hero-en.jpg)

Nvidia has halted shipments of AI servers to four countries — Malaysia, Singapore, Thailand, and Indonesia.
The news broke on November 26, local time.
Server makers such as Dell and Supermicro told customers in those countries that ordered units could not be shipped.

```blog
type: text
runs:
  - text: "Reports on November 26 said Nvidia has halted AI server shipments to four Southeast Asian countries. It started with a new US Commerce Department rule in effect since November 19, aimed at the workaround of Chinese firms renting compute from data centers in Southeast Asia."
    style: {bold: true, color: "#007aa6"}
```

Nvidia has been in the news all month. Jensen Huang returned as CEO on November 23 and the stock jumped more than 30% in a day, as covered in [Jensen Huang Is Back｜Nvidia Stock Soars 30% in 11 Days](https://aitechnotesen.blogspot.com/2026/11/jensen-huang-is-backnvidia-stock-soars.html). Three days later came this story — not about the stock, but about the supply chain.

| Item (checked December 2, 2026) | Detail |
| --- | --- |
| Reported | November 26, 2026 (Financial Times, three sources; Reuters and WSJ same day) |
| Halted | AI server shipments to Malaysia, Singapore, Thailand, Indonesia |
| Who ordered it | Nvidia's instruction to manufacturing partners (reported; no company confirmation) |
| The rule behind it | US Commerce Department BIS interim final rule, announced November 16, effective November 19 |
| What the rule does | Export licenses required for 5 countries (the 4 plus Brazil); existing data centers must get licenses within 90 days |
| 90-day deadline | Around February 17, 2027 |
| Resumption | No date set |

```blog
type: heading
level: 2
runs:
  - text: "What exactly stopped?"
    style: {bold: true, color: "#007aa6"}
```

![What stopped is not exports of chips themselves, but shipments of servers containing them.](images/02-img1-en.jpg)

What stopped is not exports of chips themselves, but shipments of servers containing them.
AI servers assembled by manufacturing partners such as Dell and Supermicro are not going to customers in the four countries.
Which models are affected is not in the reports.
No report names the H200, B200, or Blackwell — only "servers with advanced AI chips".
The total value and volume of halted orders have not been reported either.

The halt itself is not officially confirmed.
The Financial Times reported it citing three sources, and Reuters and The Wall Street Journal carried the same story the same day.
Nvidia declined to comment, and Dell and Supermicro did not respond to requests.
Singapore Deputy Prime Minister Gan Kim Yong said on November 27 that he had not confirmed whether Nvidia really stopped shipments.
So this article says "reports say Nvidia instructed partners to halt", not "Nvidia halted".

There is no end date either.
The Wall Street Journal called it a halt "with no end date", and the Financial Times described it as lasting "while reviewing compliance with the new export controls".
Some reports cite sources calling it a temporary step until the Trump administration's final guidance comes out — again, anonymous sources.

```blog
type: text
runs:
  - text: "The halt is still at the reporting stage."
    style: {bold: true, background: "#FFF3CD"}
  - text: " Neither Nvidia, Dell, nor Supermicro has officially confirmed it. The halt should not be written as an established fact; the gap between the reports and the official positions matters."
```

```blog
type: heading
level: 2
runs:
  - text: "Why did Southeast Asia become the workaround?"
    style: {bold: true, color: "#007aa6"}
```

![The rule targets "renting".](images/03-img2-en.jpg)

The rule targets "renting".
Chinese firms that cannot buy the latest Nvidia chips directly have been renting them from data centers in Southeast Asia through the cloud.
The workaround was not only physical smuggling, but remote rental of compute.

The scale is only available as estimates.
The Institute for Progress estimated in an October report that overseas data centers reached through remote access supply about 24% of China's AI compute, and three-quarters of that sits in Southeast Asia.
The same report put smuggled chips at about 22%.
Together, the two routes add up to about 45%.
But these are estimates, not measured figures — that must be stated clearly.
The same report also projects remote access rising to 31% by the end of 2027.

There were smuggling cases too.
Singapore prosecutors charged Chinese businessman Li Ming and others in February 2025 with buying Supermicro servers under the pretense of use by a Singapore cloud firm, then routing them through Malaysia to a third country, in deals worth about $390 million.
The trial is ongoing and the charges are unproven.
Singapore-based cloud firm Megaspeed bought about $4.6 to $4.8 billion worth of Nvidia equipment from 2024 to 2025, and the US Commerce and Justice Departments are investigating possible export-control violations.
No violation has been found.
China's Inspur affiliate Aivres sent about $3 billion worth of Blackwell-based servers to Southeast Asia, some of which went to firms providing compute to Alibaba and ByteDance, according to a New York Times report.

The new rule takes direct aim at this flow.
The Commerce Department's Bureau of Industry and Security published the interim final rule "Addressing Remote Access to Advanced Semiconductors" on November 16, effective November 19.
It has two pillars.
First, exports of advanced semiconductors to overseas data centers providing compute above a threshold (12 million aggregate TPP) to firms in countries of concern, including China, require a license — and data centers already providing such services must obtain one within 90 days.
Second, exports, reexports, and in-country transfers of advanced semiconductors to five countries — Indonesia, Malaysia, Singapore, Thailand, and Brazil — require a license.
BIS designated the five as facing "higher-than-normal diversion risk".
The same rule formally repealed the Biden-era AI Diffusion Rule.

News of the halt came exactly one week after the rule took effect.
According to Nikkei, at least two server partners had already halted Southeast Asia shipments on their own by November 20, before Nvidia's instruction.
One stopped on legal advice "despite no legal issue", and another decided to apply for new licenses for orders after November 19.
The industry started stopping first; Nvidia's instruction followed.

```blog
type: heading
level: 2
runs:
  - text: "The 90-day clock — what happens next?"
    style: {bold: true, color: "#007aa6"}
```

![Confusion on the ground is already growing.](images/04-img3-en.jpg)

Confusion on the ground is already growing.
One cloud executive said, "The 90-day clock is ticking, but nobody knows how to apply for a license" (video report).
The 90 days the new rule gave existing data centers ends in mid-February 2027.
Whether a path to licenses opens before then will decide whether newly built Southeast Asian data centers can bring in chips and run them.

Funding has shaken too.
A Singapore cloud firm that planned to install Nvidia GPUs in a Malaysian data center and rent compute to ByteDance, the maker of TikTok, reportedly lost a bank loan worth about $500 million.
The video puts it at about 670 billion won (video figure).
Sources differ slightly on the amount — Chosun Biz reported $480 million, FT-linked coverage about $500 million.
Either way, "about $500 million" is the safe way to put it.

Chip sellers have also changed their threshold, the video reports.
Clouds that rent even a little compute to Chinese firms are reportedly being told Nvidia chips will not be sold to them.
Previously, sales were refused only when more than half of the compute was rented to Chinese firms — so the threshold has effectively vanished (video report).
This threshold change comes from the video and was not directly confirmed in major press coverage.

The market reaction was muted.
November 26 was Thanksgiving, so US markets were closed and there was no same-day reaction.
On November 25 the stock closed at $149.30, down 3.91% — but that was trading before the FT report, overlapping with S&P putting Nvidia's AA rating on CreditWatch negative review the same day.
On November 27, in shortened trading, it closed at $150.49, up 0.80%, while the semiconductor index rose about 5% and Micron gained 7.39% and AMD 4.15%.
The stock did not fall sharply after the halt reports; it was more left out of the chip rally.

```blog
type: text
runs:
  - text: "The US government did not order the halt."
    style: {bold: true, background: "#FFF3CD"}
  - text: " The new rule is a licensing system, not a shipment ban. The halt was Nvidia's preemptive step after the rule took effect (as reported). Brazil is among the five countries under the rule, but not among the four under the halt."
```

```blog
type: text
runs:
  - text: "Confirmed facts — "
    style: {bold: true, color: "#ff008c"}
  - text: "BIS interim final rule announced November 16, 2026, effective November 19; licenses required for 5 countries, existing data centers to get licenses within 90 days (around February 17, 2027); AI Diffusion Rule formally repealed; FT and WSJ halt reports on November 26; no official confirmation from Nvidia, Dell, or Supermicro; Deputy PM Gan Kim Yong's unconfirmed remark on November 27. All figures as of December 2, 2026."
```

```blog
type: text
runs:
  - text: "Still claims or estimates — "
    style: {bold: true, color: "#ff008c"}
  - text: "The halt itself and the lack of an end date come from FT and WSJ sources. Remote access at about 24% and smuggling at about 22% are IFP estimates. The Aolani loan is $480 million to about $500 million depending on the source. The sales-threshold change (half to any amount) comes from the video. The Li Ming case is in trial with charges unproven, and Megaspeed has no violation finding."
```

China's routes to AI compute are clearly narrowing.
Buying directly was already blocked, renting now needs a license, and shipments have stopped at the supply stage.
But this halt is still at the reporting stage, not a confirmed company decision, and nobody yet knows how license reviews will work within 90 days.
The answer comes in mid-February, when the clock stops.

## Frequently asked questions

**Did the US government order the shipment halt?**

No. The Commerce Department's new rule is a licensing system for five countries, not an order to halt shipments outright. Nvidia's halt was reported as a preemptive compliance step, and the companies involved have not officially confirmed it.

**When will shipments resume?**

No date has been set. The 90-day window for existing data centers to obtain licenses ends around February 17, 2027. How the application process and review criteria are set up before then is the key question. If a licensing path opens, shipments could resume — but nothing is settled yet.

**Does this affect Korean companies or consumers?**

Korea is not among the four countries, so there is no direct impact. But Korean firms that invested in Southeast Asian data centers or use clouds there could face indirect effects such as chip supply delays or loan holds. No case of direct impact has been reported.

## Recommended reads

[Jensen Huang Is Back｜Nvidia Stock Soars 30% in 11 Days](https://aitechnotesen.blogspot.com/2026/11/jensen-huang-is-backnvidia-stock-soars.html)

[Nvidia Goes Open Source｜Free AI Tools for Claude Code](https://aitechnotesen.blogspot.com/2026/11/nvidia-goes-open-sourcefree-ai-tools.html)

<!-- 본문 끝 -->

## 작업용 출처·이미지 정보 (업로드 제외)

## Sources and manuscript note (not published)

**Sources**
- AI Slash, ""중국에 조금이라도 빌려주면 안 판다"…엔비디아 칩 판매 문턱이 사라졌다 | Quick SLASH", November 30, 2026 (full transcript, browser script panel, December 2, 2026, 0:00–2:20, 2:43, 154 views)
- Financial Times report (via Reuters/CNA), November 26, 2026 — Nvidia's halt instruction to manufacturing partners, three sources, Dell and Supermicro customer notices
- Wall Street Journal, November 26, 2026 — same report, halt with no end date
- BIS interim final rule (Federal Register public inspection 2026-23529), published November 19, 2026 — 5-country licensing, 90-day license window, AI Diffusion Rule repeal
- Gibson Dunn, November 18, 2026 — rule analysis
- Nikkei Asia, November 20–21, 2026 — partners' earlier independent halts; Grace Blackwell 200 NVL72 rack from about $5 million, B200 from about $500,000
- Chosun Biz, November 26, 2026 — Aolani $480 million loan hold / CNA-FT about $500 million
- WSJ citing IFP — remote access about 24%, smuggling about 22% estimates
- Le Monde, November 25, 2026 — Li Ming case (about $390 million), Megaspeed (about $4.6 billion, 136,000+ units)
- Korea JoongAng Daily English (citing NYT) — Aivres Blackwell servers about $3 billion
- TradingKey, Admiral Markets — share prices (November 25 $149.30, -3.91%; November 27 $150.49, +0.80%; November 23 +31.48%, $165.05), S&P CreditWatch
- Figures checked: December 2, 2026

**Manuscript note**
- Three lines: ① Readers — general readers asking what exactly is blocked and how the workaround worked ② Question — what stopped, why Southeast Asia became the workaround, and what happens after the 90 days ③ Added value — cross-checking the BIS rule text, FT, WSJ, and Nikkei to correct the "government order" misunderstanding, separating the halt as a reporting-stage fact, marking IFP figures as estimates, and noting the source range on the Aolani loan in the fact/claim split
- Recommended reads: Jensen Huang's return (same category AI News, most recent Nvidia post) + Nvidia Goes Open Source (2026-12-01-002, blogger-en URL verified; the muse-02 post's English URL is unknown, so the Nvidia open-source post is used instead)
- Duplication check: differs from 2026-11-25-001 Jensen Huang's return (stock and CEO vs supply chain and export controls) and 2026-12-01-002 Nvidia open source (open-source tools vs export halt). SpaceX StarMind (A-AeEX2rBDQ) and fake-expert ads (sFgcJGPIstY) kept as candidates.
- Transcript share: rule, 90 days, Aolani, and sales threshold from the 2:43 transcript; under 60% of the article (BIS text, FT, WSJ, Nikkei, IFP, and market cross-checks make up 40%+)
- Fact/interpretation split: halt and threshold change marked "(as reported)" / "(video report)", IFP figures marked as estimates, Li Ming and Megaspeed noted as unproven/no finding. Summarized in the fact/claim blocks.
- Quotes: one direct quote (cloud executive on the 90-day clock — anonymous speaker, video report, November 30, 2026). The correction of the "government order" misunderstanding is in our own words.
- No mid-body link (b): no related post fit between subheadings 2 and 3, so none was added (rule: do not add a link without relevance). One mid-body link after the intro (Jensen Huang post).
- Image check: all 4 images passed direct eye inspection before staging (December 2, 2026). 01-hero port + server rack + barrier, matches the halt section. 02-img1 Southeast Asian data center + network cables, matches the workaround section. 03-img2 document + wall clock, matches the rule section — banner number ("90-Day") broke the no-numbers rule, replaced with "A New Rule, the Clock Is Ticking", regenerated and re-checked (1 fix). 04-img3 stalled construction site + covered server crates, matches the funding section. All 4 compositions and subjects differ, one system (navy-teal palette, consistent banner type), banner legible, no broken text in images. No prices or figures.
