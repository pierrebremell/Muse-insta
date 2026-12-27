# Instagram reel analysis — DhcR6DCBIz6

Prepared by Muse for Pierre on 2026-12-27, for later use in Claude via GitHub.
This is a summary and edit breakdown, not a copy of the original media.

## Source

- Reel: https://www.instagram.com/reel/DhcR6DCBIz6/
- Creator: Nick Saraev (@nick_saraev), founder of Maker School, teaches beginners to land AI clients per his bio; about 807k followers at checking
- Posted: 2026-12-26 22:25 (as returned by Instagram; timezone not stated in that field)
- Duration: about 37 seconds — the shortest tutorial in this library so far
- Format: talking-head presenter intercut with screen recordings of the Wikipedia guide and Claude Code; fast, dense editing
- Caption idea, in brief: comment WIKI for the free Claude prompt. The caption restates the whole method in prose, step by step, like the McCauley reel.
- Engagement at time of checking (context only, will change): about 18.2k plays, 223 likes, 300 comments — comments outnumbering likes, the signature of a comment-keyword funnel working.

## Core idea

Wikipedia's editors maintain a guide to spotting AI writing — "Wikipedia: Signs of AI writing", kept by the volunteer WikiProject AI Cleanup — and they just updated it. That makes it a ready-made, externally maintained checklist of AI tells. Invert it: paste the guide into Claude Code, turn it into a skill with one rule — never write like this — and run your drafts against it. The detection manual becomes the prevention manual, and when Wikipedia updates the guide again, you re-run the prompt to refresh the skill.

## The signs named

From the guide as shown on screen, including the latest update:

- **Em dashes dropped as a sign** — overuse was a tell from 2022 to about September 2026, but newer models are often built not to use them, so the guide no longer flags them. The tell list evolves as models change.
- **Undue emphasis on significance** — making everything sound important, every event a pivotal moment.
- **Superficial analyses** — over-explaining facts with tacked-on significance, of the "creating a lively community within its borders" kind.
- **Rule of three** — listing everything in threes.
- **Outline-like conclusions** — bland endings about challenges and future prospects, "despite these challenges" constructions.
- Also listed on the checklist card: vague attributions, "AI vocabulary" words, negative parallelisms ("not just X, but also Y"), collaborative-communication phrasing, phrasal templates, broken external links, and pronounced shifts in writing style — plus a section on signs of human writing.

## The method, as presented

1. **Copy the guide's link** and paste it into Claude Code.
2. **Turn the whole guide into a skill** with one rule: never, ever write like this. The demo names the skill `wiki-ai-signs`, described as writing like a real person using Wikipedia's signs. Each sign becomes a short checklist item with an AI version and a human version side by side.
3. **Run drafts against the skill.** Whenever Claude writes emails, posts or essays, ask it to check them against the skill. It finds the lines that sound like AI and rewrites only those, so meaning and tone stay the same — the demo strips stock phrases of the "I hope this email finds you well" and "it's a game-changer" kind into direct language.
4. **Refresh when the source updates.** When Wikipedia revises the guide again, paste the prompt again to regenerate the skill. The checklist stays current because someone else maintains it.

## Hook and opening frame

- Hook line: Wikipedia just updated its guide on how to spot AI writing — and here is how you can use it to your advantage. News plus inversion in one sentence.
- The thumbnail/cover frame:
  - Dark tech-textured background with the Claude wordmark and its orange asterisk at the top.
  - The presenter centre frame, finger to his lips in a "shh" pose, flanked by two app-style icons — an orange pixel robot on black, and a blue "Ai" tile.
  - Huge white text at the bottom: "STOP AI SLOP", with "IN YOUR WRITING" in white on a red bar beneath.
- Design language: high-contrast YouTube-thumbnail grammar — face, logos, three-word promise, red accent. Built to be read at grid size, unlike the raw screen captures elsewhere in this library.

## Beat sheet (paraphrased, in order)

Exact cut timestamps were not verified frame-by-frame; treat this as the spoken/visual order, not a timecode log.

