# Instagram reel analysis — DhmKab7K6ZS

Prepared by Muse for Pierre on 2027-01-02, for later use in Claude via GitHub.
This is a summary and edit breakdown, not a copy of the original media.

## Source

- Reel: https://www.instagram.com/reel/DhmKab7K6ZS/
- Creator: Ricky (@ricky_sigmaflowai), founder of SigmaFlowAI, AI voice agents and automations; small account, about 2.6k followers at checking
- Posted: 2026-12-30 18:33 (as returned by Instagram; timezone not stated in that field)
- Duration: about 101 seconds
- Format: AI-avatar presenter in a home studio with the six steps listed at the top of the screen throughout; screen demos with planted bugs; disclosed in the caption that the presenter is his AI avatar, the voice an AI copy, and the cover photo AI-generated
- Caption idea, in brief: you can run Claude Code like the team that builds it — six steps from a talk by Lydia Hallie, who is on that team at Anthropic, each summarised in a line, with unusually thorough small print (see below). Comment COPY for all six ready to paste, plus her talk.
- Engagement at time of checking (context only, will change): about 16.0k plays, 161 likes, 94 comments.

Attribution note: this is a creator's distillation of Lydia Hallie's talk "Rethinking Claude Code Best Practices", with his own files written from the talk and Anthropic's docs. He states SigmaFlowAI is not affiliated with Anthropic or Hallie. Treat the steps as second-hand until checked against the talk or the docs.

## Core idea

Run Claude Code the way its own team does: less instruction, more enforcement. Trim the context file to what Claude cannot see, define done precisely, enforce checks with hooks Claude cannot skip, let a separate Claude review, coordinate through one session, and only then let it run hands-off inside deny rules. Autonomy is earned by guardrails, not granted by prompting harder.

## The six steps, as presented

1. **Trim your CLAUDE.md.** Keep only what Claude cannot see in the code. Cut the tech stack, the folder map and the all-caps warnings — the demo file goes from 52 lines to 14, mocking the genre: always run the tests, never touch the login file, think very very hard. Then run `/doctor prompt-audit` to catch old or conflicting rules.
2. **Say what done looks like.** Vague prompts produce vague finishes — the same login-migration prompt run three times leaves the old API in, moves only new logins, or logs everybody out. Instead define completion criteria explicitly, in a DONE.md style: the marble-machine example requires the bell to ring within 90 seconds of opening it the way a visitor would, every time, and only then the sign turns to DONE. Have Claude split the job, test each piece and show the output.
3. **Enforce it with hooks.** Claude can skip a prompt; it cannot skip a hook. Wire the linter to every edit (PostToolUse), the task's tests to every finished task (TaskCompleted), and the full suite to before Claude can stop (Stop). The exit-code detail matters: exit 1 means the test failed but still counts as done; exit 2 sends Claude back to fix it.
4. **A separate Claude reviews.** Run `/code-review` with fresh instances rather than the author reviewing its own work. Her team has more agents check each bug, then humans review by risk.
5. **One coordinator session.** You talk to one Claude whose job is coordination, not code: split the goal into tasks, start a background agent for each — login, tests, docs, billing in the demo — track them and check what comes back, compacting when done.
6. **Let it run hands off.** Auto mode on, deny rules in settings.json for what you cannot undo — reading secret files like api-key.txt and .env, destructive git commands like reset --hard — and big jobs in the cloud. The small print is honest: auto mode and deny rules lower the risk, they do not remove it.

## The small print, which is part of the content

The caption discloses more than most reels in this library: Claude Code needs a paid plan or API account; the talk is Hallie's, the files he sends are his, written from it and Anthropic's docs; the bugs in the video were planted in a small project of theirs; the cloud step was not actually run; the presenter, voice and cover photo are AI-generated; no affiliation with Anthropic or Hallie. That candour is itself a technique worth copying — it pre-empts every sceptical comment.

## Hook and opening frame

- Hook line: you can run Claude Code like the team that builds it. Insider access promised in one sentence, with Lydia Hallie named as the source.
- The thumbnail/cover frame (AI-generated, per the caption):
  - The presenter grinning in a warm wooden workshop, a glass marble floating by his raised hand and a large brass bell beside his head — props from the marble-machine done example.
  - Bold white text: "CLAUDE SETUP:" over a purple bar reading "COPY. Paste." in mixed sans and italic serif.
  - A wooden sign with brass letters spelling DONE across the bottom.
- Design language: warm, tactile, slightly theatrical — the opposite of the dark terminal aesthetic elsewhere in this library. The cover sells the outcome (done) rather than the tooling.

## Beat sheet (paraphrased, in order)

Exact cut timestamps were not verified frame-by-frame; treat this as the spoken/visual order, not a timecode log.

