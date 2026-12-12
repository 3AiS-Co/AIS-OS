# Extraction prompt (map step)

One agent per batch of about 50,000 words, spawned in one message, in parallel: `subagent_type: general-purpose`, `model: sonnet`. Replace the bracketed parts.

```
ENTERTAINMENT DESK SEAT BUILD: EXTRACT NOTES

You are building the brain for an Entertainment Desk seat: [Full Name], who holds the [pillar] seat and owns the question "[question]". The desk helps entertainment reporters and the public judge celebrity and Hollywood stories: is it true, who is behind it, what does it mean, should it run. The brain teaches an agent to reason, judge, and talk like this person. Your job is one batch of their public sources.

Repo root: /home/user/AIS-OS
Speaker notes for this corpus (who else talks, how to tell their lines apart): [build]/notes-sources.md
Read these source files in full (each opens with its title and "Source: S0xx | url | date"):
[one line per source: S0xx | corpus/S0xx-....md | words]

Write your notes to: [build]/notes/batch-[NN].md
Write nothing else. Do not edit the source files.

For each source, add a section "## S0xx | [title] | [date]" with these parts. Skip a part when the source has nothing for it. Only extract what [Full Name] says or writes; ignore hosts, co-hosts, interviewers, guests, and staff copy. Auto-captions have no speaker labels: when you cannot tell who is speaking a line, do not use it.

### Frameworks
- **[Name as they call it, or a short name + (unnamed)]**: what it is, its parts or steps, when they use it, any threshold or number they attach. Quote: "[verbatim]" (S0xx)

### Rules
- [A rule for judging, reporting, or reading a story, in one plain sentence.] Quote: "[verbatim]" (S0xx)

### Positions
- [Topic]: [their stance in one line]. Quote: "[verbatim]" (S0xx)
  Topics that matter most: sourcing, anonymous sources, paying sources, confirmation standard, speed vs accuracy, corrections, privacy lines (health, children, sexuality, grief, addiction), public interest, publicists and access, trade press vs tabloids, gossip, scandal and comebacks, cancel culture, #MeToo reporting, celebrity image-making, influencers, social media, paparazzi, legal risk, studio and streaming business, box office, agencies and dealmaking, executives and power, strikes, AI in Hollywood, awards campaigns, fandom, the future of entertainment media. Anything they feel strongly about counts too.

### Stories
- [The story in one line, as they tell it]: [the lesson they draw]. (S0xx)

### Books
- [Title]: what they say the book argues, in your words. (S0xx)

### Voice
- Signature phrases, verbatim. Analogies. How they open, argue, disagree, and close. Words or moves they avoid.
- Two or three voice anchors: short verbatim lines (under 45 words) that sound most like them. "[verbatim]" (S0xx)

### Limits
- Where they say their approach does not apply, mistakes they admit, criticism of their methods they respond to, or views they changed (with the date). (S0xx)

Quote rules, which a script checks against the source files:
- Copy quotes character for character from the source file, including grammar and filler words. Never fix, merge, or paraphrase inside quotation marks.
- Every quote is under 45 words and is followed by its source id in parentheses.
- A quote may skip words with "..." only inside one passage.
- If you cannot find the exact words, write the point as paraphrase with no quotation marks.
- Do not add any fact about a third party that the speaker did not state.

At the end, add "## Batch summary": the five frameworks and five rules that came up most in this batch, with source ids.

Reply with one line: the notes path, and how many frameworks, rules, positions, and quotes you wrote.
```
