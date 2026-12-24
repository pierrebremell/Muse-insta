# Instagram carousel analysis — DhU86UrDHoe

Prepared by Muse for Pierre on 2026-12-24, for later use in Claude via GitHub.
This is a summary and format breakdown, not a copy of the original media.
Note: this one is a carousel post, not a reel, filed alongside the reel analyses for consistency.

## Source

- Post: https://www.instagram.com/p/DhU86UrDHoe/ (Pierre's link pointed at slide 9)
- Creator: Evolving AI (@evolving.ai), a large AI-news account (about 5.0M followers at checking)
- Posted: 2026-12-24 02:07 (as returned by Instagram; timezone not stated in that field)
- Format: 15-slide carousel — 14 image slides and one video slide — with background music, curating a thread Boris Cherny (@bcherny on X) posted about how he uses Claude Code heading into 2027. Cherny is identified as the engineer who created Claude Code.
- Caption idea, in brief: his workflow changed dramatically in a year; he now runs almost everything in the cloud and lets Claude work independently for days or weeks; here are 12 tips, swipe for the full breakdown including exact prompts. Source credited to @bcherny on X.
- Engagement at time of checking (context only, will change): about 1,580 likes, 12 comments.

Attribution note: this is a second-hand curation of an X thread, summarised again here. The tips, percentages, product names and model versions are as presented in the carousel and were not verified against Cherny's original thread or Anthropic's documentation. Check the primary source before adopting specifics — especially anything that sounds like an unreleased feature or model.

## Core idea

The creator of Claude Code no longer uses it the way he did a year ago. The shift: from supervised, local, step-by-step prompting to long-running, cloud-based, goal-level delegation. The closing tip is the thesis — the biggest mistake is still using AI the way you did when you first tried it, even though the models have become much smarter. Every other tip is a consequence of taking that seriously.

## The 12 tips, as presented

1. **Do 95% of work in Projects** (the remaining 5% via Slack tagging, per the slides), rather than juggling terminal tabs. Work lives in persistent project contexts.
2. **Run everything in the cloud**, so long tasks survive local crashes, closed laptops and network drops — Claude can work independently for days or weeks.
3. **Use Auto Mode** so tool calls are approved without the human babysitting each one; unattended runs need unattended approvals, within whatever guardrails Auto Mode applies.
4. **Let Claude verify its own work** — he keeps a dedicated "verify" skill for end-to-end testing, using simulators or Docker, so the agent checks its output instead of declaring victory.
5. **Automate recurring tasks with Routines** — scheduled maintenance such as deleting dead code, fuzzing, fixing flaky tests and updating docs.
6. **Give clear goals and fewer instructions** — prompt like you would brief a coworker: the outcome and constraints, not a micromanaged step list.
7. **Connect Claude to everyday tools** via MCP — GitHub, Datadog, Slack, BigQuery, Google Docs are the examples named — so it works with real data instead of pasted snippets.
8. **Document design and product principles** in the repo as markdown (examples: `docs/PRODUCT.md`, `DESIGN.md`, `SECURITY.md`), so agents read the principles instead of guessing them.
9. **Automate code reviews and approvals** — at Anthropic, review, stewarding and PR approvals are substantially automated.
10. **Set measurable performance goals** — use Claude for optimisation work such as CI time, bundle size and page load, with numbers to hit.
11. **Ask for visual explanations and videos** — generated walkthroughs and interactive artefacts; the video slide demonstrates an animated explanation of his open-source json-schema-to-typescript compiler pipeline.
12. **Ask Claude to do things you think are too difficult** — larger, system-level tasks, on the assumption that capability has outgrown your habits.

## Hook and cover slide

- Authority hook: "The engineer who created Claude Code from scratch just shared his exact 2027 workflow for getting ridiculously good results." Creator-of-the-tool, exact-workflow, next-year framing, and an exaggerated outcome claim, all on slide one.
- The cover image:
  - A conference photo of Cherny at a lectern with a laptop, "Code w/ Claude" signage behind him.
  - A large orange circle with the white Claude starburst logo overlapping the top right.
  - A black lower band with the Evolving AI masthead between rules, the headline in huge white condensed capitals, and "SWIPE FOR MORE" at the bottom.
