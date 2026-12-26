# Instagram carousel analysis — Dha5JJeoOyv

Prepared by Muse for Pierre on 2026-12-26, for later use in Claude via GitHub.
This is a summary and edit breakdown, not a copy of the original media. Pierre asked for all pages, so every slide is covered below in order; wording is paraphrased, with only short phrases quoted.

## Source

- Post: https://www.instagram.com/p/Dha5JJeoOyv/ (Pierre's link pointed at slide 8, the combined template)
- Creator: Claude by Anthropic (@claudeai), the official account — about 3.1M followers at checking
- Posted: 2026-12-26 09:30 (as returned by Instagram; timezone not stated in that field)
- Format: carousel, 8 slides — one opening video slide, then seven image slides. Filed alongside the reels in this library.
- Caption idea, in brief: if there is a big project you have been meaning to start, Alex Albert from Anthropic has tips from his time building with Claude Opus 5.6; projects like these take a while, and he often lets his run overnight.
- Engagement at time of checking (context only, will change): about 10.9k likes, 62 comments.

Attribution note: unlike most items in this library, this is a primary source — Anthropic's own account publishing its own researcher's advice. The model name in the caption (Opus 5.6) is Anthropic's own claim here, which also corroborates that the model named in the @aidendjohnston reel exists, though not his token or promotion figures.

## Core idea

For bigger projects, prompt Claude like a collaborator you trust with time: state the outcome, set a demanding bar, give it a way to verify, and make it review its own work repeatedly before delivering — including telling you what it could not check. The cover quote, from Alex Albert, research at Anthropic: give Claude time, and have it keep looking at its own work.

## All eight pages, in order

### Slide 1 — Cover (video)

- Large white serif title over nature imagery: a misty pine forest canopy, zooming through trees and ferns toward cell-like textures and abstract light. Title, in short: how to prompt Claude for bigger projects.
- A cream quote card near the bottom carries Alex Albert's portrait and the core advice — give Claude time and have it keep reviewing its own work — with an arrow inviting the swipe. A small "for illustrative purposes only" label sits beneath.
- No speech; the title and quote stay constant while the background slowly zooms. The metaphor is scale: a forest seen from above, then the detail inside it — a big project and the work within.

### Slide 2 — Tip 1: state the outcome, not the method

- Claude works best with a clear destination and freedom to choose the route. Prescribing every step can make it follow your route even when a better one exists.
- Example prompt, in substance: I want a first draft of a business plan for a bakery opening next spring — decide how to approach it, and flag anything you need from me.

### Slide 3 — Tip 2: set a high quality bar

- Claude calibrates to the standard implied by the prompt; asking for something merely "good" may get only adequate work. Name a demanding benchmark instead.
- Example prompt, in substance: make this strong enough to present to the board of a Fortune 500 company; if any part falls short, say which part and why.

### Slide 4 — Tip 3: give Claude a way to check its own work

- Without a checking method, Claude may guess whether it succeeded. A concrete test lets it verify and correct itself.
- Example prompt, in substance: before finishing, test the code against the provided data, fix any failures, and only then show the final version.

### Slide 5 — Tip 4: ask Claude to look again before delivering

- A first attempt is rarely the best. Explicitly requesting a second look prompts Claude to find and fix weak spots instead of simply handing over the draft.
- Example prompt, in substance: when you think you are done, review the whole thing once more, improve anything weak, then present the revised version.

### Slide 6 — Tip 5: ask for another full pass, not small tweaks

- Incremental edits can leave structural problems untouched. A fresh complete pass lets Claude reconsider the whole piece.
- Example prompt, in substance: do another complete pass from start to finish, as if rewriting it — keep what works, redo what does not.

### Slide 7 — Tip 6: ask Claude to report what it could not check

- Claude may silently skip verification it cannot perform. Asking it to disclose unchecked areas tells you where to focus your own review.
- Example prompt, in substance: at the end, list anything you were unable to verify and anything you are unsure about, so I know what to check myself.

### Slide 8 — All six tips combined into one reusable prompt

- The slide Pierre linked to. A short intro says to put your own idea at the top and adjust the bracketed details to fit your project, above a large template box with numbered lines.
- The template's structure, paraphrased: an opening placeholder for your idea or project, then (1) state the outcome and let Claude choose the approach, flagging anything it needs; (2) set a demanding quality benchmark — the example uses a board-level standard — and ask it to identify anything below that bar; (3) give it a concrete way to test the work and fix failures before finishing; (4) when it thinks it is done, review the whole thing again and improve weak parts; (5) then do another full pass rather than minor edits; (6) at the end, list anything it could not verify or is unsure about.

## Design and format grammar

- **Template consistency.** Slides 2–7 share one layout: cream background, small orange tip label, dark serif heading, short body text, then a pale example-prompt box with an orange left border. The repetition makes each tip feel like a card in a set and the swipe predictable.
- **One tip, one example.** Every tip is immediately cashed out as a copyable prompt. The reader never has to translate advice into wording themselves.
- **The payoff slide.** Slide 8 combines everything into a single template with placeholders — the save-worthy artefact, and the reason to swipe to the end. Pierre linking directly to slide 8 suggests it worked as intended.
- **Calm authority.** Serif type, cream and orange, forest imagery, a named researcher with a portrait. No hype numbers, no comment-keyword funnel — the opposite pole from the creator reels in this library, and a useful reference for how the source itself presents.
- **Overnight framing.** The caption's aside that Albert lets projects run overnight reframes waiting as a feature: big work takes time, and the prompt should budget for it.

## How this connects to the rest of the library

- Tip 3 (a way to check its own work) and tip 4 (look again) are the same discipline as the "verify" skill in Boris Cherny's tips (`DhU86UrDHoe-evolving-ai`) and the benchmark-every-change rule in the optimisation reel (`DhXoWX1zO_m-aidendjohnston`) — now stated by Anthropic itself.
- Tip 1 (outcome, not method) matches Cherny's clear-goals-fewer-instructions tip.
- Tip 6 (report what you could not check) is the prompting equivalent of the verification-limits section in every analysis in this repo.

## Recreation / implementation brief for Claude

**A. Use the method.** When Pierre brings a big project, Claude should work this way by default: confirm the outcome and choose the approach itself, flagging what it needs from Pierre; agree a demanding quality bar and name anything below it; set up a concrete check (tests, benchmarks, source verification) before starting; review the whole result once before delivering; do a full second pass rather than tweaking; and finish by listing anything unverified or uncertain. For long work, propose letting it run and reporting back, rather than rushing a first draft.

**B. Recreate the format.** Cover slide with a calm metaphor image, serif title, named-expert quote card and swipe arrow; one tip per slide in a fixed template with an example-prompt box; final slide combining everything into one placeholder template. Adapt to Pierre's business and expertise rather than copying Anthropic's branding or wording.

Placeholders Claude should ask Pierre about if not already known: the big project he has been meaning to start, what quality bar it should meet, and what concrete check would prove it works.

## Verification limits

- Based on Instagram's stored post data and caption, the cover thumbnail, and a visual read of all eight slides in the browser on 2026-12-26.
- Slide wording is paraphrased rather than transcribed in full; check the source post for exact phrasing before quoting it.
- Instagram's stored media summary described the tips differently in places; the slide-by-slide account above follows the visual read of the actual slides, which is the more direct evidence.
