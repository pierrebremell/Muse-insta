# Instagram reel analysis — DhNvn4rBDqY

Prepared by Muse for Pierre on 2026-12-24, for later use in Claude via GitHub.
This is a summary and edit breakdown, not a copy of the original media.

## Source

- Reel: https://www.instagram.com/reel/DhNvn4rBDqY/
- Creator: Chase AI (@chase.h.ai), "making AI simple", sells a Claude Code masterclass and 1:1 mentorship per his bio
- Posted: 2026-12-21 06:58 (as returned by Instagram; timezone not stated in that field)
- Duration: about 109 seconds — longer than most reels in this library, a full tutorial
- Format: talking-head presenter in the lower half, animated graphics and screen demos in the upper half, pixel-art visual theme, word-by-word captions
- Caption idea, in brief: comment EDITOR for a DM with his exact Claude video-editing setup. He recorded five hooks for this reel; once he liked the first edit, Claude swapped in the other four hooks, each with a different look — the viewer is watching one variant. The caption lists the five build steps and tells viewers to pause on each prompt and swap in their own details where brackets appear.
- Engagement at time of checking (context only, will change): about 15.1k plays, 144 likes, 130 comments — comments nearly matching likes, the comment-keyword mechanic at work.

## Core idea

Do not buy a video editor; build one with Claude Code, tailored to your own footage and style, then save it as a reusable skill. The reel is both the tutorial and the proof: it was edited by the system it describes, in five hook variants.

The architecture is the transferable part: transcription-driven cutting, a human-reviewable rough cut, a storyboard in parallel, beat-by-beat rendering so revisions are cheap, and templating so every future video starts from your last good one.

## The five steps, as presented

**Tools first**: four of them — HyperFrames (turning code into motion graphics), faster-whisper (transcription), FFmpeg (cutting and joining), Playwright (checking rendered frames).

1. **Setup.** Install the four tools; create one project folder with three subfolders: raw footage, references, B-roll.
2. **Rough-cut player.** Claude builds a player that transcribes the footage, removes dead air, false starts and repeated takes while keeping deliberate pauses, and shows the result on a timeline the human can adjust — putting back anything wrongly cut. The human approves the cut; the machine proposes it.
3. **Storyboard, in parallel.** While the human reviews the rough cut, Claude splits it into beats and previews each beat's visual and motion plan, so graphics decisions happen before rendering, not after.
4. **The editor.** Each beat renders as a separate clip; changing one graphic re-renders only that beat instead of the whole video. FFmpeg joins the beats. This is the step that makes iteration affordable.
5. **Make it reusable.** Save the whole workflow as one Claude Code skill (his is invoked as `/claude-edit`), and after each video decide whether to template it — fonts, colours, captions and motion settings preserved for the next recording.

Each step is shown with the actual prompt used, with bracketed placeholders viewers swap for their own details.

## Hook and opening frame

- Hook line: build your Claude video editor in five steps — a build-it-yourself promise with a number, aimed at creators who edit their own talking-head content.
- The thumbnail/cover frame is a stacked layout:
  - Top half: pixel-art sky, clouds and pine trees; a white banner with "BUILD YOUR CLAUDE VIDEO EDITOR IN 5 STEPS" (Claude and 5 in orange); below it a dark editor screenshot full of timeline tracks, thumbnails and coloured annotation lines; a pixel-art progress path numbered 1 to 5 with a small orange character.
  - A dark label reading "CLAUDE" bridges the halves.
  - Bottom half: the presenter talking to camera in a home office, poster art behind him.
- Design language: retro game pixel art over a serious technical screenshot. The playfulness lowers the intimidation of "build your own editor", while the dense timeline screenshot proves the system is real. The numbered path tells the viewer the whole structure before a word is spoken.

## Beat sheet (paraphrased, in order)

Exact cut timestamps were not verified frame-by-frame; treat this as the spoken/visual order, not a timecode log.

