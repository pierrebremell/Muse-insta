# Instagram reel analysis — DhIw-VNIWXU

Prepared by Muse for Pierre on 2026-12-21, for later use in Claude via GitHub.
This is a summary and edit breakdown, not a copy of the original media.

## Source

- Reel: https://www.instagram.com/reel/DhIw-VNIWXU/
- Creator: Practicalskills.ai (@practicalskills.ai), professional programmes for tech careers, AI and data engineering
- Posted: 2026-12-19 08:33 (as returned by Instagram; timezone not stated in that field)
- Duration: about 53 seconds
- Format: vertical animated explainer with voiceover; no presenter on camera. The reel presents what it describes as Anthropic's "AI-SDLC Playbook", a stage-by-stage guide to rebuilding software development around AI agents, framed as "the new SDLC" for 2026.
- Caption idea, in brief: coding with AI is fast, so the bottleneck has moved to planning, review and deployment; every stage commits a file so the audit trail lives in git; guardrails come in two layers (skills and hooks); AI reviews every PR but a human approves the merge; in production the agent monitors, diagnoses and writes a new intent, closing the loop. Save prompt plus follow CTA.
- Engagement at time of checking (context only, will change): about 88.8k plays, 835 likes, 19 comments.

Important attribution note: "Anthropic just released" is the creator's framing. This analysis does not verify that Anthropic published a document with this name or contents. Check Anthropic's own sources before citing the playbook as an Anthropic publication.

## Core idea

AI writes code in hours, while planning, review and deployment still run at human speed over days — so the bottleneck has moved. The fix is a five-stage software development lifecycle rebuilt around agents:

1. **Plan**
2. **Build**
3. **Review**
4. **Deploy**
5. **Operate**

One rule makes the whole thing auditable: **every stage commits a file**. Handoffs between humans and agents become artefacts in git rather than chat history.

## The commit-per-stage chain

| Stage artefact | What it captures |
|---|---|
| `intent.md` | The idea, written down |
| `spec.md` | What it must do |
| `plan.md` | How it gets built |
| `src/app.ts` | The working code |

Each artefact is shown with a short commit hash, and then as lines in a `git log`, so the audit trail is visual, not just claimed. In the operate stage the loop closes with a machine-written `intent.yaml` (example shown: target an auth service, rotate keys, require MFA as a guard) — production incidents become new intents at the top of the same pipeline.

## Guardrails: the two layers, plus review

- **Layer 01 — Skills: company policy, encoded.** Examples shown: never touch production data; cite the file you changed; ask before you spend. Soft guidance the agent reads and follows.
- **Layer 02 — Hooks: hard enforcement.** A pre-tool-use hook runs before an action and can hard-stop it; the example shows an unsafe action blocked with a failing exit code, so the action never ran. Policy that cannot be talked around.
- **AI code review that approves nothing.** The AI reviews every pull request and leaves notes per file, but approval is explicitly not permitted for it: human approval is required to merge, and the main branch stays protected.

The distinction to steal: skills persuade, hooks enforce, humans approve. Each layer has a different failure mode, and the reel names all three.

## Hook and opening frame

- News hook: a named company, "just released", a named playbook, and a year ("the new SDLC 2026"). It borrows authority and urgency in the first seconds, then lists the five stages so the viewer knows the shape of the next minute.
- The thumbnail/cover frame is a clean title card:
  - Pale cream background, lots of empty space.
  - A small pill outline at the top reading "ANTHROPIC · JUST RELEASED".
  - Huge bold type: "AI-SDLC" in black, "PLAYBOOK" in orange beneath it with an orange underline rule.
  - A smaller subtitle: the stage-by-stage guide to rebuilding software development, with "with AI" picked out in orange.
  - A rounded brand card at the bottom with the creator's brain-and-gear logo and domain.
- Design language: cream, black, orange accent. Poster-like and legible at thumbnail size; the opposite of the dark terminal aesthetic most AI reels use, which is itself a differentiator in a feed.

## Beat sheet (paraphrased, in order)

Exact cut timestamps were not verified frame-by-frame; treat this as the spoken/visual order, not a timecode log.

