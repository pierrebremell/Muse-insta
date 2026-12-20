# Instagram reel analysis — DgrtJ1OJ34-

Prepared by Muse for Pierre on 2026-12-20, for later use in Claude via GitHub.
This is a summary and edit breakdown, not a copy of the original media.

## Source

- Reel: https://www.instagram.com/reel/DgrtJ1OJ34-/
- Creator: Raydoan Rabbi (@codebyraydoan), lead engineer posting on AI, system design and frontend
- Posted: 2026-12-08 01:42 (as returned by Instagram; timezone not stated in that field)
- Duration: about 45 seconds
- Format: vertical, screen-recording style educational reel with a file-tree walkthrough and voiceover; series branding "AI Engineering Journey"
- Caption idea, in brief: building a first team of AI agents starts with one folder containing planner, researcher, builder, reviewer and router roles, plus hooks, skills and memory; save the setup for your next project. The caption ends with a comment-keyword call to action ("30DAYS") for the creator's AI engineering e-book.
- Engagement at time of checking (context only, will change): about 579.5k plays, 7,735 likes, 2,782 comments. The comment count is unusually high relative to likes, consistent with the comment-keyword CTA.

## Core idea

One folder, `agent-team/`, is presented as a complete first AI agent team. Every component gets exactly one plain-English job description, so the whole architecture can be understood in under a minute:

- Rules and permissions first (what the agents may do)
- Guardrails around every action (hooks)
- Five named agent roles with separated responsibilities
- Reusable skills and repeatable playbooks
- Memory so the team improves between sessions
- One launcher script

The persuasive trick is concreteness: instead of abstract "multi-agent architecture", the viewer sees actual filenames. It feels copyable, which drives saves.

## The folder structure shown

```text
agent-team/
├── README.md
├── .claude/
│   ├── CLAUDE.md        rules + style
│   └── settings.json    permissions
├── hooks/               guardrails
│   ├── session-start.sh   load goals
│   ├── pre-tool-use.sh    check action
│   ├── post-tool-use.sh   review result
│   └── stop.sh            wrap up
├── agents/              the team
│   ├── planner.md       makes the plan
│   ├── researcher.md    finds facts
│   ├── builder.md       writes the draft
│   ├── reviewer.md      finds weak spots
│   └── router.md        picks next step
├── skills/              reusable abilities: research · writing · design
├── playbooks/           repeat jobs: content · product · growth
├── memory/
│   └── MEMORY.md        what they learned, for next-time recall
└── run.sh               launch the team
```

Note: the exact nesting of `.claude/` versus the other folders is as detected from the on-screen tree; check the source reel before treating the layout as canonical Claude Code configuration.

## Hook and opening frame

- Opening question, spoken and on screen: how do you build your first team of AI agents? Answer immediately: it starts with one folder.
- The thumbnail/cover frame is a dark, minimal composition:
  - Near-black background with a centred rounded card.
  - Top of the card mimics a Claude Code prompt box: a small orange asterisk and "claude code" label, a pill-shaped input reading "build my first agent team", and an orange send button with an up arrow.
  - Below it, large bold type: "How to build your first" in white, "AI Agent" in yellow and "Team" in white on the next line, then "(planner · builder · reviewer)" in smaller yellow, and "AI ENGINEERING JOURNEY" in spaced grey capitals as series branding.
- Design language: black, white, yellow highlight, one orange accent. No face, no clutter. The prompt-box mockup signals "this is a Claude Code setup" before a word is read.

## Beat sheet (paraphrased, in order)

Exact cut timestamps were not verified frame-by-frame; treat this as the spoken/visual order, not a timecode log.

1. **Hook** — The question, then the one-folder answer.
2. **Rules** — `CLAUDE.md` holds the rules (and style).
3. **Permissions** — `settings.json` holds what is allowed.
4. **Guardrails** — Hooks, one line each: session start loads goals, pre-tool-use checks the action, post-tool-use reviews the result, stop wraps up.
5. **The team** — Five roles, one verb phrase each: planner makes the plan, researcher finds facts, builder writes the draft, reviewer finds weak spots, router picks the next step.
6. **Skills vs playbooks** — Skills are reusable abilities; playbooks are repeat jobs. The distinction is the conceptual payload of this section.
7. **Memory** — What the team learned, kept for next time.
8. **Launcher** — `run.sh` starts the team. The architecture is complete.
9. **Save prompt** — On-screen text along the lines of "Save it. You will need it."
10. **CTA** — E-book offer with a comment keyword for the link, plus follow/subscribe prompts.

## On-screen text pattern

- A persistent title treatment ("AI ENGINEERING JOURNEY" plus the hook question) frames the walkthrough.
- The full file tree is shown as text, so a viewer can pause and copy the structure.
- Each component gets a two-to-four-word gloss as it is introduced: "rules + style", "permissions", "guardrails", "load goals", "check action", "review result", "wrap up", "the team", "reusable abilities", "repeat jobs", "next-time recall", "launch the team".
- Closing cards switch to the offer: e-book title, comment keyword, follow/subscribe.

## Edit grammar to recreate

- **Listicle architecture.** The whole reel is a tree being read top to bottom. Structure is the content; there is no B-roll to invent.
- **One component, one sentence.** Every file gets a single short spoken line with a concrete verb. No component is explained twice.
- **Gloss text synced to speech.** The two-to-four-word label appears as the component is named, so muted viewers still get the full model.
- **Role separation as the insight.** Planner/researcher/builder/reviewer/router is the memorable part; comments reportedly focused on the reviewer preventing rubber-stamping and on how the router decides handoffs. If recreating, spend the extra beat there.
- **Save-worthy by design.** A complete, copyable structure plus an explicit save prompt. Saves and comment-keyword replies are the growth mechanics, not likes.
- **Series branding.** A named journey/series in the title treatment makes one reel feel like an episode worth following for the next instalment.
- **CTA last, clearly separated.** The teaching ends before the offer begins; the keyword comment is the single action requested.

## Recreation / implementation brief for Claude

Pierre saved this reel presumably because the setup itself is useful, not only the edit. When he asks, Claude can do either or both:

**A. Scaffold the agent team.** Create the `agent-team/` structure above adapted to Pierre's project: `CLAUDE.md` with his rules and style, `settings.json` permissions, the four hooks with the stated jobs, five agent files with the stated responsibilities (planner, researcher, builder, reviewer, router), starter skills (research, writing, design), playbooks (content, product, growth), `memory/MEMORY.md`, and a `run.sh` launcher. Ask Pierre what the team is for before filling in role prompts; keep the reviewer independent from the builder and make the router's handoff rules explicit, since those were the points viewers questioned.

**B. Recreate the reel format.** Dark background, prompt-box mockup card, bold white type with one yellow highlight phrase, series label in spaced capitals. Voiceover walks a file tree or checklist top to bottom, one short sentence per item, two-to-four-word gloss text synced to each item, explicit save prompt, then a single comment-keyword CTA. Keep it to roughly 45 seconds.

Placeholders Claude should ask Pierre about if not already known: what the agent team should work on, his series name/branding, and what the CTA offer is.

## Verification limits

- Based on Instagram's stored post data, stored media understanding (summary, detected on-screen text, speech summary, comment themes), the caption, and the reel thumbnail, checked 2026-12-20.
- Not verified: frame-by-frame cut points, transitions, exact caption/subtitle styling throughout, music/audio levels, or whether the folder layout shown matches current Claude Code conventions. Check the source reel and current Claude Code docs before implementing literally.