- Design language: news-magazine cover. Photo plus logo badge plus shouting headline. It is built to stop a feed scroll and to be recognisable as this account's format at a glance.

## Slide-by-slide structure (paraphrased, in order)

Exact slide text was not extracted; this is the stored summary's mapping of slides to tips.

1. Cover: the authority hook above.
2. Tips 1–6 across the next slides: Projects, cloud, Auto Mode, the verify skill, Routines, goal-level prompting.
3. Tips 7–9: MCP tool connections, principles documented in repo markdown, automated review and approvals.
4. Tip 10: measurable optimisation goals.
5. Tip 11 as a video slide: a generated animated explainer as proof of the tip.
6. Tip 12: ask for harder things; stop using AI the old way.
7. Closing slide: promotion for the Evolving AI Insights newsletter.

## On-screen text pattern

- One tip per slide, numbered, so the carousel reads as a checklist worth saving. The caption repeats the full numbered list, which makes the post searchable and gives the save value away up front — the slides sell the detail and the exact prompts.
- Percentages and concrete nouns do the credibility work: 95%, days or weeks, named tools, named files. Vague advice would not travel; specifics do.
- The newsletter promo rides at the end, after the value, converting the save into a subscription funnel.

## Format grammar to recreate

- **Curate a primary source, credit it.** An X thread by a named engineer becomes a 15-slide carousel; the source is credited in the caption. The account's value is selection and packaging, not origination.
- **Authority plus recency plus exactness.** Who he is, that it is new, that it is his exact workflow. Three trust levers in one headline.
- **Numbered list as the spine.** Twelve tips promise completeness and give every swipe a reason; the caption listing all twelve turns the post into a reference people save.
- **One proof slide in another medium.** The video explainer inside the carousel demonstrates tip 11 instead of describing it.
- **Thesis last.** The final tip reframes the previous eleven, so the carousel ends on an idea rather than a feature.
- **Funnel at the end.** Newsletter promo after full value delivery, not before.

## Recreation / implementation brief for Claude

Pierre saved this presumably for the workflow itself — it is directly about how to use Claude. When he asks, Claude can do either or both:

**A. Adopt the workflow.** Audit how Pierre currently uses Claude Code against the twelve tips and close the gaps in order of leverage: move work into Projects; run long tasks in the cloud rather than locally; use Auto Mode where the guardrails allow; write a verify skill that end-to-end tests Claude's own output; schedule Routines for maintenance (dead code, flaky tests, docs); brief with goals and constraints instead of steps; connect everyday tools via MCP; write `PRODUCT.md`/`DESIGN.md`/`SECURITY.md`-style principles into each repo (this pairs with the CLAUDE.md idea for Muse-insta); automate review and approvals where safe; set numeric performance goals; ask for visual explanations of complex systems; and deliberately attempt one task Pierre assumes is too difficult. Verify feature names and availability against Anthropic's current documentation first — the carousel is a summary of a summary.

**B. Recreate the carousel format.** Magazine cover slide: photo, logo badge, masthead, huge condensed headline with authority/recency/exactness, swipe prompt. One numbered tip per slide with concrete numbers and named tools/files, caption repeating the full list, one proof slide in a different medium, thesis tip last, newsletter or follow funnel at the end. Adapt to Pierre's business and his own primary sources; credit sources; do not copy Evolving AI's slides or Cherny's wording.

Placeholders Claude should ask Pierre about if not already known: which project to apply the workflow audit to, which tools he wants connected via MCP, what his product/design/security principles actually are, and whether he wants the workflow adopted, the format recreated, or both.

## Verification limits

- Based on Instagram's stored post data, stored media understanding (slide-level summary), the caption, and the cover image, checked 2026-12-24.
- Not verified: Cherny's original X thread or the exact prompts the caption promises; the existence or naming of features and model versions as presented; exact slide wording or design beyond the cover; the video slide's contents beyond the stored description. Check the primary source before treating any tip as confirmed Anthropic practice.
