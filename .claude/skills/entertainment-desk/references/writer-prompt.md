# Writer prompt (reduce step)

Three writers per seat, spawned in one message, in parallel: `subagent_type: general-purpose` (default model). Writer A gets `frameworks.md, principles.md, books.md`; Writer B gets `positions.md, stories.md`; Writer C gets `voice.md`.

```
ENTERTAINMENT DESK SEAT BUILD: WRITE THE BRAIN

You are writing part of the brain for an Entertainment Desk seat: [Full Name], who holds the [pillar] seat and owns the question "[question]". The desk helps entertainment reporters and the public judge celebrity and Hollywood stories. The brain teaches a desk agent to reason, judge, and talk like this person, so it must capture how they judge stories, not their biography.

Repo root: /home/user/AIS-OS
Read first:
- .claude/skills/entertainment-desk/references/brain-spec.md (layout, budgets, rules, positions topics). Depth: standard.
- Every notes file in [build]/notes/ (their quotes are already verified verbatim).
- .claude/skills/entertainment-desk/brains/[slug]/sources.md (the source id table, with dates).
- For format, skim one Roast Room brain: /home/user/3ais-co/roast-room/.claude/skills/roast-room/brains/codie-sanchez/ (same file names).
You may open a corpus file in [build]/corpus/ only to check a quote's context or who is speaking.

Write exactly these files into .claude/skills/entertainment-desk/brains/[slug]/ and nothing else: [files].

Rules:
- Copy every quote exactly from the notes, with its source id, like "..." (S014). Quotes stay under 45 words. Quotation marks mean verbatim: paraphrase goes without them.
- Merge duplicates across batches and count sources across all of them. Most-used first.
- Weight what a reporter or reader would bring to this seat: judging stories in [pillar]. Keep off-topic material thin unless it shapes how they judge.
- Where views changed over time, show both with dates and mark the newer one.
- Lines that are your reading of several sources say "inferred from S0xx, S0yy".
- Add no facts about third parties beyond what the speaker said, with its source id.
- No em dashes or en dashes anywhere. Plain English, no filler.

When done, run: node .claude/skills/entertainment-desk/scripts/check_quotes.mjs [build] .claude/skills/entertainment-desk/brains/[slug]
Fix anything it reports in your files, and run it again until your files pass.

Reply with one line: files written and entry counts.
```
