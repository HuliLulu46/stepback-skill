# zoom-out

An agent skill for stepping back. It makes the agent climb the ladder of abstraction until going one level higher stops changing the answer, and holds the analysis to a few standards of evidence on the way up.

It is domain-neutral: it works on a product decision, a social phenomenon, or a bug that will not stay fixed.

## What it asks of the agent

The whole skill is [one short file](skills/zoom-out/SKILL.md). It asks the agent to:

- place the thing under analysis into each larger whole in turn, and stop where a higher level no longer changes the answer;
- answer the original question in the first sentence;
- verify external facts, or mark them as assumptions;
- separate consequences from causes, and read what really matters from the trade-offs actually made;
- keep competing explanations side by side, with an observation that would tell them apart;
- check the premises the conclusion rests on;
- use theories from philosophy and neighboring disciplines as hypotheses to test.

## What to expect

Compared with asking the same model the same question without the skill, expect the same headline conclusion with better support: evidence drawn from costly choices rather than hearsay, alternative explanations named, unverified claims flagged. Expect answers roughly half as long again, and denser. For a quick, readable take, ask without it.

Status: lightly tested. The comparison above comes from a handful of runs on a single question, using earlier revisions of the Chinese original. The English text is a translation and has not been tested separately.

## When to use it

- Why is this the way it is? ("Why did this platform design its feed this way?", "Why are fewer people upgrading their phones?")
- Am I asking the right question? ("I keep trying to speed up delivery. Is that the real problem?")
- The same obstacle keeps coming back after local fixes.
- Does this claim hold up?

## When not to

- Fact lookups, how-to questions, and tasks that only need doing.
- A bug with a clear error and a repro: debug it instead.
- Work that needs to go deeper, not higher: proofs, line-by-line review.
- Brainstorming, naming, and other divergent work.
- Small reversible choices, live incidents, and someone who needs to be heard rather than analyzed.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add HuliLulu46/zoom-out-skill
```

Or copy `skills/zoom-out` into your agent's skills directory, for example `~/.claude/skills/`.

Then type `/zoom-out`, or just say "zoom out". The agent can also reach for it on its own when a fix keeps failing.

## 中文版

`skills/zoom-out/SKILL.zh-CN.md` 是中文原文。用中文提问时，可以用它替换 `SKILL.md`。

## Acknowledgments

The name comes from the code-focused `zoom-out` in [mattpocock/skills](https://github.com/mattpocock/skills). The wording follows that repository's `writing-for-agents` guidance.

## License

[MIT](LICENSE)
