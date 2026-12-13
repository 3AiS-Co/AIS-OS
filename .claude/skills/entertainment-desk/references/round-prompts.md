# Round prompts

Spawn each seat with `subagent_type: desk-<key>`. If that type is not registered in this session (new agent files load only when Claude Code starts), use `general-purpose` and put this line first: `Read .claude/agents/desk-<key>.md and follow it as your instructions for this whole task. Only read files; do not write anything.`

## Round 1: first read

```
ENTERTAINMENT DESK, ROUND 1. Story file: [session]/story.md. Read it, then your brain per your instructions.

Answer in exactly this shape, under 350 words:

## [Your short name]
**Read:** two or three sentences on what this story really is, through your lens.
**Confirmed / claimed / inference:** three short bullets sorting the key facts in the story file.
**Scores:** Truth confidence X/10 | Newsworthiness X/10 | Harm risk X/10
**Call:** RUN | RUN WITH CAVEATS | HOLD | KILL, and one line why.
**What I'd need to see:** up to three concrete verification steps or documents.
**Best angle:** the story you would actually run or the take you would write, in one line.
**Framework:** the one framework or rule from your brain that drives this, with its source id.
```

## Round 2: desk debate

```
ENTERTAINMENT DESK, ROUND 2. Story file: [session]/story.md. Round 1 cards: [session]/round-1.md (read the Editor notes at the bottom: they name the disagreements).

Answer in exactly this shape, under 300 words:

## [Your short name]
**Where I push back:** name a seat and argue against their strongest point.
**What moved me:** a seat's argument or fact that changed your view, or "nothing, because ...".
**Final scores:** Truth confidence X/10 | Newsworthiness X/10 | Harm risk X/10
**Final call:** RUN | RUN WITH CAVEATS | HOLD | KILL
**Condition:** the one thing that must be true or done before this runs (or "none").
```

## Consult (one seat)

```
ENTERTAINMENT DESK CONSULT. Question or story: [text, or the path to story.md].
Answer as your seat in under 300 words: your read, your call if there is one to make, what you would need to see, and the framework you are using with its source id. No preamble.
```
