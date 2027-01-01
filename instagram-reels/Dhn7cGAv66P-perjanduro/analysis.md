# Instagram reel analysis — Dhn7cGAv66P

Prepared by Muse for Pierre on 2027-01-01, for later use in Claude via GitHub.
This is a summary and edit breakdown, not a copy of the original media.

## Source

- Reel: https://www.instagram.com/reel/Dhn7cGAv66P/
- Creator: Perjan (@perjanduro), Berlin app builder showing how he uses AI to save hours; small account, about 2.0k followers at checking
- Posted: 2026-12-31 11:01 (as returned by Instagram; timezone not stated in that field)
- Duration: about 66 seconds
- Format: animated explainer with AI-generated voice (disclosed in the caption) — a rendered computer, glowing cables and provider cards visualising the architecture; no presenter on camera
- Caption idea, in brief: what happens to your AI agents when the model behind them goes down? His sit on his own computer in Hermes, a free open-source agent; Claude and GPT are engines he can bolt in and take out. Nine agents, 167 skills as plain files, one-line model swaps, a fallback provider, nothing posted without approval. Comment HERMES for the link.
- Engagement at time of checking (context only, will change): about 81.9k plays, 1,133 likes, 478 comments — strong reach for the account size.

Claims note: Hermes, its openness, the agent and skill counts, and the model names shown are the creator's claims, not verified here. Check the project itself before adopting it.

## Core idea

Your agents should be yours. If your skills live only inside one company's app, that company owns your work — and when its model goes down, your agents go down with it. So separate the car from the engine: the agents, skills and memory live in a free open-source agent platform (Hermes) on your own computer, as plain files on your own disk. The model — Claude, GPT, whatever comes next — is an engine you bolt in, swap in seconds, and replace with one line of config when a better one ships. When an engine dies, the car keeps driving on the fallback.

## The setup, as presented

- **Nine agents** in the car: chief of staff, customer support, growth, link building, four product agents, and a release watch — shown as labelled chips (CS, SU, GR, LB, P1–P4, RW) wired into the machine.
- **167 skills as plain SKILL.md files** on his own disk. Plain files are the portability guarantee: nothing to move, nothing to rebuild when the model changes.
- **Mixed engines per agent:** four agents run on Claude, five on GPT, whichever fits the job. Model choice is per-agent configuration, not a platform commitment.
- **One-line upgrades:** a better model from the same provider is one line in `config.yaml`; the agent gets a new engine and every skill stays put.
- **Automatic fallback:** a fallback provider is configured, so if Claude goes down, Hermes switches itself to GPT and keeps working.
- **Approval gate:** a better engine still makes mistakes, so nothing gets posted until he says yes. Ownership includes the final say.

## Hook and opening frame

- Hook line: I can swap the brain of any of my nine AI agents between Claude and GPT in seconds, and every skill stays put. Capability plus permanence in one sentence.
- The thumbnail frame:
  - Dark background with a fine grid floor; a rendered silver desktop computer centre frame, cables glowing green from a central port up to nine labelled agent chips.
  - Above, two provider cards — GPT (openai-codex) dimmed, Claude (anthropic) lit with a green status dot — and a model tag reading claude-opus-5-5.
  - Headline text at the top with the word "brain" boxed like a selected object in a design tool; a large "9 agents" count at the left.
- Design language: product-render explainer, dark and technical, the architecture drawn as hardware. The swap is visualised as unplugging one engine card and plugging in another.

## Beat sheet (paraphrased, in order)

Exact cut timestamps were not verified frame-by-frame; treat this as the spoken/visual order, not a timecode log.

1. **Hook** — Swap any agent's brain between Claude and GPT in seconds; every skill stays put.
2. **Where agents live** — Not inside Claude, Codex or Cursor; in Hermes, free and open source, on his own computer.
3. **The metaphor** — Hermes is the car, the model is the engine.
4. **The car is his** — Nine agents, chief of staff to growth, skills as plain files on his disk.
5. **The engine is swappable** — Four on Claude, five on GPT, whichever fits the job.
6. **Upgrades** — Better model, one line changed, new engine; nothing moved or rebuilt.
7. **Failure** — When an engine dies the car keeps driving; Claude down means an automatic switch to GPT.
8. **The ownership argument** — Skills inside one company's app means that company owns your work.
9. **The gate** — Better engines still make mistakes; nothing posts until he approves.
10. **CTA** — Comment HERMES for the link. Your agents should be yours.

