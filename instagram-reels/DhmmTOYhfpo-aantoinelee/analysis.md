# Instagram reel analysis — DhmmTOYhfpo

Prepared by Muse for Pierre on 2027-01-02, for later use in Claude via GitHub.
This is a summary and edit breakdown, not a copy of the original media.

## Source

- Reel: https://www.instagram.com/reel/DhmmTOYhfpo/
- Creator: Antoine Lee (@aantoinelee), Singapore, Carnegie Mellon class of 2030, building at examon.ai per his bio; about 35.6k followers at checking
- Posted: 2026-12-30 22:37 (as returned by Instagram; timezone not stated in that field)
- Duration: about 70 seconds
- Format: talking-head presenter in a university lounge, tool icons floating around him, screen recordings of each tool cut in; numbered listicle, fast pace
- Caption: one line — seven tools he uses with Claude Code to ship 10x faster.
- Engagement at time of checking (context only, will change): about 33.2k plays, 221 likes, 89 comments.

Claims note: the hackathon wins, six figures in AI credits and 10x-faster framing are the creator's claims, not verified here. The tool list itself is concrete and checkable.

## Core idea

Claude Code alone is not the setup — the tools around it are. Seven additions turn a single coding agent into a shipping system: parallel agents you can supervise, shared task context across repos, eyes to test what it built, an independent reviewer, design references from successful apps, custom assets instead of generic stock, and cloud execution so work does not depend on an open laptop.

## The seven tools, as presented

1. **Claude Code agents.** Multitask with panes and workspaces to organise sessions; a ring highlights any session that needs your attention. Supervision is the feature — many agents, one glance to see who is blocked.
2. **Linear, read by agents via MCP.** Tasks and projects organised in Linear, but the important part is that agents read it through MCP, creating shared context for every agent across all repos. The task tracker becomes the team's common memory.
3. **Playwright MCP.** Gives the agent eyes: it can open your website, click through things, and test that they work as expected, rather than assuming the code it wrote behaves.
4. **An AI code reviewer.** CodeRabbit or Greptile, reviewing each change against the whole codebase — not just the diff in isolation.
5. **Mobbin MCP.** Lets Claude pull designs from the most successful apps, see what they do well, and bring those ideas into your own UI, instead of designing from a blank page.
6. **Custom asset generation.** Connect Claude to Fal AI or Higgsfield to create your own assets, so the site looks less generic than stock imagery makes it.
7. **Cloud execution.** Run agentic work in the cloud, because everything before it needs your laptop open. The last tool removes the physical constraint on the other six.

## Hook and opening frame

- Hook line: if you use Claude Code like this — a naive "build me a $1m a month startup" prompt is shown — but you keep seeing other people run this, these are the seven tools I use around Claude Code every single day. The gap between the viewer's setup and the screenshots they envy is the hook.
- Credibility beat immediately after: this is the setup he used to win some of the biggest hackathons run by Cursor and Google, winning over six figures in AI credits, with photos shown.
- The thumbnail frame:
  - The presenter seated in a modern university lounge, red Carnegie Mellon sweatshirt, notebook on his lap, mid-sentence to camera.
  - Seven tool app icons floating in an arc around his head.
  - Caption text across his chest, with "7 tools" set large in yellow italic serif.
- Design language: bright, casual, campus-real. The floating icons promise a list; the sweatshirt and lounge certify the student-builder persona the credibility claim depends on.

## Beat sheet (paraphrased, in order)

Exact cut timestamps were not verified frame-by-frame; treat this as the spoken/visual order, not a timecode log.

1. **Hook** — You prompt like this; other people run that; seven tools around Claude Code, used daily.
2. **Credibility** — Hackathon wins at Cursor and Google events, six figures in AI credits.
3. **Tool 1** — Claude Code agents: panes, workspaces, attention ring.
4. **Tool 2** — Linear via MCP: shared context across all repos.
5. **Tool 3** — Playwright MCP: agent eyes, click-through testing.
6. **Tool 4** — AI code reviewer: CodeRabbit or Greptile against the whole codebase.
7. **Tool 5** — Mobbin MCP: successful app designs into your UI.
8. **Tool 6** — Fal AI or Higgsfield: custom assets, less generic.
9. **Tool 7** — Cloud execution: no open laptop required.
10. **CTA** — He will break down each setup; follow for more, comment SETUP for the full guide.