1. **Hook** — Wikipedia updated its AI-writing guide; use it to your advantage.
2. **What the guide is** — The page Wikipedia's own editors use to catch AI-written articles, kept by WikiProject AI Cleanup.
3. **What changed** — Em dashes dropped as a sign; now it flags over-explaining, threes, bland endings, inflated significance.
4. **The inversion** — Which makes it the perfect checklist to teach your AI to write like a real person.
5. **Build the skill** — Paste the link into Claude Code; turn the guide into a skill with the one rule.
6. **Use it** — Run emails, posts and essays against the skill; only the AI-sounding lines get rewritten.
7. **CTA** — He has already made the setup prompt; comment WIKI and he will send it free.

## On-screen text pattern

- Word-by-word captions in short chunks, fast enough to match the 37-second runtime.
- Screen recordings carry the proof: the actual Wikipedia page with its headings, the checklist card listing every sign, the Claude Code terminal with the skill file being written, and before/after draft text.
- The skill file itself is shown — name, description, the one rule, example phrases to avoid — so the artefact feels concrete and copyable.

## Edit grammar to recreate

- **Invert a detection tool.** The creative move is taking something built to catch AI and using it to prevent AI-sounding output. Any expert checklist — an editor's style guide, a reviewer's rejection reasons — can be inverted the same way.
- **Borrow maintained authority.** Wikipedia's volunteers keep the list current; the creator does not have to. Framing the skill as refreshable turns a static prompt into a living one.
- **News hook.** "Just updated" gives a reason to watch now, and the em-dash detail is a small surprise that proves he read the update.
- **One rule, not fifty.** The whole guide compresses into a single instruction — never write like this — with the checklist as reference. Simple to remember, simple to sell.
- **Surgical rewrite promise.** Only the flagged lines change; meaning and tone stay. That answers the obvious objection that humanising tools flatten your voice.
- **Comment-keyword funnel.** WIKI in the comments for the prompt, with 300 comments against 223 likes at checking — the mechanic is visibly working.

## How this connects to the rest of the library

- This is a skill in exactly the sense of the agent-team reel (`DgrtJ1OJ34-codebyraydoan`) and the Jarvis skill library (`DhY2kbuhDRK-chase-h-ai`) — but sourced from an external maintained document rather than a brain dump.
- Running drafts against a checklist is tip 3 and tip 4 of the Anthropic carousel (`Dha5JJeoOyv-claudeai`) applied to writing: give Claude a way to check its work, then make it look again.
- The refresh-when-updated step mirrors the routines idea in Boris Cherny's tips (`DhU86UrDHoe-evolving-ai`): recurring maintenance instead of one-off setup.

## Recreation / implementation brief for Claude

**A. Build the skill.** Fetch Wikipedia's "Signs of AI writing" page, turn each sign into a short checklist item with an AI-sounding example and a human rewrite side by side, and save it as a reusable skill (for example `wiki-ai-signs`) with the one rule: never write like this. Apply it to Pierre's emails, posts and other writing by rewriting only flagged lines and showing what changed. Note the guide is a living page — re-fetch it periodically rather than treating the skill as finished, and check the current version before relying on which signs it lists. Adapt the checklist to Swedish if Pierre writes in Swedish, since several tells are English-specific.

**B. Recreate the reel format.** Thumbnail-first design with face, logos and a three-word promise; news-plus-inversion hook; show the real source document; compress to one rule; demo the before/after on real draft types; comment-keyword CTA. Adapt to Pierre's business and his own examples rather than copying the creator's branding or wording.

Placeholders Claude should ask Pierre about if not already known: which writing he wants checked (emails, posts, sales copy), in which language, and whether he wants the skill built, the format recreated, or both.

## Verification limits

- Based on Instagram's stored post data, stored media understanding (summary, detected on-screen text, speech summary), the caption, and the reel thumbnail, checked 2026-12-27.
- Not verified: the current content of the Wikipedia guide itself, whether the em-dash change happened as described, the exact setup prompt behind the comment funnel, frame-by-frame cut points. Check the Wikipedia page directly before building the skill.