1. **Hook** — How to build a Claude video editor that actually works, in five steps.
2. **Step 1, setup** — The four tools and what each is for; the folder structure with raw, references and B-roll.
3. **Step 2, rough-cut player** — Transcription-driven removal of dead space and repeats, shown on an adjustable timeline; fine-tune the decisions you disagree with.
4. **Step 3, storyboard** — Built in parallel with the rough-cut review; preview of every beat's motion graphics and visuals.
5. **Step 4, the editor** — Beat-by-beat rendering; edit one beat, re-render only that beat; no hours-long full renders.
6. **Step 5, reusability** — One skill for the whole workflow; template the fonts, colours, captions and motion after each video.
7. **Recap and CTA** — The five steps again; his exact editor is available via the description and the comment-EDITOR DM funnel.

## On-screen text pattern

- Word-by-word captions in short chunks, large and centred, matching the speech — the standard retention caption style, here also demonstrating the editor's own caption templating.
- Persistent structure labels: step numbers and names stay on screen ("01 SETUP", "02 ROUGH CUT PLAYER") so a viewer joining mid-reel knows where they are.
- Prompt screenshots are shown long enough to pause on, with bracketed placeholders — the caption explicitly instructs pausing, which boosts watch time and saves.

## Edit grammar to recreate

- **The medium is the proof.** The reel is edited by the system it teaches, and the caption reveals five hook variants were generated from one edit. Every graphic on screen is evidence.
- **Stacked layout.** Graphics/demo on top, presenter below. The face maintains trust and pacing while the top half carries information density a full-screen demo would lose.
- **Numbered path as a progress bar.** Steps 1–5 visible from the cover; the viewer always knows how much is left, which sustains a 109-second tutorial.
- **Parallel-process storytelling.** Storyboarding while the human reviews the rough cut is presented as a feature of the workflow, not just the edit — human and agent working simultaneously.
- **Cheap-iteration economics.** Beat-level rendering is sold on cost: change one graphic without re-rendering everything. The same argument as component-level UI and commit-per-stage elsewhere in this library.
- **Skill as the final step.** The tutorial ends by packaging itself; the deliverable is not one edited video but a reusable `/claude-edit`. That is what makes it save-worthy rather than merely interesting.
- **Comment-keyword funnel.** EDITOR in the comments for the exact setup by DM; 130 comments on 144 likes shows the mechanic working, whatever the conversion quality.

## Recreation / implementation brief for Claude

Pierre saved this reel presumably because it closes his loop: Muse captures reel formats, Claude recreates them — and this is an editor for making those recreations. When he asks, Claude can do either or both:

**A. Build the editor.** In Claude Code: set up HyperFrames (or an equivalent code-to-motion-graphics tool), faster-whisper, FFmpeg and Playwright; create the raw/references/B-roll folder structure; build a rough-cut player that transcribes, proposes cuts of dead air and repeated takes, and lets Pierre restore anything on a timeline; generate a beat storyboard with visual/motion previews while he reviews; render beats separately and join with FFmpeg so revisions re-render only affected beats; save the workflow as a `/claude-edit` skill and template fonts, colours, captions and motion after each video. Verify tool availability and licences before installing anything, and start with one short recording end to end.

**B. Recreate the reel format.** Stacked layout: animated graphics and demos top, presenter bottom. Pixel-art or similarly distinctive theme, numbered step path visible from the cover, persistent step labels, word-by-word captions, prompt screenshots with bracketed placeholders viewers can pause on, recap, comment-keyword CTA. Record multiple hooks and let the editor generate the variants. Adapt to Pierre's business and style rather than copying Chase's theme or wording.

Placeholders Claude should ask Pierre about if not already known: what footage he will edit (his own talking-head, screen demos, or both), his brand fonts/colours/caption style, which motion-graphics tool he prefers, and whether he wants the editor built, the format recreated, or both.

## Verification limits

- Based on Instagram's stored post data, stored media understanding (summary, detected on-screen text, speech summary), the caption, and the reel thumbnail, checked 2026-12-24.
- Not verified: the exact prompts shown on screen (the caption invites pausing to read them; they were not transcribed here); whether the five hook variants were actually published; tool capabilities beyond the creator's description; frame-by-frame cut points. Check the source reel before treating any step as confirmed working.
