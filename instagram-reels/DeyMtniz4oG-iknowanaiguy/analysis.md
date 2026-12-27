# Instagram reel analysis — DeyMtniz4oG

Prepared by Muse for Pierre on 2026-12-27, for later use in Claude via GitHub.
This is a summary and edit breakdown, not a copy of the original media.

## Source

- Reel: https://www.instagram.com/reel/DeyMtniz4oG/
- Creator: Alex (@iknowanaiguy), "AI for people who've got other shit to do", 15 years in business and tech, sells 1:1 AI sessions per his bio; about 29k followers at checking
- Posted: 2026-10-21 22:11 (as returned by Instagram; timezone not stated in that field) — an older reel, not a new one
- Duration: about 116 seconds
- Format: talking-head presenter intercut with a screen share of his actual agent folder and core file; casual, direct-to-camera, answering a viewer question from a previous reel
- Caption idea, in brief: the prompt to create your own Donna — with a joke not to steal the name. The caption contains the full setup prompt in prose, so the method below is precise.
- Engagement at time of checking (context only, will change): about 19.3k plays, 211 likes, 13 comments.

## Core idea

His chief of staff agent, Donna, is not a prompt — she is a folder. Inside his AI operating system (his second brain) sits an agents folder holding Donna: a core file describing who she is, routines she runs, a log of her runs, and a memory folder where she tracks his voice, their decisions and patterns she observes. The memory is where the magic happens, and he never reads it — it exists to make Donna better, not to be reviewed. No single prompt gives a perfect agent; agents get good through being used constantly and improved through conversation.

## The structure, as shown

- **Location:** an agents folder inside his AI operating system / second brain, with a folder per agent — Donna's under System/Agents.
- **Core file:** who she is, how she sounds, her three purposes, the one question she orients by, her suggestions behaviour, autonomy — what she may do without asking — and a must-never list. The example given: she can never send, reply to or forward email; she can only draft.
- **Routines:** named recurring jobs, including a Morning Brief and a Night Shift — the overnight routine from his previous reel, where Donna works on things he unloads the night before.
- **Run log:** a record of her runs, what she did and what happened.
- **Memory folder:** how he writes and his voice, decisions they make together, patterns she observes about him. Based on their conversations she learns what works and what does not, and improves over time. He basically never reads these files.

## The setup prompt, in substance

The caption's prompt asks the AI to help create a chief of staff agent, and it is interview-first: ask where to put the agent's folder, what the user needs help with, how they like to communicate, and what the agent can do without asking. Then create the folder containing:

- A core file: role, tone, what it can do independently, what needs approval, what it must never do.
- A routines file with simple instructions for recurring tasks.
- A run log recording what it did and what happened.
- A memory folder for preferences, decisions, feedback and noticed patterns — with observations kept separate from confirmed facts.

Starting boundaries: draft emails only, never send, reply or forward; never delete or respond to calendar events. Operating rules: read instructions and relevant memory before working; update memory as they work together; suggest improvements to its own instructions for the user to approve. Fallback: if the tool cannot create files, give the contents to save and explain how to use them there.

## Hook and opening frame

- Hook line: let me give you a quick inside look into Donna, my chief of staff agent — a follow-up answering yesterday's viewer question about his Night Shift reel.
- The thumbnail frame:
  - The presenter close to camera in a bright room, hand to his chin, a garden with an orange pergola and basketball hoop visible through the glass behind him.
  - A cream rounded title card at the top: "An Inside Look into Donna: My AI Chief of Staff".
  - A yellow caption bar at the bottom with the current spoken words, the name Donna highlighted.
- Design language: plain selfie video with a title card and highlighted captions. No thumbnail theatre — the named agent is the intrigue.

## Beat sheet (paraphrased, in order)

Exact cut timestamps were not verified frame-by-frame; treat this as the spoken/visual order, not a timecode log.

