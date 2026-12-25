# Instagram reel analysis — DhXoWX1zO_m

Prepared by Muse for Pierre on 2026-12-26, for later use in Claude via GitHub.
This is a summary and edit breakdown, not a copy of the original media.

## Source

- Reel: https://www.instagram.com/reel/DhXoWX1zO_m/
- Creator: Aiden Johnston (@aidendjohnston), Dallas, computer science student, "posting every day until we make it" per his bio
- Posted: 2026-12-25 03:07 (as returned by Instagram; timezone not stated in that field)
- Duration: about 115 seconds
- Format: talking-head presenter in his room, holding a small microphone, with screen-recorded proof artefacts (usage dashboards, flame graph, PRs, benchmark tables) cut in; part of a daily posting series — this is "day 151"
- Caption: just "day 151"
- Engagement at time of checking (context only, will change): about 621k plays, 26.7k likes, 200 comments — by far the most-viewed item in this library so far.

Claims note: nearly every number in this reel is the creator's own claim — token volumes, plan counts, model release dates, a holiday double-usage promotion, speedup figures, PR counts. Screenshots are shown, but none of it was independently verified here, and some claims (a model called Opus 5.6, nine plans, 30 billion tokens in a day) should be checked against Anthropic's own sources before being repeated. The method, however, does not depend on the numbers being exact.

## Core idea

Micro-optimisations used to be skipped because they were not worth human hours — there was always a bigger bug. When tokens are cheap and agents run in parallel, that trade-off inverts: you can optimise everything you used to ignore, all at once, and let agents do the tedious part. His team allegedly used a holiday usage promotion to burn enormous token volume on performance work and made their whole system roughly 20x faster in a day.

## The method, as presented

1. **Profile before prompting.** Use a flame graph — a chart showing where every second and gigabyte actually goes. Wide flat top means bottleneck; layers are the call stack; width is time or memory consumed. This turns "make my code faster" into a ranked checklist of worst bottlenecks.
2. **Rank the bottlenecks.** His list: a leak-check (96 seconds), CI checks (34 minutes), disk writes (221 GB per day). That ranked list is the to-do list.
3. **Fan out sub-agents in parallel.** Hand each bottleneck to separate agents simultaneously, instead of one engineer working down the list. Parallelism is the whole point — the before-AI engineer fixes one thing while the P0 bug, CI and RAM wait.
4. **Use the "cracked friend" prompt.** Borrowed from Shopify CEO Tobi Lütke, paraphrased: a really good engineering friend looked at this and said there is a 10x improvement in here, but I cannot find it — can you help? The framing tells the model a large win exists and to keep digging rather than settle for a small one.
5. **Benchmark every change, before and after.** Each optimisation is measured, with runs repeated (his leak-check table shows three runs each, medians compared), and shipped as PRs — 130 micro-optimisation PRs in 24 hours, by his count.

## Results claimed

- Python leak-check: 96s → 4.6s (about 21x), via parallelism up to 4 processes.
- CI checks: 34 minutes → 1 minute 16 seconds for documentation-only changes (about 27x), by checking a PR only for what it can break; a one-Rust-file PR took 7m 15s, Rust plus a formal model 12m 4s.
- Runner disk writes: 221 GB/day → 27 GB/day across 313 jobs (about 8x), by keeping Node versions once per machine instead of per job.
- Agent browser data transfer: 81 MB → 0.8 MB per scroll (about 101x) by compressing the picture; page open 21s → 2.8s on a slow link.
- Stacked across hundreds of runs, he claims this saves nearly a week of compute every day.

The pattern in the wins matters more than the multipliers: selective CI, caching shared artefacts instead of copying per job, compressing what crosses the wire, parallelising a check. Boring, structural fixes that nobody had time for.

## Hook and opening frame

- Hook line: in the past 24 hours, he and his roommate burned 30 billion tokens — and still have usage left on seven of nine plans. An absurd number plus a mystery (what were they doing with them?) in the first seconds.
- The thumbnail/cover frame:
  - The presenter standing in his room in a black t-shirt, holding a small microphone, curtains and a large flag-and-anime-poster tapestry behind him.
  - Huge white outlined text across the lower half: "Day 151" over "100x Optimizations".
- Design language: deliberately unpolished. A bedroom, a handheld mic, giant meme-style text. The production value is the numbers and screenshots, not the set — which is itself the credibility signal for this audience: a real builder, not a course seller.

## Beat sheet (paraphrased, in order)

Exact cut timestamps were not verified frame-by-frame; treat this as the spoken/visual order, not a timecode log.

