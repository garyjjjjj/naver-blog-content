---
post_id: "2026-11-30-002"
muse_account: "muse-01"
language: "en"
revision: 1
status: "ready"
title: "How to Automate Video Editing With Claude｜From Setup to Templates"
category: "AI 뉴스"
targets: ["wordpress-en", "blogger-en"]
tags: ["Claude", "VideoEditing", "VideoAutomation", "ClaudeCode", "AIAutomation", "CapCut", "Remotion", "HyperFrames", "Creators", "ArtificialIntelligence"]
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

![영상 편집 타임라인이 뜬 노트북과 두 번째 모니터가 있는 크리에이터의 책상](images/01-hero-en.jpg)

A 40-minute edit took Claude 15 minutes to reproduce.
In an experiment on the Shin Young-sun channel, Claude copied the subtitles, effects, and sequence just by watching a reference video.
All it needs is the Claude Code app, a folder system, and a reference video.

```blog
type: text
runs:
  - text: "To automate video editing with Claude, install the Claude Code app, split your work into reference, raw footage, and working folders, then hand it a finished video as a reference and tell it to 'make it the same way.' In the video's experiment, a 40-minute edit came back in 15 minutes, and with all the raw footage supplied, it matched down to a 1–2 second difference."
    style: {bold: true, color: "#007aa6"}
```

