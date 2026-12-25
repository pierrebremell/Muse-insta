# Instagram reel analysis — DhY2kbuhDRK

Prepared by Muse for Pierre on 2026-12-26, for later use in Claude via GitHub.
This is a summary and edit breakdown, not a copy of the original media.

## Source

- Reel: https://www.instagram.com/reel/DhY2kbuhDRK/
- Creator: Chase AI (@chase.h.ai), "making AI simple", sells a Claude Code masterclass and 1:1 mentorship per his bio. Same creator as the Claude video editor reel already in this library (`DhNvn4rBDqY-chase-h-ai`).
- Posted: 2026-12-25 14:30 (as returned by Instagram; timezone not stated in that field)
- Duration: about 96 seconds
- Format: talking-head presenter with on-screen graphics, screen recordings and numbered prompt templates; dark green grid visual theme
- Caption idea, in brief: comment JARVIS for a DM with his exact setup. He started by turning on his mic and telling Claude everything he does in a typical week, then turned that brain dump into a personal Jarvis in six steps, listed in the caption. Pause on the prompt templates and swap in your own details where brackets appear.
- Engagement at time of checking (context only, will change): about 1,945 plays, 20 likes, 3 comments — a very new post when checked.

## Core idea

Everyone shows off their finished "Claude OS" setup; nobody shows how to build it. This reel is the build: a personal Jarvis assembled from your own repeated tasks, rather than a generic assistant. The starting move is the interesting one — dictate your whole week to Claude as a stream of consciousness, and let it identify which tasks repeat. The skill library comes from your life, not from a template store.

## The six steps, as presented

1. **Build a skill library from a brain dump.** Turn on the mic and talk through everything you do day to day and weekly. Claude turns the repeated tasks into reusable skills — his examples include plan-today, inbox-brief and weekly-review.
2. **Automate the skills.** Put skills on a schedule using a prompt template; his example pulls together a Morning Intel report. A skill you must remember to run is only half built.
3. **Give it a memory: a second brain in Obsidian.** The file structure is the key, borrowing from Andrej Karpathy's approach: a vault with three folders — `raw` for source material (meeting notes, voice memos, transcripts), `wiki` for organised linked notes, and `outputs` for finished work (weekly reviews, slide decks). Set up with a prompt template.
4. **Build your own interface.** A web app, or a plugin inside Obsidian itself. His has a built-in terminal, skill buttons and a customisable dashboard showing the stats and tools he actually uses. The dashboard is personal, not a product UI.
5. **Give Jarvis a voice.** Two options: local — Whisper for speech-to-text, Kokoro for text-to-speech, Jarvis processing in between; or live voice via OpenAI for a free-flowing back-and-forth conversation, with a model built into the voice system.
6. **Pick which AI handles each job.** His setup can run on Claude Code, Codex or Antigravity, with a customised model-routing system he calls JEV deciding which handles what. The bells and whistles come last, after the system works.

Each step is shown with a numbered prompt template (Prompt 01, 02, …) with bracketed placeholders.

## Hook and opening frame

- Hook line: everyone shows you their Claude OS setup, but no one shows you how to build it — a gap-in-the-genre hook that positions the reel against every screenshot-flex post the viewer has already seen.
- The thumbnail/cover frame:
  - Dark green blueprint-grid background with mint selection-frame corners, like an object selected in a design tool.
  - Top: a screenshot of his dashboard — a glowing particle sphere labelled CLAUDE at the centre, vitals and usage stats at the left, skill quick-access buttons (Plan Today, Inbox Brief, Deep Research, Content Cascade) and a voice "Start Live call" panel at the right, a large cursor arrow pointing at the sphere.
  - Middle: "Your own Jarvis" in large white type with Jarvis highlighted and underlined in mint, then "CLAUDE OS SETUP" with Claude in a mint block.
  - Bottom: the presenter talking to camera inside another selection frame, microphone visible.
- Design language: dark, technical, sci-fi assistant aesthetic — the Jarvis fantasy made literal. Where his video-editor reel used playful pixel art, this one uses a command-centre look, matching the "personal AI operating system" promise.

## Beat sheet (paraphrased, in order)