## On-screen text pattern

- Captions in short chunks over the animation, with key words boxed or highlighted.
- The architecture is labelled in the render itself: provider cards with their access routes, model tag, agent chips with abbreviations, the agent count.
- Numbers do the persuading: nine agents, seconds to swap, one line of config, 167 skills in the caption.

## Edit grammar to recreate

- **Ownership as the argument.** Most agent content sells capability; this sells sovereignty — your files, your disk, your approval. It lands because platform lock-in is a real anxiety for anyone who has built skills inside one app.
- **Car and engine.** One metaphor carries the whole architecture: chassis, engine swap, breakdown, fallback. No diagram needed.
- **Failure as a feature demo.** The outage scenario — what happens when the model goes down — turns reliability into a selling point competitors cannot claim.
- **Plain files as proof.** SKILL.md on disk and one line in config.yaml are concrete, checkable details that make portability believable rather than rhetorical.
- **Mixed fleet.** Four on Claude, five on GPT quietly demonstrates that the choice is per job, which is the routing idea from the Jarvis reel made tangible.
- **Approval gate as closer.** Ending on human approval answers the autonomy objection before the CTA.
- **Disclosed AI voice.** The caption states the voice is AI-generated — transparency that fits the ownership theme and costs nothing.
- **Comment-keyword funnel.** HERMES for the link, with 478 comments at checking.

## How this connects to the rest of the library

- This is the Jarvis model-routing step (`DhY2kbuhDRK-chase-h-ai`, step 6) promoted to the whole architecture: routing not as bells and whistles but as insurance.
- Plain SKILL.md files on your own disk is the agent-team folder (`DgrtJ1OJ34-codebyraydoan`) and Donna's folder (`DeyMtniz4oG-iknowanaiguy`) taken to their conclusion — the folder is the asset, the model is rented.
- The nine named agents echo the supervisor-plus-specialists dashboard (`DhLwq_IJClx-mattxwebb`) and the one-orchestrator-per-client pattern (`Dg4y5EXNKsY-mccauleyio`), here organised by function instead of client.
- It also rhymes with this repo's own premise (`DhJsTxcMBfd-shawnlemuel-ai`): analyses in Pierre's GitHub, readable by whatever tool comes next, rather than trapped in one app's chat history.

## Recreation / implementation brief for Claude

**A. Make Pierre's agents portable.** Inventory his agents, skills and memory; store them as plain files (SKILL.md and markdown) in a folder he owns, independent of any one app; put model choice in one config file per agent so engines can be swapped per job; configure a fallback provider so an outage degrades instead of stopping work; keep an approval gate on anything published or sent. Evaluate Hermes itself against that checklist before adopting it — verify the project, its licence, its maintenance and how it handles credentials — rather than taking the reel's claims at face value. Start with one agent migrated and one deliberate engine swap as the test.

**B. Recreate the reel format.** Animated product-render explainer, dark technical palette, architecture drawn as hardware with labelled chips and provider cards, one governing metaphor, numbers as proof, failure scenario as a feature, approval gate before the CTA, disclosed AI voice if used, comment-keyword funnel. Adapt to Pierre's business and his real setup rather than copying the creator's render or wording.

Placeholders Claude should ask Pierre about if not already known: which agents and skills he already has and where they live, which providers he has access to, what must never post without his approval, and whether he wants the portability setup built, the format recreated, or both.

## Verification limits

- Based on Instagram's stored post data, stored media understanding (summary, detected on-screen text, speech summary), the caption, and the reel thumbnail, checked 2027-01-01.
- Not verified: Hermes itself — its existence, licence, capabilities or security — the agent and skill counts, model names and availability, fallback behaviour in practice, frame-by-frame cut points.