If you want the new Claude features first, see [7 New Claude Features｜What Changed in Meetings, Sheets, and Data](https://aitechnotesen.blogspot.com/2026/11/7-new-claude-featureswhat-changed-in.html). This post walks through putting that Claude to work on video editing, from installation to automation, in order.

| What you need (checked November 30, 2026) | What it does |
| --- | --- |
| Claude Code desktop app | Accesses your computer and edits directly |
| CLAUDE.md rules file | The working rules Claude reads first |
| Reference folder | Holds finished videos that set the editing style |
| HyperFrames and Remotion | Effect and motion-graphics material (free open source) |
| CapCut | Precise editing with layer templates |

```blog
type: heading
level: 2
runs:
  - text: "What do you install to start?"
    style: {bold: true, color: "#007aa6"}
```

![The first job is installing the Claude Code desktop app.](images/02-img1-en.jpg)

The first job is installing the Claude Code desktop app.
One thing is easy to mix up here.
The Claude app has two modes at the top: chat (the speech bubble) and Claude Code (the bracket icon).
Video editing uses Claude Code.
Ordinary chat cannot access your computer, so it has far less freedom.
Claude Code can access everything on your computer.

Once the app is installed, turn on three settings in the menu.
The first is remote control, which connects your computer to the phone app.
With it on, you can tell the computer what to do by voice from your phone, even while out or driving.
The second is auto mode.
Claude keeps asking questions or requesting approval while it works; this setting lets it proceed without asking.
The third is bypass permissions.
With this on, Claude stops asking for approval each time and just delivers the result.
It is convenient, but at first it is better to check which apps it touches as you go.

Next comes the working folder.
Split it into five: reference, raw footage, work in progress, finished videos, and source storage.
Then add one rules file called CLAUDE.md.
When Claude receives a command, it reads this file first.
It holds how the folders are organized and in what order the work runs.
In the video, a starter pack bundling these rules and folders was prepared in advance.
A beginner can start as-is just by receiving the folder.

Finally, install the editing material.
HyperFrames and Remotion, two open-source tools.
Both are free.
Claude does the editing, but it needs these materials to use varied effects and motion graphics.
HyperFrames builds scenes from HTML and CSS and renders them to MP4, while Remotion builds video from React code.
Both ship their own skills for Claude Code, and after installing them you must open a new Claude session for the skills to appear.
Tools like auto-editor, which cuts silent parts, can be added the same way.

```blog
type: text
runs:
  - text: "Computer use is only on paid plans."
    style: {bold: true, background: "#FFF3CD"}
  - text: " The computer use feature, where Claude looks at your screen and clicks and types directly, is available on Pro, Max, and Ultra plans. The Free plan does not include Claude Code at all. As of November 2026, Pro starts at $20 a month ($17 a month on annual billing)."
```

```blog
type: heading
level: 2
runs:
  - text: "Does it really make the same edit from a reference alone?"
    style: {bold: true, color: "#007aa6"}
```

![When setup is done, try the first edit.](images/03-img2-en.jpg)

When setup is done, try the first edit.
Put the finished video in the reference folder and the raw footage in the raw folder.
Then tell Claude this:
"Look at the video in the reference folder and start editing the footage in the raw folder. Make it the same way."
It helps to add one line asking it to check with you when something is unclear.
"Ask me if anything is ambiguous" makes Claude confirm details as it goes.
For more precision, say "Interview me with at least 10 questions before you start."

Here is how the experiment in the video turned out.
A video with 1 million views was given as the reference, and the same raw footage was edited.
The font and colors came out similar.
But it missed the step-by-step cuts — the flow from finishing a device step to peeling off a face mask, for example.
The cause turned out to be simple: only one of three raw clips had been supplied.
When all three were given and it ran again, the result changed.
It matched almost exactly, down to a 1–2 second difference, with only one scene missing — the bubble serum part.
The model used was Sonnet.
The host added that a higher model like Opus or Fable 5 would likely miss less.

The most common mistake here is choosing the wrong reference.
If the reference is a travel vlog but the footage is a beauty shoot, they will not match, obviously.
When you pin down a reference, the shooting style has to be nearly the same.
That is why the video used the host's own 1-million-view finished video as the reference.
Passing down your own editing style is the surest way.

To match more precisely, give each scene a length in seconds.
Say "the device scene 4 seconds, the mask peel scene 3 seconds," for instance.
Or capture screenshots step by step and have Claude check them one by one.
A concrete instruction in seconds works far better than an abstract "make it high quality."

Another way to make video with Claude Code is covered in [Claude Code 4K Video｜How 560 Credits Became 204](https://aitechnotesen.blogspot.com/2026/11/claude-code-4k-video-how-560-credits.html). Together with the folder-and-reference method in this post, it gives a fuller picture of working with video in Claude.

```blog
type: text
runs:
  - text: "Handing over all the raw footage is the key."
    style: {bold: true, background: "#FFF3CD"}
  - text: " In the video's experiment, the first attempt went wrong because only one of three raw clips was supplied. Claude cannot make a scene it has never seen. And if the reference and the shooting style differ, they will not match."
```

```blog
type: heading
level: 2
runs:
  - text: "How do you make it run on its own?"
    style: {bold: true, color: "#007aa6"}
```

![Once one edit works, the next step is taking your hands off.](images/04-img3-en.jpg)

Once one edit works, the next step is taking your hands off.
The method is a combination of Google Drive and scheduled tasks.
First connect Google Drive in Claude's settings.
Then designate one folder in Drive for video uploads.
Set up a scheduled task — a new task — that checks that folder every hour.
When you upload footage you shot to Drive, Claude notices and starts editing automatically.
The video summed it up as "set it before bed and wake up to a draft."
The real gain is doing other work while it runs.

One more tip raises precision: CapCut layer templates.
The layers of an edited video — subtitles, titles, sound effects — come together to make one video.
A video Claude makes with its own functions has no such layers, so the detail falls short.
So open the finished video in CapCut, look at the layers, and have it build a template from them.
Then it edits the next raw footage in CapCut the same way.
With no reference at all, take any video with the editing style you want, hand it to Claude, and have it copy the CapCut layers as-is.
The content and the people differ, but only the editing method is borrowed.
As these templates pile up, the next job needs only the footage to come out in the style you want.

One condition applies when editing in CapCut.
Claude has to control the computer directly, so you cannot use the computer while it works.
The video handled this by using a notebook like an extra monitor, or by letting the edit run while doing other work.
Computer use permission is turned on in settings.
On a Mac, go into system settings, enable computer use, and grant Accessibility and Screen Recording permissions.
After turning it on, you must start a new session.
It does not work in the same conversation right away.

Finally, do not skip backups.
When revisions pile up, an earlier version sometimes looks better, and without a backup you start from scratch.
Keep a clean version — the final video without subtitles — separately.
It saves the chore of deleting subtitles one by one when handing it to a client.
The more finished videos, raw footage, and layer sources you keep, the better Claude learns your editing style.
Managing the folders well is the same as growing your own video editing team.

```blog
type: text
runs:
  - text: "Confirmed facts — "
    style: {bold: true, color: "#ff008c"}
  - text: "The Claude Code desktop app can access the computer, CLAUDE.md is read first, and HyperFrames and Remotion are free open source. Computer use is available on paid plans, and on a Mac it needs Accessibility and Screen Recording permissions. Figures and conditions as of November 30, 2026."
```

```blog
type: text
runs:
  - text: "Still claims or the host's views — "
    style: {bold: true, color: "#ff008c"}
  - text: "'A 40-minute edit in 15 minutes' and 'matched down to 1–2 seconds' are the results of one experiment by the host. 'Opus or Fable 5 would miss less' is also the host's view. The numbers in the video are one demonstration, not a repeatable result."
```

Editing takes a lot of hands, so what automation returns is not time but breathing room.
Make one good reference, and the next video inherits that style as-is.
Claude does get things wrong — it misses step-by-step cuts and drops a scene now and then — but hand over all the raw footage, give instructions in seconds, and build up templates, and the error shrinks.
Set it before bed, check the draft in the morning, and editing stops being the bottleneck.

## Frequently asked questions

**Does video editing automation work on the Free plan?**

No. Claude Code and computer use are only on paid plans. The Free plan does not include Claude Code at all. The lowest step in is the Pro plan, $20 a month ($17 a month on annual billing). As of November 2026.

**Is CapCut required?**

Not necessarily. A first draft made with HyperFrames or Remotion needs no CapCut. CapCut is for fine work at the layer level, and for keeping your editing style as a template. If you only need rough cuts and subtitles, code rendering alone is enough.

**What do you do when the edit is wrong?**

Point at the scene in seconds — that is fastest. Say "the device scene 4 seconds, the mask scene 3 seconds," or give step-by-step screenshots to compare. Before starting, say "interview me with at least 10 questions" so it asks about the unclear parts first. Back up a clean version after each revision, so you can go back when an earlier version looks better.

## Recommended reads

[7 New Claude Features｜What Changed in Meetings, Sheets, and Data](https://aitechnotesen.blogspot.com/2026/11/7-new-claude-featureswhat-changed-in.html)

[Claude Code 4K Video｜How 560 Credits Became 204](https://aitechnotesen.blogspot.com/2026/11/claude-code-4k-video-how-560-credits.html)

<!-- 본문 끝 -->

## 작업용 출처·이미지 정보 (업로드 제외)

## Working notes — sources and images (not for upload)

**Sources**
- Shin Young-sun's AI Exploration, "Just follow along, beginners: how to automate video editing with Claude", November 21, 2026 (full transcript, browser script panel, November 30, 2026, 0:00–31:27, 31:31, 24,824 views)
- Anthropic help center and release notes (web research, November 30, 2026) — computer use: Claude Desktop app (macOS/Windows), Pro, Max, and Ultra paid plans, priority connector → browser → screen, Mac Accessibility and Screen Recording permissions, Team and Enterprise beta November 20, 2026
- Remotion official docs — React-based video framework, skill `npx skills add remotion-dev/skills`, free for individuals and teams of up to 3
- HyperFrames (HeyGen) — Apache 2.0 open source, HTML/CSS → MP4, skill `npx skills add heygen-com/hyperframes`
- Claude pricing (November 2026, checked November 26) — Free $0, Pro $20/month ($17 annual), Max $100/$200, Ultra $200
- Figures and conditions checked: November 30, 2026

**Manuscript notes**
- Three lines: ① Readers — creators and general readers who spend too much time editing video and want Claude to automate it ② Question — what do you install and how do you tell Claude to automate video editing ③ Added value — step-by-step setup from the video cross-checked against official docs (computer use, Remotion, HyperFrames), including folder structure and scheduled tasks, plus plan conditions (computer use is a paid-plan feature) and limits
- Recommendation links: 7 new Claude features (latest Claude post in the same AI News category) + Claude Code 4K video (same category, Claude Code video production topic)
- Duplication check: may overlap with 2026-11-16-003 "Claude Code video editing automation part 2", but that post covers a different video and structure; today's post is a practical guide built on the Shin Young-sun November 21 video, focused on installation, folders, and scheduled tasks. Different topic from 2026-11-27-001 "7 new Claude features" (feature news vs. editing automation method).
- Video summary share: transcript 31:27, installation, folders, first edit, scheduling, CapCut, and comparison reflected; under 60% of the post (official docs and pricing cross-checks over 40%)
- Facts vs. interpretation: the host's experiment results and views are separated in the facts-vs-claims blocks and marked in the text. "99.9% identical" is the host's wording and is not used; the post says "matched down to a 1–2 second difference" and also notes the missing scene.
- Quotes: no direct quotes (video wording rewritten in our own words)
- Image review: (record before staging)