1. **Hook** — Run Claude Code like the team that builds it; six steps from Lydia Hallie's talk.
2. **Step 1** — Trim CLAUDE.md to what Claude cannot see; 52 lines to 14; `/doctor prompt-audit`.
3. **Step 2** — Say what done looks like; three runs of a vague prompt, three failures; explicit criteria.
4. **Step 3** — Enforce with hooks; linter, task tests, full suite; exit 1 versus exit 2.
5. **Step 4** — A separate Claude reviews; `/code-review`; agents first, humans by risk.
6. **Step 5** — One coordinator session that starts and tracks the others.
7. **Step 6** — Hands off: auto mode, deny rules, big jobs in the cloud.
8. **CTA** — Comment COPY for all six ready to paste, plus her talk.

## On-screen text pattern

- The six steps listed at the top of the screen throughout, so viewers always know where they are — the same progress furniture as the editor reel's 1–5 track.
- Artefacts shown, not described: the bloated CLAUDE.md with its all-caps warnings, the line-count reduction, the DONE criteria, the hook table, the coordinator prompt, the deny rules as actual settings JSON.
- Captions in short chunks; the spoken script is tight enough that the caption can restate all six steps in prose.

## Edit grammar to recreate

- **Insider sourcing.** "Like the team that builds it", with a named person and her talk title on screen, borrows authority the way the Tobi Lütke prompt and Paul Jun essay did in earlier items — and the credit is explicit.
- **Mock the anti-pattern.** The bloated CLAUDE.md shown in full — important, always, never ever — is funny because every viewer has written one. Showing the bad version sells the trim better than describing it.
- **Same prompt, three failures.** Running one vague prompt three times with three different wrong outcomes demonstrates nondeterminism concretely; it is the argument for defining done.
- **Exit-code detail.** Exit 1 versus exit 2 is the kind of specific, non-obvious fact that makes a tutorial feel practitioner-grade and gets saved.
- **Deny rules as the autonomy enabler.** Hands-off running is framed as safe because of what is forbidden, not because the model is trusted — the Donna must-never list, mechanised.
- **Radical small print.** Planted bugs, unrun cloud step, AI avatar, no affiliation — disclosed unprompted. In a genre of hype, candour is differentiation.
- **Comment-keyword funnel.** COPY for the files plus the talk, stacking the artefact and the primary source in one offer.

## How this connects to the rest of the library

- This is the second Anthropic-insider item after Boris Cherny's tips (`DhU86UrDHoe-evolving-ai`), and they corroborate each other: auto mode, cloud runs, a verify discipline, principles in markdown. Where Cherny's list was curated second-hand, this one names its talk.
- Hooks as enforcement is the AI-SDLC reel's thesis (`DhIw-VNIWXU-practicalskills-ai` — skills encode policy, hooks hard-enforce) with the actual hook points named.
- Trimming CLAUDE.md to what Claude cannot see refines the agent-team folder (`DgrtJ1OJ34-codebyraydoan`): the rules file should be short because the code is the documentation.
- Say what done looks like is Anthropic's own prompting carousel (`Dha5JJeoOyv-claudeai`) step 2 and 3 — set the bar, give it a way to check — turned into a file.
- One coordinator session is the supervisor pattern from the building-firm dashboard (`DhLwq_IJClx-mattxwebb`) and the per-client orchestrator (`Dg4y5EXNKsY-mccauleyio`), here as a single conversational front door.

## Recreation / implementation brief for Claude

**A. Apply the six steps to Pierre's setup.** Audit his CLAUDE.md: cut anything visible in the code, all-caps warnings and stale rules, keeping only what Claude cannot infer; run a prompt audit for conflicts. For each significant job, write explicit done criteria before starting and have Claude split, test and show output against them. Wire hooks — linter on edit, task tests on completion, full suite before stopping — with exit code 2 so failures send Claude back to fix rather than counting as done. Review with a separate Claude instance before human review, prioritised by risk. Run one coordinator session that delegates to background agents and tracks them. Only then enable auto mode with deny rules for secrets and irreversible commands, and move big jobs to the cloud. Verify command names and hook behaviour against Anthropic's current docs and Hallie's talk before relying on them, since this reel is a distillation.

**B. Recreate the reel format.** Warm tactile cover selling the outcome, insider hook with named source, step list pinned on screen, anti-pattern shown and mocked, same-prompt-three-failures demo, one practitioner-grade detail per step, radical small print in the caption, comment-keyword CTA offering files plus primary source. Adapt to Pierre's business and his real setup rather than copying the creator's avatar, props or wording.

Placeholders Claude should ask Pierre about if not already known: his current CLAUDE.md and project setup, which checks should be hook-enforced, what belongs on his deny list, and whether he wants the setup applied, the format recreated, or both.

## Verification limits

- Based on Instagram's stored post data, stored media understanding (summary, detected on-screen text, speech summary), the caption, and the reel thumbnail, checked 2027-01-02.
- Not verified: Lydia Hallie's talk itself, whether the commands and hook semantics work as described in current Claude Code, the files behind the comment funnel, frame-by-frame cut points. The creator himself notes the bugs were planted and the cloud step was not run.
