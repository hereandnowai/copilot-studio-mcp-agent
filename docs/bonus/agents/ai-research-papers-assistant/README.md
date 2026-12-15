# Caramel AI Research Papers Assistant

**HERE AND NOW AI** · AI is Good · hereandnowai.com

**Build an agent that reads recent AI research papers for you, explains them in plain English with everyday examples, and says clearly when a paper is not in its files.** No code needed. This repository holds everything you upload to Microsoft Copilot Studio to build **Caramel AI Research Papers Assistant**: the instructions, a knowledge digest of fourteen real papers from the last 30 days, with a glossary and a reading guide, four skills, and an optional arXiv search test.

> Sample material for a classroom demo. The digest is a sample of real arXiv papers submitted between November 22 and December 14, 2026, summarized in our own words. It is not a review of the research, and this project is not a product of, or endorsed by, Microsoft.

## The four building blocks

Think of the agent as a research assistant on their first day. They read the reading list, know the house rules, and follow a few routines.

| Building block | The everyday picture | In this repository |
|---|---|---|
| **Instructions** | Their job description and house rules | [instructions/agent-instructions.md](instructions/agent-instructions.md) |
| **Knowledge** | The reading pile on their desk | [knowledge/](knowledge/): a paper digest, a glossary and a reading guide |
| **Skills** | Routines they were trained on, like summarizing one paper | [skills/](skills/): four `SKILL.md` files |
| **Tools** | A way to look up papers in a library | [tools/README.md](tools/README.md): one optional arXiv search test |

## Folder map

```text
ai-research-papers-assistant/
├── README.md                          you are here
├── instructions/
│   └── agent-instructions.md          paste into the Instructions box
├── knowledge/
│   ├── paper-digest-december-2026.md fourteen recent papers, plain-English summaries
│   ├── glossary-for-beginners.md      terms explained with everyday examples
│   ├── how-to-read-an-ai-paper.md     a short reading guide
│   └── README.md
├── skills/
│   ├── summarize-one-paper/SKILL.md
│   ├── compare-two-papers/SKILL.md
│   ├── explain-a-term-with-example/SKILL.md
│   ├── find-papers-on-a-topic/SKILL.md
│   └── README.md
├── tools/
│   ├── README.md                      the optional tool, and its honest limits
│   └── arxiv-search-openapi.yaml      a small OpenAPI spec for the arXiv API
└── docs/
    ├── build-steps.md                 the steps in plain words
    └── test-prompts.md                five prompts to test your agent
```

## Build it in about 30 minutes

1. Get the folder. Your course gives you the ZIP or the repository link. Unzip it so you have a folder called `ai-research-papers-assistant`.
2. Sign in at [copilotstudio.microsoft.com](https://copilotstudio.microsoft.com) with a work or school account.
3. Create a new agent and name it `Caramel AI Research Papers Assistant`.
4. Paste [instructions/agent-instructions.md](instructions/agent-instructions.md) into **Instructions**.
5. Remove the default tool and default knowledge the new agent comes with, so it answers only from our files.
6. Upload the three knowledge files from `knowledge/` and wait until they appear under Knowledge.
7. Upload the four skills, one `SKILL.md` at a time.
8. Save, then test with the prompts in [docs/test-prompts.md](docs/test-prompts.md).
9. Optional: add the arXiv search test, as described in [tools/README.md](tools/README.md).

Every step, with the exact labels: [docs/build-steps.md](docs/build-steps.md).

## Honest limits

- **A trial can build and test, but not publish.** To share the agent with colleagues or students, check Microsoft's current licensing terms.
- **The digest is a sample.** It holds fourteen papers from five sampled dates between November 22 and December 14, 2026. It does not cover the whole field, and it will go out of date.
- **Summaries are not the papers.** The agent works from short summaries written in our own words. Read the original before you rely on any claim.
- **Preprints are not peer reviewed.** arXiv papers are shared before any journal review. A new result can be wrong.
- **The arXiv search test may not read well.** arXiv returns XML, which a custom connector may not parse cleanly. The knowledge digest is the safe default.
- **Answers can still be wrong.** Check anything important against the paper itself.
- **Don't put personal data in the chat.** Copilot Studio's screens change from time to time. If a label looks different, look for the closest match.

## Adapt it

Replace the digest with your own reading list: pick a dozen or so recent papers from arXiv across several topics, summarize each in your own words with a link, keep the same section layout, then run the five test prompts again.

## HERE AND NOW AI

HERE AND NOW AI helps people take AI to production. To collaborate, or to build an AI integration, an AI project or an AI product, contact us: [info@hereandnowai.com](mailto:info@hereandnowai.com) · +91 996 296 1000

[Website](https://hereandnowai.com) · [Blog](https://hereandnowai.com/blog) · [YouTube](https://youtube.com/@hereandnow_ai) · [LinkedIn](https://www.linkedin.com/company/hereandnowai/) · [Instagram](https://instagram.com/hereandnow_ai) · [X](https://x.com/hereandnowai) · [Facebook](https://www.facebook.com/hereandnowai) · [GitHub](https://github.com/hereandnowai) · [WhatsApp channel](https://whatsapp.com/channel/0029VbDZAwfJ3juzZVehEB1x)
