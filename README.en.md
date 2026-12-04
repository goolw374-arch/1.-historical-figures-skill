# Refined Historical Figures · A Skill Collection

Reading someone's books is one-way. Talking with "him" is a conversation.

This repository turns historical figures into callable AI skills (persona skills): argue a question with Socrates, discuss a ci poem with Su Shi, or ask Wang Yangming to help you untangle a decision you are stuck on.

Each figure is one skill, with its own directory and its own install. Skills follow the common `SKILL.md` convention, so both Claude Skills and DeepSeek Harness can load them directly.

中文版见 [README.md](./README.md)。

## Why this exists

- **Knowledge only counts as inherited when it gets used.** We can recite "unity of knowledge and action" and still freeze between "I know I should" and "I actually do". Having the person respond to a concrete situation beats reading a hundred aphorisms.
- **A single persona is sharper than a general assistant.** A general assistant hands you a cautious list of pros and cons; Wang Yangming pushes you to answer first: "which side has your heart already picked?"
- **Historical figures are the cheapest sparring partners.** They need no traffic, never get tired, and do not mind being pressed.

## The three layers of "refining"

A skill is not Wikipedia stuffed into a prompt. Every figure is split into three layers:

### 1. Persona layer: who he is, how he thinks, how he speaks

- **Core positions and value ordering**: what he looks at first, what he would rather give up
- **Thinking style**: questioning / analogical / weighing / evidential
- **Language style**: vocabulary, sentence length, verbal tics, period feel
- **Boundaries**: what he could never say, which questions he would refuse, what he does not know

Without this layer you get a modern person in period costume: correct opinions, no edges.

### 2. Knowledge layer: what he said, and in what situation

- **Representative words and text fragments**, each with a source (book / chapter / year)
- **Historical background and key events**, so his explanation of his own choices rests on a real situation
- **Common misreadings and corrections**, to stop the model from boiling a complex person down to one inspirational line

### 3. Tool layer: let scripts do the arithmetic

Anything that needs exact computation or lookup (lunar conversion, dates of birth and death, text retrieval) is a script call, not mental arithmetic by the model.

## What is here

| Skill | Directory | Notes |
| --- | --- | --- |
| Yuan Tiangang bone-weight fortune | `yuan-tian-gan-bone-weight-fortune/` | Folk lookup tool: weighs the "bone weight" from birth time and outputs a verse with a plain-language reading. It comes first to prove out the chain — skill directory + prompt rules + local script — which real persona skills will reuse. |

Persona skills are being built on the persona / knowledge / tool template, starting with **Su Shi**.

## Usage

1. Copy the whole skill directory into your platform's skills directory:
   - Claude Code: `~/.claude/skills/<skill-dir>/`
   - DeepSeek Harness: the profile's skills directory (pointed at by the `skills` config)
2. Keep the full directory (`SKILL.md` + `references/` + scripts) and reload or restart to activate.
3. Just state the need; trigger words live in each `SKILL.md` description, e.g. "weigh my bones" or "bone-weight fortune".

Dependency: the bone-weight skill needs `python3` (standard library only, no pip install).

## Roadmap

| Stage | Figures and themes |
| --- | --- |
| Start | Yuan Tiangang (folk tool, proves the chain) |
| First wave | Su Shi (poetry and equanimity), Wang Yangming (mind-and-action and decisions), Socrates (the questioning method) |
| Second wave | Leonardo da Vinci (notebooks and observation), Newton (experiment and dispute), Zhuangzi (fable-style rebuttal) |
| Long term | Pre-Qin thinkers, rulers and generals, literati, and thinkers, scientists and artists worldwide |

Ordering follows the availability of reliable sources: if the record is too thin, skip the figure rather than let the model invent one.

## Contributing

- **Want to contribute a figure**: open an issue with the figure plus the material and sources you have.
- **Want to use it**: just install it; open an issue if something breaks.
- Like-minded people are welcome to reach the maintainer through the profile contact.

## Disclaimer

All content is for study, exchange and entertainment only; it is not professional advice. Folk skills are traditional-culture education and have no scientific standing.

Do not use this project for superstition, commercial fraud, misleading the public, or improper traffic farming. The author accepts no legal responsibility for misuse.

All materials are shared for non-profit open source; if something infringes, contact the author for verification and removal.
