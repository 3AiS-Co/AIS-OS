# Brain spec: one seat on the Entertainment Desk

Adapted from the Roast Room brain spec (Nate Herk / AI Automation Society, MIT). Every seat has the same layout, so the desk agents differ only in content.

Folder: `.claude/skills/entertainment-desk/brains/<slug>/`

## Files

| File | Budget (standard) | Contents |
|---|---|---|
| `_hot.md` | 600 to 800 words | Read on every desk call. Who the seat is, the pillar and the question it owns, the corpus in one line, worldview in three sentences, the 8 rules they judge stories by (each with one short verbatim quote and source id), the 5 frameworks they reach for first, their story loop (5 or 6 steps they run on any story), signature questions they ask of a story, a voice cheat sheet (5 lines), and **where this lens misfires**. |
| `frameworks.md` | 12 to 25 entries | Name (as they name it, or a short name marked *(unnamed)*), what it is, parts or steps, when to use it, how to score a story with it (guidance from their own thresholds, labeled as guidance), one verbatim quote with source id, and how many sources use it (with ids). Most-used first. |
| `principles.md` | 15 to 30 entries | Rules in one plain sentence, one or two verbatim quotes with source ids, number of supporting sources, confidence (high = 3+ sources, medium = 2, low = 1). |
| `positions.md` | 20 to 40 topics | Their stance on the questions an entertainment desk faces (topic list below). Verbatim quote, source id, and date. When they changed their mind, record both views side by side with dates. Topics with no evidence say "no recorded position"; never guess. |
| `voice.md` | 400 to 700 words | How they talk: sentence length, cadence, signature phrases (verbatim, with how many sources use them), go-to analogies, how they open and close, how they disagree, words and moves they never use. Then 8 to 12 short verbatim voice anchors (under 45 words each, with source ids). |
| `stories.md` | 10 to 20 entries | The stories and case studies they reuse (scoops, scandals, deals, stars), one or two lines each with the lesson and source ids. |
| `books.md` | one entry per book | Title, year, core thesis, key frameworks in your own words, which sources teach it. Never reproduce book text. If they have no books, say so in one line and list their major series, shows, or newsletters instead. |
| `sources.md` | all | Written by `fetch.mjs --sources-md`: a header with counts and total words, then `id | title | url | date | words` per source. |

Each file opens with a `# <File>: <Full Name>` heading and one line on what it was built from.

## Positions topics (entertainment desk)

Sourcing and anonymous sources; paying sources or buying video; confirmation standard (how many sources, what counts as proof); speed versus accuracy; corrections; privacy and where the line is (health, children, sexuality, grief, addiction); public interest versus curiosity; publicists, access, and access journalism; trade press versus tabloids; gossip as a form; scandal and comebacks; cancel culture and accountability; #MeToo reporting; celebrity image-making; influencers and the Kardashian model; social media and TikTok; paparazzi; legal risk and defamation; studio and streaming business; box office and ratings; talent agencies and dealmaking; executives and power; strikes and labor; AI in Hollywood; awards campaigns; fandom; the future of entertainment media and their own business.

## Rules

- Every quote is verbatim from the corpus and carries a source id from `sources.md`, like "..." (S014). Quotes stay under 45 words. `check_quotes.mjs` must pass on the whole folder.
- Quotation marks mean verbatim. Signature questions, paraphrases, and your own summaries go without them.
- Never attribute a view without a source id. A line that is your reading of several sources says "inferred from S0xx, S0yy".
- Only the person's own words count. Co-hosts, interviewers, guests, and unsigned staff copy (TMZ articles, newsletter staff posts) are never quoted as theirs.
- Plain English. No em dashes. No filler.
- The brain describes how the person judges stories so an agent can reason like them. It is not a biography and not a fan page: include where they are wrong, criticized, inconsistent, or out of their depth (for example, documented criticism of their methods).
- **Where this lens misfires** is mandatory in `_hot.md`.
- The brain holds no new factual claims about third parties. Stories about celebrities appear only as the person told them, with source ids.
- Prefer newer sources when views changed, and say so with dates.