## On-screen text pattern

- Numbered tool cards (#1 to #7) with the tool name, then captions in short chunks with key phrases highlighted.
- Screen recordings show each tool in use — agent panes, Linear, browser testing — rather than logos alone.
- The floating-icon motif from the cover recurs as each tool is introduced, tying the list together visually.

## Edit grammar to recreate

- **Envy-gap hook.** Contrasting the viewer's naive prompt with the multi-agent setups they keep seeing names an insecurity precisely, then promises the missing pieces.
- **Credibility before content.** Hackathon wins and credits come before tool one, so the list reads as a winner's stack rather than a roundup. It is a claim, but the placement is the technique.
- **Each tool answers a named pain.** Blocked sessions you cannot see, agents without shared context, code never actually run, diffs reviewed without codebase context, blank-page design, generic stock, laptop-bound work. The list is organised by friction, not category.
- **MCP as the connective tissue.** Three of the seven are MCP connections — Linear, Playwright, Mobbin — quietly teaching that the pattern is connecting Claude to the tools you already use, echoing Cherny's connect-everyday-tools tip.
- **Eyes as the metaphor.** Playwright is sold as giving the agent eyes, the same move as the car-and-engine and melody-and-riff metaphors elsewhere in this library: one image per idea.
- **Series promise plus keyword.** Breaking down each setup in future reels gives a follow reason; comment SETUP captures the impatient. Two funnels, one close.

## How this connects to the rest of the library

- Tool 7 is Cherny's run-everything-in-the-cloud (`DhU86UrDHoe-evolving-ai`) and the McCauley persistent-session pattern (`Dg4y5EXNKsY-mccauleyio`) stated as a shopping list item.
- Tool 4 is Lydia Hallie's separate-Claude review (`DhmKab7K6ZS-ricky-sigmaflowai`) outsourced to a dedicated reviewer product.
- Tool 3, Playwright as eyes, is the same tool the video editor system uses to check frames (`DhNvn4rBDqY-chase-h-ai`), here generalised to testing whole sites — and it is Anthropic's give-it-a-way-to-check tip (`Dha5JJeoOyv-claudeai`) with a browser attached.
- Tool 2, Linear as shared agent context, is the second-brain idea (`DhY2kbuhDRK-chase-h-ai`) applied to tasks instead of notes: one place every agent reads.
- Tools 5 and 6 address the generic-output problem from the design side, complementing the Ramp melody (`DhjvvQKh9Tm-iambrandenchong`): references and custom assets are how a riff stays recognisable instead of default.

## Recreation / implementation brief for Claude

**A. Assemble the stack for Pierre.** In order of leverage: set up parallel agent sessions with clear supervision (panes, workspaces, attention signals); connect his task tracker via MCP so every agent shares context across repos; add Playwright MCP so agents test what they build in a real browser; add an AI code reviewer that checks changes against the whole codebase; connect a design-reference source like Mobbin for UI work; connect an asset generator (Fal AI or Higgsfield) for custom visuals; move long-running agentic work to the cloud so it does not depend on his laptop. Verify each tool's current availability, pricing and MCP support before adopting, and introduce them one at a time against a named pain rather than installing all seven at once.

**B. Recreate the reel format.** Bright real-location talking head, floating tool icons, envy-gap hook with the naive prompt shown, credibility beat before the list, one pain per tool, screen proof for each, series promise plus comment-keyword CTA. Adapt to Pierre's business and his actual stack and results rather than copying the creator's claims or persona.

Placeholders Claude should ask Pierre about if not already known: which of the seven he already uses, where his tasks currently live, what he is shipping that needs design references or custom assets, and whether he wants the stack assembled, the format recreated, or both.

## Verification limits

- Based on Instagram's stored post data, stored media understanding (summary, detected on-screen text, speech summary), the caption, and the reel thumbnail, checked 2027-01-02.
- Not verified: hackathon wins or credit figures, each tool's current features or MCP support, the setup guide behind the comment funnel, frame-by-frame cut points.