Exact cut timestamps were not verified frame-by-frame; treat this as the spoken/visual order, not a timecode log.

1. **Hook** — Everyone shows their Claude OS setup; nobody shows how to build it. Here it is in six steps.
2. **Step 1, skill library** — Dictate your week; Claude identifies repeated tasks and saves them as skills.
3. **Step 2, automations** — Turn skills into scheduled automations with a prompt template.
4. **Step 3, second brain** — Obsidian vault: raw, wiki, outputs; why the structure matters; setup prompt.
5. **Step 4, interface** — Web app or Obsidian plugin; built-in terminal, skill buttons, customisable dashboard.
6. **Step 5, voice** — Local Whisper/Kokoro pipeline versus OpenAI live voice.
7. **Step 6, model routing** — Claude Code, Codex or Antigravity per job; his JEV routing system.
8. **Close and CTA** — That is how you build your own Jarvis; his exact setup is in the description, with the comment-JARVIS DM funnel in the caption.

## On-screen text pattern

- Word-by-word captions in short chunks, as in his editor reel — consistent house style across his tutorials.
- Step cards with a name and a prompt number ("Build a skill library — PROMPT 01"), so each step feels like a collectible artefact and pausing is rewarded.
- UI screenshots carry the specifics: skill names, folder trees, dashboard panels. The viewer reads the system rather than being told about it.
- Bracketed placeholders in the prompt templates, with the caption instructing viewers to pause and swap in their own details — watch-time and save mechanics again.

## Edit grammar to recreate

- **Anti-flex positioning.** The hook names what everyone else does wrong (showing the finished setup) and promises the build instead. It works in any saturated niche.
- **Brain dump as step one.** Starting from dictating your week is a low-friction, personal entry point — no tools to install before the viewer feels it is about them.
- **Memory as three folders.** Raw/wiki/outputs is simple enough to copy in a minute and gives the "second brain" a concrete shape. Borrowing Karpathy's name adds authority to the structure.
- **Interface before voice, routing last.** The order is a build sequence, not a feature list: skills, schedules, memory, dashboard, voice, then model choice as polish. Each step assumes the previous one exists.
- **Options at the expensive steps.** Voice offers local versus live; interface offers web app versus plugin. Presenting the fork keeps both audiences watching.
- **Named personal systems.** JEV, Morning Intel, plan-today — his own names make the setup feel lived-in rather than theoretical, and give viewers naming ideas for theirs.
- **Comment-keyword funnel.** JARVIS in the comments for the exact setup by DM, same mechanic as his EDITOR reel.

## Recreation / implementation brief for Claude

Pierre saved this presumably because it is, in effect, a recipe for the assistant he is already building with Muse and Claude. When he asks, Claude can do either or both:

**A. Build the Jarvis.** Start with Pierre dictating his typical week; identify repeated tasks and turn them into reusable skills; schedule the ones that should run unattended (a morning report is the obvious first); set up an Obsidian-style vault with raw/wiki/outputs (or map it onto folders he already has); build a dashboard with skill buttons and the stats he actually checks, as a web app or Obsidian plugin with a terminal; add voice — local Whisper/Kokoro or a live-voice service; and only then add model routing between Claude Code, Codex and alternatives per job. Build one skill end to end before the library, and keep the memory structure boring and file-based so any tool can read it.

**B. Recreate the reel format.** Dark command-centre theme, selection-frame graphics, dashboard screenshot as the cover proof, presenter in the lower frame, word-by-word captions, numbered step cards each paired with a prompt template, options presented at the fork steps, comment-keyword CTA. Open by naming the gap in the genre. Adapt to Pierre's business and his own system names rather than copying Chase's.

Placeholders Claude should ask Pierre about if not already known: his actual weekly tasks (the brain dump itself), which report he wants each morning, whether he already uses Obsidian, local versus live voice, and whether he wants the Jarvis built, the format recreated, or both.

## Verification limits

- Based on Instagram's stored post data, stored media understanding (summary, detected on-screen text, speech summary), the caption, and the reel thumbnail, checked 2026-12-26.
- Not verified: the exact prompt templates shown on screen; how the JEV routing system works; tool capabilities beyond the creator's description; frame-by-frame cut points. Check the source reel before treating any step as confirmed working.