1. **News hook** — Anthropic, a new AI-SDLC playbook, five stages rebuilt around agents.
2. **Premise** — A duration comparison: AI code in hours versus planning, review and deployment in days. The bottleneck moved to human speed.
3. **The rule** — Every stage commits a file: intent, spec, plan, then code, each with its hash, then the same four lines as a git log audit trail.
4. **Guardrails** — Two layers: skills encode policy, hooks hard-enforce with a blocked-action example.
5. **Review** — AI reviews every PR and approves nothing; a human approves the merge; main is protected.
6. **Operate** — In production the agent monitors services, spots a breach on the auth service, diagnoses it, and writes a new intent file to rotate keys. Loop closed.
7. **Close** — Wrap-up card with a follow-for-more CTA and the creator's handle.

## On-screen text pattern

- Every screen is a designed card, not captions over footage: a kicker label (the premise, the playbook, guardrails, AI code review, deployed/in production), then one large claim, then supporting detail in smaller type.
- Numbers do structural work: five stages numbered 01–05, guardrail layers numbered, artefacts numbered with commit hashes.
- Mock UI artefacts carry the proof: a git log, a pre-tool-use hook blocking an action, a PR review with per-file note counts and a disabled approve button, a production monitor with services, uptime and a breach alert, and the generated `intent.yaml`.
- Short verdict phrases land each section: the bottleneck moved; every stage commits a file; approves nothing; human approval required; loop closed.

## Edit grammar to recreate

- **Animated explainer, no face.** Authority comes from design and structure, not a presenter. This is the most producible format in this library: cards, type and mock UI.
- **One claim per card.** Each screen makes a single assertion in large type, then shows a small artefact as evidence. The voiceover paraphrases the card rather than reading it word for word.
- **Borrowed-authority hook.** Company name plus "just released" plus a named document plus a year. Effective, but only honest if the source document is real and checked — verify before recreating this move.
- **Comparison table as premise.** Hours versus days makes the problem visual in two seconds and justifies everything after it.
- **Artefacts over abstractions.** Filenames, hashes, a git log, a blocked hook, a disabled approve button. The viewer leaves believing they could implement it, which drives saves.
- **Loop diagram as ending.** The operate stage feeding a new intent back to plan gives the framework a memorable shape and a natural final card.
- **Save framing in the caption.** "Save this for your next sprint planning" ties the save to a specific future moment, which is stronger than a generic save request.

## Recreation / implementation brief for Claude

Pierre saved this reel presumably for both the framework and the format. When he asks, Claude can do either or both:

**A. Implement the workflow.** Set up a commit-per-stage pipeline in Pierre's project: `intent.md` → `spec.md` → `plan.md` → code, each committed before the next stage starts; skills encoding his policies (for example never touch production data, cite changed files, ask before spending); hooks that hard-block unsafe pre-tool actions; AI review on every PR with human-only merge approval and a protected main branch; and, where relevant, monitoring that drafts a new intent file when something breaks. Verify any claim about an Anthropic playbook against Anthropic's own documentation first, and adapt the stages to the size of Pierre's team rather than copying enterprise ceremony.

**B. Recreate the reel format.** Cream background, black and orange type, pill kicker, huge two-line title with one word in the accent colour, brand card at the bottom. Then one designed card per claim: kicker, large verdict phrase, mock artefact as evidence (table, log, blocked action, review panel, monitor). Voiceover paraphrases each card in one or two sentences. Number the stages. End with the loop closing and a follow CTA; put a save-for-a-specific-moment line in the caption. Roughly 50 seconds.

Placeholders Claude should ask Pierre about if not already known: which project or business the pipeline is for, his brand colours and series name, and whether he wants the framework implemented, the reel recreated, or both.

## Verification limits

- Based on Instagram's stored post data, stored media understanding (summary, detected on-screen text, speech summary), the caption, and the reel thumbnail, checked 2026-12-21.
- Not verified: whether Anthropic has published an "AI-SDLC Playbook" with these contents; frame-by-frame cut points or animation timing; exact typography beyond the cover frame; music/audio levels. Check the source reel and Anthropic's own publications before treating the framework as Anthropic guidance.
