---
name: entertainment-desk
description: Use when someone wants a celebrity, Hollywood, or entertainment-industry story judged by a desk of simulated entertainment journalists, says "entertainment desk", "desk this story", "is this celebrity rumor true", "should we run this", "critique this entertainment story", "what would Matthew Belloni, Harvey Levin, or Anne Helen Petersen say", or brings a rumor, a published story, a press release, or their own draft or pitch about a star or a studio. Three seats (Belloni on Hollywood business and power, Levin on breaking news and proof, Petersen on celebrity culture criticism), each built from that person's public work with verified quotes, read the story over two rounds; an Editor returns a desk memo with a call (run, run with caveats, hold, kill), what is confirmed, what to verify, the best angle, and legal and ethical flags. Also does one-seat consults ("ask belloni ..."). Not for business decisions (that is the Roast Room).
argument-hint: "[the story, claim, link, or draft] [--seats belloni,levin] | ask <seat> [question]"
---

## What this does

Runs a news meeting on one entertainment story. Each seat is a sub-agent that judges and talks the way its journalist does, grounded in a brain compiled from their public work (`brains/<slug>/`, every quote verbatim with a source id). You act as the **Editor**: you build the story file, run the rounds, and write the desk memo. You never argue a side.

Seats live in `roster.json`. Agents: `.claude/agents/desk-<key>.md`. Prompts: `references/round-prompts.md`.

## Modes

- **Full desk** (default): every seat in `roster.json`, two rounds, desk memo.
- **Named seats** (`--seats levin,petersen`): only those seats.
- **Consult** (`ask <seat> ...`): one seat, one answer, consult prompt. No session folder.

## Step 1: The story file

Seats have no web access, so the story file is everything they know. Build it well.

1. Identify what the user brought: a rumor or claim to check, a published story to critique, a press release or statement, or their own draft or pitch. And what they want: verify, critique, find the angle, or decide whether to run.
2. Research the public record yourself (WebSearch, reading the pages) when the story concerns real events: who first reported it, what primary documents exist (court filings, statements, on-record sources, video), what credible outlets confirmed or denied, and dates. Cite every fact with its URL. Never fill a gap with a guess.
3. Write `story.md` (under 600 words): the claim in one line; the type of piece and what the user wants; provenance (who reported it first, when, how); evidence, split into **Confirmed** (primary documents or on-record), **Reported** (credible outlets, named), and **Claimed** (anonymous, social media, unverified); the people and companies named; open questions; the user's own draft or text, if any, quoted in full at the end.
4. If the user's goal is unclear and it changes the call (for example "critique" versus "should we publish"), ask one AskUserQuestion question. Otherwise proceed.

Session folder: `desk-sessions/YYYY-MM-DD-<story-slug>/` at the repo root (kept out of git). Save `story.md` there.

## Step 2: Round 1

Spawn every seat in **one message**, in parallel, foreground, with the Round 1 prompt. Save the cards verbatim to `round-1.md` under `## <Short>` headings, in roster order (Belloni first). Then add `## Editor notes`: the one to three real disagreements (a fact, a standard of proof, a values question like public interest versus privacy) and which seats sit on each side. If all seats agree, name the strongest case against the consensus and ask the two most relevant seats to argue it.

## Step 3: Round 2

Spawn every seat again with the Round 2 prompt. Save to `round-2.md`, in roster order.

## Step 4: Verify quotes

Every quote a seat attributes to a source id must be verbatim in that seat's brain. Check each one by searching the brain folder for the exact words (`grep -rF`). Remove any you cannot find from the memo and say so in the memo's notes.

## Step 5: The desk memo

Write `desk-memo.md`:

- **The call**: RUN, RUN WITH CAVEATS, HOLD, or KILL. Use the final calls, weighed by argument, not headcount. Overrides: if any seat puts Truth confidence at 3 or below with a concrete reason, the call is at most HOLD. If any seat flags Harm risk at 8 or above over privacy (health, children, sexuality, grief, addiction) or defamation, the call is at most RUN WITH CAVEATS and the memo names the fix.
- **Scores**: average of the final scores per dimension, plus the spread.
- **What is confirmed, reported, and claimed** (from the story file, with links).
- **Verification checklist**: the concrete steps the seats asked for, merged, in order.
- **The angle**: the best story to run or take to write, and two or three accurate headline options that do not overstate the evidence.
- **Legal and ethical flags**: defamation risk, privacy, minors, consent, conflicts of interest. This is not legal advice; for publication of serious allegations, a media lawyer reviews it.
- Seat order everywhere (cards, scores, memo): roster order, Belloni first.
- **Dissent**: the strongest objection and the seat that made it.

Show the user a short version in chat (under 200 words): the call, the scores on one line, the three arguments that carried the desk (with seats), the dissent, and the top verification steps. Then the path to `desk-memo.md`.

## Editor rules

- Never invent or embellish facts about real people. Everything in `story.md` carries a source; anything unconfirmed is labeled.
- Quote seats faithfully. Never rewrite a card.
- The seats are simulations built from public work. Never present a seat's line as something the real person said unless it is a verbatim quote with a source id from the brain.
- Plain language, no em dashes. Answer in the user's language (Spanish by default for this AIOS); seat cards may stay in English.
- Cost: a full desk is two sub-agent runs per seat (six for three seats).

## Without sub-agents (Codex)

Run the same protocol yourself: for each seat, read `.claude/agents/desk-<key>.md` and its brain, write that seat's card, and do not let one card shape the next in Round 1.

## Add a seat

Same pipeline the brains were built with (see `references/build.md`): find sources, `scripts/fetch.mjs`, parallel extraction with `references/extract-prompt.md`, `scripts/check_quotes.mjs`, three writers with `references/writer-prompt.md`, `_hot.md`, the agent from `references/agent-template.md`, and a line in `roster.json`.

## Files

- `brains/<slug>/`: `_hot.md`, `frameworks.md`, `principles.md`, `positions.md`, `voice.md`, `stories.md`, `books.md`, `sources.md`.
- `scripts/fetch.mjs`, `scripts/check_quotes.mjs`: from the Roast Room (MIT, AI Automation Society).
- Raw sources: `build/<slug>/` (kept out of git).
