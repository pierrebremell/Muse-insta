# Instagram reel analysis — DhgQDg0uSC5

Prepared by Muse for Pierre on 2026-12-31, for later use in Claude via GitHub.
This is a summary and edit breakdown, not a copy of the original media.

## Source

- Reel: https://www.instagram.com/reel/DhgQDg0uSC5/
- Creator: Nick Sullivan (@nick.knows.ai), Dublin, ex-Salesforce and ex-Meta, helps companies automate lead follow-ups per his bio; about 28.6k followers at checking
- Posted: 2026-12-28 11:29 (as returned by Instagram; timezone not stated in that field)
- Duration: about 111 seconds
- Format: split-screen tutorial — pixel-art graphics and screen recordings on top, presenter with a handheld microphone below; numbered step cards with pause-to-copy prompts
- Caption idea, in brief: follow and comment EDITOR for his exact Claude video editor; how to build your own in five steps — four tools, a rough cut player, a storyboard, the editor itself, then one reusable skill.
- Engagement at time of checking (context only, will change): about 24.2k plays, 205 likes, 83 comments.

## Important context: this duplicates an earlier library item

This reel is, step for step, the same tutorial as @chase.h.ai's "Build your Claude video editor in 5 steps" already in this library (`DhNvn4rBDqY-chase-h-ai`, posted 2026-12-21, a week earlier). The overlap is extensive:

- Same title and five-step structure, in the same order.
- Same four tools: HyperFrames, faster-whisper, FFmpeg, Playwright.
- Same folder structure: raw, references, B-roll.
- Same rough cut player removing dead air and repeats, with a visual timeline for adjustment.
- Same storyboard built in parallel with the rough cut, previewing each beat's visuals and motion.
- Same beat-by-beat rendering so one change does not re-render the whole video.
- Same final step: save it as a reusable `/claude-edit` skill with templated fonts, colours, captions and motion.
- Same stacked pixel-art tutorial format and the same comment-EDITOR funnel.

Whether this is imitation, a shared template circulating among creators, or independent convergence cannot be determined from the reel alone, and this analysis does not claim otherwise. But for Pierre's purposes the practical point stands: the library already contains this system, analysed from the earlier post. What this second version adds is mostly presentational — see below — plus one useful data point: a format this copyable will be copied, quickly, which is worth knowing before investing in recreating it.

## The five steps, as presented

1. **Setup.** Download four tools — HyperFrames for motion graphics (code to motion), faster-whisper for transcription, FFmpeg for cutting and joining, Playwright for checking frames — and create the project folders: raw, references, B-roll. A pause-to-copy setup prompt is shown.
2. **Rough cut player.** Claude builds a player from a prompt; transcription removes dead space and repeated takes, shown on a visual timeline the creator can adjust if he disagrees with a cut.
3. **Storyboard.** Built in parallel with the rough cut: a preview of each beat alongside the proposed visuals and motion graphics, again from a shown prompt.
4. **Build the editor.** The video is broken into beats, each rendered separately, so changing one part does not re-render everything and cost hours. Built from the approved cut and storyboard.
5. **Save as a skill.** All steps become one reusable Claude Code skill, `/claude-edit`, with a saved template: fonts, colours, captions, motion.

## Hook and opening frame

- Hook line: everybody is showing you their Claude video editor, but nobody is actually breaking down how to build one — the same anti-flex opening as the Jarvis reel (`DhY2kbuhDRK-chase-h-ai`), here applied to the editor format itself.
- The thumbnail frame:
  - Top: a pixel-art night cityscape with a crescent moon; a white pixel-font title card, "BUILD YOUR CLAUDE VIDEO EDITOR IN 5 STEPS", with Claude and 5 Steps in orange.
  - Middle: a screenshot of his editing interface — code defining cuts on the left, an execution log on the right, a timeline with red dropped segments and a filmstrip of takes below.
  - A numbered 1–5 progress track with a small orange pixel character, then a caption card reading "EVERYBODY IS".
  - Bottom: the presenter in a living room, car posters and a bookshelf behind him, holding a small fuzzy microphone.
- Design language: the same stacked pixel-art tutorial grammar as the earlier editor reel, executed cleanly — progress track, step cards, pause-to-copy prompts.

## Beat sheet (paraphrased, in order)

Exact cut timestamps were not verified frame-by-frame; treat this as the spoken/visual order, not a timecode log.

1. **Hook** — Everybody shows their Claude video editor; nobody breaks down how to build one. Five steps.
2. **Step 1, setup** — Four tools and the folder structure; pause-to-copy prompt.
3. **Step 2, rough cut player** — Remove dead space and repeats; visual timeline; adjust decisions you disagree with.
4. **Step 3, storyboard** — In parallel with the rough cut; preview each beat's motion graphics.
5. **Step 4, the editor** — Beats rendered separately; one change, no full re-render.
6. **Step 5, save as a skill** — One reusable skill plus a style template.
7. **CTA** — Follow and comment EDITOR for his exact editor.

## On-screen text pattern

- Numbered step cards (01 Setup through 05 Save as a skill) with sub-cards per element — four tools, project folders, remove repeats, preview each beat, save a template.
- Pause-to-copy prompt cards at each build step, rewarding saves and replays.
- Captions in short chunks in a white card between the graphic panel and the presenter.
- The editing interface screenshot carries the technical proof: cut definitions in code, execution log, timeline with dropped segments marked red.

## Edit grammar to recreate

Most of this grammar is already captured in the earlier editor analysis; the additions here are about replication itself:

- **A proven format, re-skinned.** Same structure, same tools, new presenter, new room, slightly different pixel scenery. It demonstrates how fast a tutorial format becomes a genre — and that the second mover still gets plays (24k at checking) because the audience is not the same.
- **Progress track as furniture.** The 1–5 track under the title card tells viewers exactly where they are and how much is left, reducing drop-off in a two-minute tutorial.
- **Proof screenshot in the cover.** The editing interface with red dropped segments shows the system working before the reel even starts.
- **Follow plus keyword.** The CTA asks for a follow as well as the EDITOR comment, stacking two growth mechanics on one funnel.

## Recreation / implementation brief for Claude

Pierre already has this system analysed from the earlier post; Claude should treat `DhNvn4rBDqY-chase-h-ai` as the primary source and this file as a comparison. If Pierre asks to build the editor, follow that brief: HyperFrames, faster-whisper, FFmpeg, Playwright; raw/references/B-roll folders; rough cut player with human approval on a timeline; storyboard in parallel; beat-by-beat rendering joined by FFmpeg; saved as a reusable skill with templated style. If he asks to recreate the format, note the lesson from this reel: the format is already being replicated by other creators, so differentiation — his niche, his examples, his visual identity — matters more than the structure, which is now common property.

Placeholders Claude should ask Pierre about if not already known: whether he wants the editor built (and for what kind of videos), the format recreated with his own angle, or both.

## Verification limits

- Based on Instagram's stored post data, stored media understanding (summary, detected on-screen text, speech summary), the caption, and the reel thumbnail, checked 2026-12-31.
- Not verified: the exact on-screen prompts, tool capabilities beyond the creator's description, any relationship between this creator and the earlier editor reel, frame-by-frame cut points.
