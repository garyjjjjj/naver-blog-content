---
post_id: "2026-12-04-001"
muse_account: "muse-01"
language: "en"
revision: 1
status: "ready"
title: "Claude Found a Crack in Encryption｜NSA Orders an Immediate Switch"
category: "AI 뉴스"
targets: ["wordpress-en", "blogger-en"]
tags: ["Claude", "Anthropic", "Encryption", "QuantumCryptography", "NSA", "AISafety", "LatticeCryptography", "Cybersecurity", "ArtificialIntelligence", "RiemannHypothesis"]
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

![밤 도시 위에 빛나는 격자 자물쇠가 떠 있는 장면](images/01-hero-en.jpg)

Encryption is not broken.
Yet on December 2, the US National Security Agency told the operators of national security systems to switch their encryption right away.
The reason is four papers Anthropic published on November 30, a theoretical crack in lattice cryptography found by an unreleased Claude model.

```blog
type: text
runs:
  - text: "On November 30, Anthropic published four research papers on lattice cryptography, discovered by an unreleased Claude model. The attack is theoretical, so the encryption we use today is safe. Even so, the NSA ordered an immediate switch to post-quantum encryption for national security systems on December 2, and eight big tech companies urged the same acceleration that day."
    style: {bold: true, color: "#007aa6"}
```

