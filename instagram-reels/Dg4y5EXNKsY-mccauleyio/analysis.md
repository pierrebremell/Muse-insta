# Instagram reel analysis — Dg4y5EXNKsY

Prepared by Muse for Pierre on 2026-12-26, for later use in Claude via GitHub.
This is a summary and edit breakdown, not a copy of the original media.

## Source

- Reel: https://www.instagram.com/reel/Dg4y5EXNKsY/
- Creator: McCauley Studios (@mccauleyio), an AI-native software development agency; small account, about 384 followers at checking
- Posted: 2026-12-13 03:42 (as returned by Instagram; timezone not stated in that field)
- Duration: about 148 seconds — the longest item in this library so far
- Format: screen recording with the presenter in a lower panel, talking through a live terminal demo; build-in-public behind-the-scenes style
- Caption idea, in brief: how the agency uses Remote Control, with Claude Code in the example and the same principles applying to Codex. The caption itself is a full written version of the workflow, which is why this analysis can be precise.
- Engagement at time of checking (context only, will change): about 12.6k plays, 234 likes, 28 comments.

## Core idea

A Claude Code session started from the desktop app stays partly tied to that desktop session — even on an always-on machine, pieces of it time out or go to sleep. The fix is to start the session where persistence lives: a CLI session inside tmux on a dedicated always-on development PC, then connect to it from the mobile and desktop apps via Remote Control. The session survives; the devices become interchangeable windows onto it.

## The pattern, as presented

1. **Dedicated always-on machines.** The agency keeps development PCs in a lab that are always on and available, rather than tying work to whichever laptop is awake.
2. **SSH in, then tmux.** He SSHes into his development PC (named Church) and starts a tmux session named for the client. Tmux is what makes the session persistent — it keeps running when he disconnects.
3. **Start in a universal workspace, not a single repo.** Claude Code is launched in a workspace directory holding all the repos they work in, because there is so much in their general repos worth pulling from. A session scoped to one repo cannot reach the rest.
4. **One orchestrator session per client.** He renames the Claude Code session to the client name (NSN in the demo) and typically runs one session per client that orchestrates everything for that client, using subagents and skills beneath it.
5. **Turn on Remote Control last.** Once the persistent session exists, Remote Control makes it reachable from the desktop app, the mobile apps, or another computer — the same session, picked up anywhere, without the desktop-app timeout problem.

The same principles apply to Codex, he notes; not so much Grok, which he jokes could be a separate video.

## Hook and opening frame

- Hook line: I run an AI-native software development agency, and this is how we use Remote Control. Credential first, then the specific thing — no mystery, no number.
- The thumbnail frame:
  - Top two-thirds: a screen recording — a terminal window over the Claude desktop app, whose sidebar lists recent client projects; the app shows an Ultra plan and a model selector.
  - Bottom: the presenter in a home office, white shiplap wall and a mantel behind him, mid-explanation.
- Design language: raw screen capture, real client names in the sidebar, no graphics package. Like the optimisation reel, the unpolished production is the credibility signal — this is a working agency's actual setup, not a tutorial set.

## Beat sheet (paraphrased, in order)

Exact cut timestamps were not verified frame-by-frame; treat this as the spoken/visual order, not a timecode log.

1. **Hook and scope** — AI-native agency; how we use Remote Control; Claude Code in the example, same principles for Codex.
2. **The problem** — Even with always-on lab PCs, desktop-app sessions stay tied to the desktop session that started them; parts time out or sleep.
3. **The pattern** — Start a CLI session in tmux so it is persistent, then connect from mobile and desktop apps.
4. **Live demo** — SSH into Church; name the tmux session for the client.
5. **Workspace tip** — Start Claude Code in a workspace with all repos, not inside one repo; a universal workspace is much more useful.
6. **Session setup** — Launch Claude Code, rename the session to the client name, one orchestrator per client, turn on Remote Control.
7. **Proof** — The same NSN session appears on his MacBook and can be driven from the mobile app or another computer without issue.
8. **Close** — This is the pattern we follow.

## On-screen text pattern

- Word-by-word captions in short chunks over the screen recording.
- The terminal and app UI carry the specifics: session names, the client list, the model selector. Nothing is recreated as graphics; the viewer reads the real environment.
- The caption does the documentation work — it restates the whole workflow in prose, so the post functions as a written guide as well as a video.

## Edit grammar to recreate

- **Credential-then-topic hook.** "I run an AI-native agency, and this is how we use X" works when the audience wants practitioner patterns, not theory. It promises a working setup, not an explanation of the feature.
- **Problem before pattern.** The desktop-session timeout is explained before tmux appears, so the solution lands as relief rather than trivia.
- **Live, slightly imperfect demo.** He fumbles typing on camera and jokes about it. Small imperfections certify that the demo is real.
- **Tips nested inside the demo.** The universal-workspace point is delivered as an aside while doing the step, which makes it feel like hard-won practice rather than a listicle item.
- **Named infrastructure.** Church the PC, NSN the client session — real names make the system feel lived-in, the same effect as the named skills in the Jarvis reel.
- **Caption as documentation.** Writing the full workflow in the caption turns a reel into a reference people save, and it is what makes this post analysable in detail.

## How this connects to the rest of the library

- Boris Cherny's tip 2 (`DhU86UrDHoe-evolving-ai`) was run everything in the cloud; this is the self-hosted version of the same instinct — sessions that outlive the device in front of you.
- One orchestrator session per client with subagents beneath it mirrors the supervisor-plus-specialists shape in the building-firm dashboard reel (`DhLwq_IJClx-mattxwebb`) and the agent-team structure (`DgrtJ1OJ34-codebyraydoan`).
- The universal workspace — all repos reachable from one session — is the filesystem version of the Jarvis second brain (`DhY2kbuhDRK-chase-h-ai`): context organised so the agent can pull from everywhere.

## Recreation / implementation brief for Claude

**A. Set up the pattern.** For Pierre: designate an always-on machine (or a cloud VM) as the session host; SSH in and run one tmux session per project or client, named for it; launch Claude Code in a workspace directory containing all his repos rather than inside one; rename the session to the project; enable Remote Control so the same session is reachable from desktop, mobile or another computer. Verify persistence by disconnecting and reconnecting, and confirm the session survives the client device sleeping. Check current Claude Code Remote Control documentation before relying on feature names or steps, since this reel is from 2026-12-13 and tooling moves fast.

**B. Recreate the reel format.** Screen recording over a presenter panel, credential-then-topic hook, problem before pattern, live demo with real names, tips as asides, proof by picking the session up on a second device, and a caption that documents the whole workflow in prose. Adapt to Pierre's business and his real setup; do not copy the creator's client names or branding.

Placeholders Claude should ask Pierre about if not already known: whether he has an always-on machine or wants a cloud host, which projects or clients get their own session, and whether he wants the setup built, the format recreated, or both.

## Verification limits

- Based on Instagram's stored post data, stored media understanding (summary, detected on-screen text, speech summary), the caption, and the reel thumbnail, checked 2026-12-26.
- Not verified: exact commands typed on screen, Remote Control's current feature set or limits, whether the desktop-app timeout behaviour still applies, frame-by-frame cut points. Check Anthropic's current documentation before implementing.
