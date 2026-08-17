# Gregor Lyttek

I work at the intersection of IT security, local AI, automation, and human decision-making.

My practical path into AI began in the GPT-3.5 era. I used ChatGPT and held long conversations with Pi on WhatsApp. The first retained source is a Pi conversation from May 2023. In March 2024 I started publishing small Python experiments: local-model comparisons, API calls, a terminal chatbot, and an audio-transcription pipeline.

The tools changed quickly. I moved from chat windows to APIs, from isolated scripts to local models and retrieval experiments, then to conversational coding with Claude Code. File-based workers became queues, specialist roles, and multi-agent prototypes. In 2026 I moved the useful parts into a maintained harness and became more interested in evidence, permissions, failure recovery, and the point where a deterministic script is safer than another agent.

That development was uneven. I keep the rough beginnings visible because they explain the controls I care about now.

## The path so far

| Period | What changed | Public record |
|---|---|---|
| **2023** | The retained Pi archive documents sustained AI conversations; I also remember using ChatGPT in the GPT-3.5 era | [The Ferryman Before the System](https://github.com/GLyttek/lyttek-ai-journey/blob/main/docs/prologue_pi_2023.md) |
| **2024** | I began calling hosted APIs, comparing local models, transcribing audio, and testing retrieval | [`myscripts`](https://github.com/GLyttek/myscripts) and [From Conversation to Code](https://github.com/GLyttek/lyttek-ai-journey/blob/main/docs/00_prequel_experiments.md) |
| **2025** | Claude Code reduced the distance between an idea and a testable workflow; scripts became file-based queues and workers | [When Conversation Became Workflow](https://github.com/GLyttek/lyttek-ai-journey/blob/main/docs/01_genesis.md) |
| **Early 2026** | I experimented with model roles, approval folders, custom agent hierarchies, Aletheia, and local deployment | [Multi-Agent Architecture](https://github.com/GLyttek/lyttek-ai-journey/blob/main/docs/04_multi_agent.md) and [Aletheia](https://github.com/GLyttek/lyttek-ai-journey/blob/main/docs/09_aletheia_local_agent.md) |
| **Now** | Hermes Agent is the active harness. Aletheia remains a co-pilot role; my operating rule requires human approval for consequential action | [Current State](https://github.com/GLyttek/lyttek-ai-journey/blob/main/CURRENT_STATE.md) and [Questions That Survived](https://github.com/GLyttek/lyttek-ai-journey/blob/main/docs/15_questions_that_survived.md) |

## Two repositories, two roles

### [`lyttek-ai-journey`](https://github.com/GLyttek/lyttek-ai-journey)

The documented engineering journal: what I tried, what failed, which claims I later corrected, and what remains in use. It includes practical notes on local models, automation, agent controls, Aletheia, and bounded cognition.

### [`myscripts`](https://github.com/GLyttek/myscripts)

The public starting point. It contains code I wrote, adapted, tested, or used while learning how model APIs and local inference behaved. It is a historical workshop rather than a maintained framework. Its rough edges are part of the record.

## What I am working toward

I want AI systems that can help collect and check information, challenge my reasoning, and prepare bounded next steps without hiding who remains responsible for the decision.

The recurring controls are simple to state and harder to implement:

- preserve sources and uncertainty through every transformation;
- separate a model proposal from permission to act;
- verify effects outside the model that requested or performed the action;
- use local processing when the data boundary requires it;
- retain failed experiments and later corrections;
- keep publication, money, rights, risk acceptance, and decisions affecting other people under human control.

This is still practical learning, not a claim that I have built a finished autonomous system.

## Elsewhere

- [Lyttek AI Journey](https://github.com/GLyttek/lyttek-ai-journey)
- [lyttek.org](https://lyttek.org)