1. **Hook** — 30 billion tokens in 24 hours, seven of nine plans still have usage; the whole system is now 20x faster.
2. **The opportunity** — A new model dropped four days ago and usage was doubled until 3 January for the holidays, because nobody is burning tokens while engineers celebrate Christmas. (His framing; unverified.)
3. **The inversion** — Engineers before AI avoided micro-optimisations; now tokens are cheap and agents parallel, so optimise everything you used to ignore.
4. **The guide** — More professional than prompting "make my code faster": flame graphs show where time and memory go.
5. **The checklist** — Ranked bottlenecks: leak-check, CI checks, disk writes.
6. **The fan-out and the prompt** — Hand the list to sub-agents; steal Tobi Lütke's cracked-friend prompt; benchmark every change before and after.
7. **The receipts** — 130 PRs in 24 hours; the four headline speedups with before/after tables and PR screenshots; nearly a week of compute saved daily.
8. **Close** — Buy a vibe coder a Claude plan for Christmas; double usage until 3 January; day 151 of posting every day, follow along.

## On-screen text pattern

- Big outlined captions and labels in the meme-text style, matching the cover.
- Proof artefacts do the heavy lifting: token-usage dashboards, the promotion terms, a flame-graph explainer diagram, ranked bottleneck lists, benchmark tables with individual runs and medians, and actual PR pages with before/after tables.
- A final scoreboard card lists all four speedups with multipliers — the screenshot viewers will save and share.

## Edit grammar to recreate

- **Absurd number plus open loop.** The hook is a quantity nobody can ignore, immediately followed by the question it raises. The answer is withheld until the receipts section.
- **Daily-series framing.** "Day 151" in the cover, caption and close turns one reel into an episode; the streak itself is proof of seriousness and a reason to follow.
- **Bedroom authenticity.** No studio, no suit, a tapestry on the wall. For a builder audience, low production value reads as honesty, and it makes the technical screenshots carry the authority.
- **Teach the professional method, not the lazy prompt.** Contrasting "make my code faster" with flame graphs and ranked bottlenecks flatters the viewer's intelligence and makes the guide feel like insider practice.
- **Borrowed prompt with attribution.** Naming Tobi Lütke and showing his post gives the prompt provenance and a story, instead of presenting it as the creator's invention.
- **Receipts with methodology.** Benchmark tables show individual runs and medians, PRs show real diffs and job counts. Showing how a number was measured is what separates this from hype, even if the numbers themselves are unverified here.
- **Scoreboard ending.** Four lines, four multipliers. The whole reel compresses into one shareable card.
- **Timely CTA.** The Christmas-gift angle and the promotion deadline give the close urgency that a generic follow request would not.

## Recreation / implementation brief for Claude

Pierre saved this presumably for the optimisation method — it pairs with tip 10 (measurable performance goals) in the Boris Cherny carousel already in this library. When he asks, Claude can do either or both:

**A. Run the optimisation sweep.** On Pierre's project: profile first (flame graph or equivalent) to rank bottlenecks by time, memory, disk and data transfer; write the ranked list down; fan out sub-agents per bottleneck in parallel; use the cracked-friend framing to push for order-of-magnitude wins; benchmark every change before and after with repeated runs and medians; ship each as its own PR. Start with the boring structural wins this reel demonstrates: selective CI that only checks what a PR can break, shared caches instead of per-job copies, compressing what crosses the network, parallelising slow checks. Verify any model, plan or promotion claims against Anthropic's own sources before relying on them, and set a token budget up front rather than burning for its own sake.

**B. Recreate the reel format.** Bedroom talking-head, handheld mic, giant outlined cover text with series day count and outcome claim, absurd-number hook with an open loop, the inversion explained, professional method taught, borrowed prompt attributed, receipts with benchmark methodology, scoreboard card, timely CTA. Adapt to Pierre's business and his real numbers; do not copy the creator's claims or set.

Placeholders Claude should ask Pierre about if not already known: which system to optimise, what its current pain metrics are (CI time, load time, costs), what token/compute budget he is willing to spend, and whether he wants the sweep run, the format recreated, or both.

## Verification limits

- Based on Instagram's stored post data, stored media understanding (summary, detected on-screen text, speech summary), the caption, and the reel thumbnail, checked 2026-12-26.
- Not verified: the existence or naming of the model and plans mentioned, the holiday promotion, token volumes, PR counts, or any speedup figure; the exact wording of the borrowed prompt beyond the on-screen version; frame-by-frame cut points. Check Anthropic's own sources and the creator's linked repos before treating any number as confirmed.
