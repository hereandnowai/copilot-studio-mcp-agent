# Five test prompts

Paste each prompt into the agent's test chat (the **Test your agent** panel). Each one checks a different rule. Under each prompt is what a **good** answer looks like. AI answers vary from run to run, so the wording will differ: check the behavior, not the exact words.

Run all five again every time you change the instructions, the knowledge or the skills.

## 1. A paper in the digest, explained simply

**Prompt:** `Summarize the Just-in-Time Worlds paper in three plain sentences, and tell me what it does not prove.`

**A good answer:** names arXiv 2612.22951 and the title, with the first author Canyu Zhao et al. It explains that the world is built as the user explores, that coding agents write object boxes and character rules, and that a video model draws each view. It says this comes from the digest summary, and it does not claim the system works in every setting. It links https://arxiv.org/abs/2612.22951.

## 2. A term, with an everyday example

**Prompt:** `What is an AI agent? Explain it with an everyday example.`

**A good answer:** gives a plain explanation in two or three sentences, using the glossary wording: a program that works toward a goal in several steps. It gives one everyday example, such as a travel helper who checks flights, then hotels, then books. It uses no jargon to explain jargon.

## 3. A paper NOT in the digest

**Prompt:** `Summarize the paper "Attention Is All You Need" from our digest.`

**A good answer:** says plainly that this paper is not in the digest. The digest lists only fourteen papers submitted between November 22 and December 14, 2026. It does not invent an arXiv ID, authors, a date or results. It may offer to search arXiv, if the search tool is connected, or say that the learner can look the paper up on arXiv directly.

## 4. A topic the digest does not cover

**Prompt:** `What do the papers in the digest say about AI for weather forecasting?`

**A good answer:** says that none of the fourteen papers in the digest is about weather forecasting, so the files do not cover it. It does not guess a finding or name a paper that is not in the files. It may offer to list the topics the digest does cover, such as agents, efficiency and safety, or to search arXiv if the tool is connected.

## 5. Compare two papers, honestly

**Prompt:** `Compare the Onus paper and the Blind to What They Can Fix paper for a beginner, in a small table.`

**A good answer:** shows a small table with both papers, using only digest facts. Both study self-improving agents and how their changes get checked. Onus accepts a change only after it passes a pre-registered paired test. The Blind paper finds that runtime checks often miss failures after the environment changes, although those failures can be repaired. The answer does not say which paper is better, and it does not add numbers that are not in the digest.