1. **Hook** — Inside look into Donna, his chief of staff agent.
2. **Context** — Yesterday's reel covered Night Shift, the overnight routine; someone asked about Donna herself.
3. **The folder** — Agents folder in his AI operating system; Donna's description, routines, run log and memory.
4. **Memory is the magic** — Voice, decisions, observed patterns; she learns from conversations; he never reads the files.
5. **The core file** — Who she is, how she sounds, purposes, autonomy, must-never list; draft-only email as the example.
6. **The honest close** — No single prompt makes a perfect agent; they get good through constant use and improvement in conversation. The setup prompt is in the caption; then start using it and fix what does not work.

## On-screen text pattern

- Yellow caption bar with word highlighting, name highlighted — readable in bright daylight footage.
- Screen share of the real folder tree and core document; headings like who she is / how she sounds / autonomy are shown rather than recreated as graphics.
- The caption carries the full setup prompt, turning the post into a copy-paste artefact.

## Edit grammar to recreate

- **Name the agent.** Donna, with a job title — chief of staff — turns a folder of markdown into a character viewers ask about. The follow-up reel exists because the name created curiosity.
- **Answer yesterday's question.** The hook is continuity: a viewer asked, here is the answer. Series mechanics without a formal series.
- **Show the folder, not a diagram.** The real file tree and core document are the proof, as in the McCauley reel.
- **Memory you never read.** The most quotable idea in the reel: the memory files are for the agent, not the human. It reframes note-taking from personal productivity to agent training.
- **Boundaries as a feature.** Draft-only email and never-touch-calendar are presented proudly, not as limitations — autonomy defined by its edges is what makes the agent trustworthy.
- **Anti-prompt honesty.** Closing by saying no single prompt works, right before giving a prompt, builds credibility and sets the expectation that use is the method.
- **Interview-first setup.** The prompt starts by asking the user four questions instead of assuming — the agent is configured by conversation, consistent with the reel's thesis.

## How this connects to the rest of the library

- Donna is the Jarvis pattern (`DhY2kbuhDRK-chase-h-ai`) at personal scale: skills become routines, the second brain holds the agent folder, Morning Brief matches the Morning Intel idea, and Night Shift is the scheduled-automation step running overnight.
- The core file is the CLAUDE.md idea from the agent-team reel (`DgrtJ1OJ34-codebyraydoan`) given a personality: role, tone, autonomy, must-never — permissions and hooks expressed as prose.
- Observations kept separate from confirmed facts is the same discipline as the verification limits in these analyses, and tip 6 of the Anthropic carousel (`Dha5JJeoOyv-claudeai`): know what is checked and what is not.
- Suggesting improvements to its own instructions for approval is the self-review loop from that carousel, applied to the agent's rulebook.

## Recreation / implementation brief for Claude

**A. Build Pierre's chief of staff.** Interview first: where the agent folder should live, what Pierre needs help with, how he likes to communicate, what the agent may do without asking. Then create the folder: a core file (name Pierre chooses, role, tone, purposes, autonomy, approval list, must-never list), a routines file (start with a morning brief and a night shift), a run log, and a memory folder (voice, decisions, feedback, observed patterns — observations separate from confirmed facts). Start with conservative boundaries — draft-only email, no calendar changes — and widen only as trust is earned. The agent reads its instructions and memory before working, updates memory as it goes, and proposes improvements to its own core file for Pierre's approval. Expect the first version to be mediocre; the improvement loop is the product.

**B. Recreate the reel format.** Selfie talking-head with a title card naming the agent and its job, yellow highlighted captions, screen share of the real folder and core file, one quotable idea (memory you never read), boundaries stated proudly, anti-prompt honest close, full setup prompt in the caption. Adapt to Pierre's business and his agent's name rather than copying Donna or the creator's wording.

Placeholders Claude should ask Pierre about if not already known: the agent's name and job, what it should help with first, where its folder lives, and what it may do without asking.

## Verification limits

- Based on Instagram's stored post data, stored media understanding (summary, detected on-screen text, speech summary), the caption, and the reel thumbnail, checked 2026-12-27.
- Not verified: the full contents of Donna's core file or memory, how the routines are triggered technically, the previous Night Shift reel, frame-by-frame cut points.