This is not the first time an AI lab has kept a discovery inside. As covered in [OpenAI's Internal Models｜Why They Are Too Powerful to Release](https://aitechnotesen.blogspot.com/2026/11/openais-internal-modelswhy-they-are-too.html), models too powerful to release are staying inside labs more and more often.

| Date (2026) | What happened |
| --- | --- |
| Nov 12 | OpenAI's chief research officer told researchers to stop using AI on math problems that could break cryptography (The Information report, as cited in the video) |
| Nov 16 | Anthropic shared the math results with a small group of cryptographers |
| Nov 25 | Scott Aaronson blogged that AI labs were sitting on cryptography bombshells |
| Nov 29 | An Anthropic security engineer posted a link to the Cryptography Incident Review Group (CIRG) website |
| Nov 30 | Anthropic published four lattice cryptography papers and announced a delay of at least six weeks for its next model's pretraining |
| Dec 2 | NSA ordered an immediate switch to post-quantum cryptography for national security systems; eight companies backed the call |

```blog
type: heading
level: 2
runs:
  - text: "What exactly did Claude find?"
    style: {bold: true, color: "#007aa6"}
```

![Encryption is a lock.](images/02-img1-en.jpg)

Encryption is a lock.
From the padlock in your browser to bank logins, messaging apps, and software update checks, almost all trust on the internet rests on encryption.
Each lock is built from a math problem that is easy to set up in one direction and extremely hard to undo.

The new locks the world is switching to are built on lattice cryptography.
The problem is finding the closest point in a grid with hundreds of dimensions, something not even a quantum computer was supposed to have a shortcut for.
The US standards agency NIST published its first post-quantum standards in August 2024, and two of the main ones are ML-KEM and ML-DSA.
Signal, iMessage, Chrome, and Cloudflare have already started switching, and Cloudflare says 73% of the human traffic through its network is already protected with post-quantum encryption.

```blog
type: text
runs:
  - text: "What lattice cryptography is — "
    style: {bold: true, color: "#ff008c"}
  - text: "Encryption whose security rests on finding the closest point in a grid of hundreds of dimensions. A 'structured lattice' has a repeating pattern built in, which makes it small and fast enough for phones and browsers. An 'unstructured lattice' has no pattern, so it is bulkier and slower, but gives an attacker less to work with."
```

What Claude found is a theoretical shortcut against structured lattices.
An internal research Claude model discovered it, and AI models wrote the proofs, which a computer then checked.
The four papers run to more than 540 pages, with 132 main theorems verified by computer.
The other three papers actually strengthened the case for unstructured lattices.
So the finding lowers long-term confidence in two new standards (ML-KEM and ML-DSA). It is not a key that opens the door today.

```blog
type: heading
level: 2
runs:
  - text: "So is anything at risk right now?"
    style: {bold: true, color: "#007aa6"}
```

![No.](images/03-img2-en.jpg)

No.
The independent review group CIRG called the scale of the attack "galactic."
Even the smallest real-world versions of the standards would need more than 2 to the power of 1,000 quantum operations to break, by its estimate.
That is a number with more than 300 zeros, and Cloudflare said running it would need more resources than exist in our galaxy.

```blog
type: text
runs:
  - text: "The encryption we use today is safe."
    style: {bold: true, background: "#FFF3CD"}
  - text: " Anthropic said the results have no practical, real-world consequences for today's security systems, and that it tested whether the method could be pushed further to threaten widely used security systems — and it could not. The security firm Trail of Bits put it simply: do nothing."
```

Bitcoin is not the target of this research either.
The elliptic-curve cryptography Bitcoin uses rests on different math from lattice cryptography.
Anthropic also said it found no improvement at all in attacks using ordinary, non-quantum computers.
So bank accounts, messages, and passwords did not suddenly become unsafe today.

As covered in [OpenAI Director Warns｜AI Takeover Risk in 6 to 12 Months](https://aitechnotesen.blogspot.com/2026/11/openai-director-warnsai-takeover-risk.html), judgments made inside labs are leaking out faster and faster. This time, too, the rumors moved before the announcement did.

```blog
type: heading
level: 2
runs:
  - text: "Then why is the NSA telling everyone to switch now?"
    style: {bold: true, color: "#007aa6"}
```

![The NSA's wording is strange.](images/04-img3-en.jpg)

The NSA's wording is strange.
It said "frontier SI companies have engaged with the US government to responsibly disclose recent discoveries that impact the security of some cryptographic systems currently in use."
But it did not say which companies, or what they found.
Anthropic's papers were about the new locks, while the NSA cited discoveries about the locks in use today.
Some people read that as a sign there may be another, undisclosed discovery.
The NSA has not confirmed that.

```blog
type: text
runs:
  - text: "Swapping the locks takes years."
    style: {bold: true, background: "#FFF3CD"}
  - text: " NIST plans to phase out today's older encryption after 2030 and ban it completely after 2035. Google has set itself a deadline of 2029 to finish its own switch. The UK's cyber security agency says big organizations should finish by 2035."
```

What experts really worry about is the gap in speed.
Aaronson wrote that decades of mathematical research now happen in weeks, while switching the world's locks does not happen in weeks — it takes years.
CIRG said it is reasonable to expect the attack to be improved in the near future.
There is precedent.
In 2022, SIKE, a NIST finalist, was broken by two researchers in Belgium in about 10 minutes on a single core of an ordinary computer, and Rainbow fell to a paper titled "Breaking Rainbow Takes a Weekend on a Laptop."
Back then, humans did the breaking.
Now AI grinds through this kind of math every day without sleep.

What to do now is not dramatic.
Experts recommend crypto agility: build systems so that if one lock ever breaks, you can swap in another one quickly instead of being stuck with it for 20 years. They also recommend hybrids, two different locks built on completely different math used at the same time, so an attacker would have to break both.
Signal already uses a hybrid.
For individuals, keeping phones, browsers, and apps updated is enough.
The new locks arrive quietly through those updates.

```blog
type: text
runs:
  - text: "Confirmed facts — "
    style: {bold: true, color: "#ff008c"}
  - text: "Anthropic published four papers on November 30 (more than 540 pages, 132 main theorems verified by computer), targeting ML-KEM and ML-DSA. Breaking the smallest real-world versions would need more than 2 to the power of 1,000 quantum operations (CIRG estimate). RSA and elliptic-curve cryptography are unaffected. No improvement was found for attacks on ordinary computers. The NSA ordered an immediate switch on December 2, backed by Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle. Next-model pretraining was delayed by at least six weeks (November to January 2026). All figures are as of December 4, 2026."
```

```blog
type: text
runs:
  - text: "Still a claim or unconfirmed — "
    style: {bold: true, color: "#ff008c"}
  - text: "Whether the NSA's cited discovery is Anthropic's paper or something else undisclosed is unconfirmed (the NSA named no companies or algorithms). The OpenAI internal instruction is at the reporting stage (The Information, as cited in the video), and OpenAI declined to comment. The idea that quantum computers could break encryption 'by 2029' is an expert estimate, not a settled date. That the attack 'will be improved in the near future' is CIRG's judgment."
```

Follow this story long enough and it comes down to speed.
AI finds a crack in weeks, while swapping every lock in the world takes years.
That gap is the real story here.
By the time the next paper comes out, the first thing to check will be where the next crack appeared.

## Frequently asked questions

**Are my bank account and passwords safe?**

Yes. This attack is theoretical, and even the smallest real-world standards would need more than 2 to the power of 1,000 quantum operations to break. Trail of Bits advises doing nothing. Still, keep your phone, browser, and apps updated — that is how the new locks reach you.

**Is Bitcoin fine?**

The elliptic-curve cryptography Bitcoin uses is not the target of this research. Anthropic said the results have no practical consequences for today's security systems. Even so, the industry has started preparing for the long term: on December 1, Fireblocks announced a way to make Bitcoin transactions resistant to quantum attacks.

**What should I personally do?**

Nothing special. Keep your devices, browsers, and apps up to date. Companies and institutions should plan their post-quantum migration and look at crypto agility and hybrid schemes. The NSA's order targets operators of national security systems.

## Recommended reads

[Google Wants More SpaceX Compute｜$920M a Month for 110,000 GPUs](https://aitechnotesen.blogspot.com/2026/12/google-wants-more-spacex-compute920m.html)

[OpenAI's Internal Models｜Why They Are Too Powerful to Release](https://aitechnotesen.blogspot.com/2026/11/openais-internal-modelswhy-they-are-too.html)

<!-- 본문 끝 -->

## 작업용 출처·이미지 정보 (업로드 제외)

## Sources and manuscript note (not published)

**Sources**
- TheAIGRID, "Claude's New AI Breakthrough Is a Warning for Everyone", December 3, 2026 (full transcript 0:00–31:40, 31:57, 92,272 views)
- Smithsonian Magazine, "Anthropic Says Its A.I. Found a Theoretical Way to Crack Certain Advanced Encryption Systems", December 3, 2026 — CIRG estimate of 2 to the power of 1,000 operations, Kalai quote
- HTX Insights / Odaily, "Anthropic Reveals the Answer", December 1, 2026 — four papers, 540+ pages, Lean 4 proofs, RSA unaffected
- The Times, "Anthropic 'can break advanced encryption' designed to stop attacks", December 1, 2026 — Amodei's delay statement (November to January, extend if unsatisfied, 14-day wait)
- Reuters, "Why the race is on to protect encryption from AI and quantum computers", December 3, 2026 — NSA December 2 order, eight-company statement, Cloudflare 73%, 2029–2031 outlook
- Gizmodo, "NSA Issues Vague Warning About AI and Encryption", December 3, 2026 — NSA wording quoted, joint-statement caveat, companies and algorithms unnamed
- The Hacker News, "NSA Urges Immediate Post-Quantum Migration After Undisclosed AI Cryptography Discoveries", December 3, 2026 — CIRG received results November 16, practical impact currently small
- Figures checked: December 4, 2026

**Manuscript note**
- Three lines: ① Readers — anyone worried by "AI broke encryption" rumors about their bank account or Bitcoin ② Question — what Claude actually found, whether anything is at risk now, and why the NSA is telling everyone to switch immediately ③ Added value — cross-checking the full transcript against Reuters, Gizmodo, and Smithsonian to separate the odd point in the NSA order (companies and algorithms unnamed, new locks vs locks in use), plus migration timelines, crypto agility, and hybrids
- Recommended reads: Google SpaceX GPU (latest post in the same AI News category) + OpenAI internal models (related: internal models and AI safety)
- Duplication check: differs from 2026-11-26-001 OpenAI internal models (internal models vs cryptography discovery and NSA order) and 2026-11-28-001 10 AI changes in 2027 (outlook vs cryptography event). The Riemann proof was covered in 2026-11-26-001, so it stays as background only.
- Transcript share: timeline, discovery details, NSA order, and expert reactions from the 31:57 transcript; under 60% of the article (web cross-checks, migration timelines, crypto agility, FAQ make up 40%+)
- Fact/interpretation split: the NSA's undisclosed discovery, the OpenAI internal instruction, and the 2029 outlook are marked "(as reported)" / "(as cited in the video)" / "unconfirmed" and summarized in the fact/claim blocks. Direct quotes are limited to one sentence each from CIRG and Aaronson.
- Quotes: CIRG "It is reasonable to expect that the attack will be improved in the near future" (one sentence), Aaronson "decades of mathematical research happen in weeks" (one sentence).
- Image check: all 4 images passed direct eye inspection before staging (December 4, 2026). 01-hero lattice padlock above a night city, matches the headline promise. 02-img1 cryptographers looking at lattice diagrams on three monitors, matches the discovery section. 03-img2 grid padlock in front of server racks, matches the safety section. 04-img3 engineers replacing lock panels in a control room, matches the transition section. All 4 compositions and subjects differ (hero and img2 share the padlock motif but with different backgrounds and compositions), one system (teal-navy palette, consistent banner type), banner legible, no broken text in images. No fixes. No prices or figures. English hero checked directly too.
