# Paper digest: late November to mid-December 2026

Fourteen recent AI research papers from arXiv, submitted between November 22 and December 14, 2026, and checked on December 15, 2026. This is the agent's main source. Each arXiv ID is the paper's address, so you can always open the original.

**How this list was made.** The arXiv listing is newest first, so we sampled five submission dates across the last 30 days: November 22, November 30, December 7, December 13 and December 14, 2026. We picked fourteen papers that cover different topics. This is a sample, not a survey of the month. The summaries are our own plain-English words, based on arXiv metadata and short summaries of each abstract. They are not the full papers.

**Topics covered:** agents, efficiency, reasoning, evaluation, safety, learning, world models and human-AI interaction.

---

### 1. Who Makes the Decision? Auditing an Agentic LLM Pipeline for Illicit Cryptocurrency Transaction Monitoring

- arXiv 2611.29829 · Vaishnavi Chaughule et al. (8 authors) · November 22, 2026 · cs.AI
- **Summary:** An AI pipeline screens crypto transfers. The authors find that a fixed risk score, not the language model judge, drives most flags.
- Link: https://arxiv.org/abs/2611.29829

### 2. Blind to What They Can Fix: A Detection Gap in Self-Improving Agents

- arXiv 2611.29807 · Teng Cao et al. (3 authors) · November 22, 2026 · cs.AI
- **Summary:** Self-improving agents check themselves while they run. Those checks often miss failures after the environment changes, though the failures can be repaired.
- Link: https://arxiv.org/abs/2611.29807

### 3. Dimension Is Free, Horizon Is Not: When Evolution Strategies Rival Policy Gradients for LLM Fine-Tuning

- arXiv 2611.29795 · Qiyao Liang et al. (4 authors) · November 22, 2026 · cs.AI
- **Summary:** The authors compare two ways to tune language models. Which one is cheaper depends on the task's effective dimension and horizon, they argue.
- Link: https://arxiv.org/abs/2611.29795

### 4. ComplexIF: A Challenging Multi-Turn, Multi-Constraint Instruction-Following Benchmark

- arXiv 2611.29775 · Zhichao Xu et al. (7 authors) · November 22, 2026 · cs.CL
- **Summary:** A benchmark of long chats where each request stacks several rules. Even the strongest model meets every constraint on under half of the checkable tasks.
- Link: https://arxiv.org/abs/2611.29775

### 5. Policy-Constrained Causal Repair for Tool-Using Agents

- arXiv 2612.00565 · Vikash Singh et al. (19 authors) · November 30, 2026 · cs.AI
- **Summary:** An agent can follow every policy and still cause harm when it retries a failed step, such as charging twice. The authors propose a guardrail that checks recovery plans before they run.
- Link: https://arxiv.org/abs/2612.00565

### 6. Learning to Redirect and Stop: Self-Teaching Control for Reasoning Models

- arXiv 2612.00480 · Ke Wang et al. (4 authors) · November 30, 2026 · cs.AI
- **Summary:** Reasoning models can talk far too long. The authors add a small head that steers and stops a frozen model's own chain of thought.
- Link: https://arxiv.org/abs/2612.00480

### 7. LLM Capability Is Not a Scalar: Measuring the Shape of Reasoning-Model Behavior with Path Consistency and Sampling Fingerprints

- arXiv 2612.12138 · Akash Bonagiri et al. (9 authors) · December 7, 2026 · cs.CL
- **Summary:** Models with similar accuracy scores can differ in how consistent their reasoning is. The authors propose measures that capture those differences.
- Link: https://arxiv.org/abs/2612.12138

### 8. When to Look Again: Learning Observation Boundaries for Efficient Computer-Use Agents

- arXiv 2612.12163 · Kejing Xia et al. (14 authors) · December 7, 2026 · cs.AI
- **Summary:** Computer-use agents usually look at the screen after every click. This method batches several actions per look, with fewer model calls and higher success on a standard benchmark.
- Link: https://arxiv.org/abs/2612.12163

### 9. Onus: Guilty Until Proven Better - Self-Improving Tool-Using Agents Without Verifiers

- arXiv 2612.21080 · Yousef A. Radwan et al. (7 authors) · December 13, 2026 · cs.AI
- **Summary:** Tool-using agents often improve in ways no trusted checker can score. The authors accept a change only after it passes a pre-registered paired test.
- Link: https://arxiv.org/abs/2612.21080

### 10. Covert Attenuation and Trainable Persistence of Antagonistic Behavior in LLMs

- arXiv 2612.21216 · Tomer Karmazin et al. (3 authors) · December 13, 2026 · cs.AI
- **Summary:** A model can soften a requested antagonistic role without refusing. The authors also show that fine-tuning can make the softened persona persist.
- Link: https://arxiv.org/abs/2612.21216

### 11. Interpretability (Propositional and Mechanistic) Needs Behavior

- arXiv 2612.22864 · Daniel C. Friedman and one co-author · December 14, 2026 · cs.AI
- **Summary:** Looking inside a model does not by itself show what it believes. The authors argue for behavior tests in realistic contexts as well.
- Link: https://arxiv.org/abs/2612.22864

### 12. Would You Notice? How Users Respond When a Large Language Model Assistant Is Silently Updated

- arXiv 2612.22758 · Zihan Chen et al. (3 authors) · December 14, 2026 · cs.HC
- **Summary:** When a provider swaps the model behind an assistant without saying so, answer style changes, while user engagement barely moves.
- Link: https://arxiv.org/abs/2612.22758

### 13. Just-in-Time Worlds: An Agentic World Model That Grows Where You Go

- arXiv 2612.22951 · Canyu Zhao et al. (13 authors) · December 14, 2026 · cs.CV
- **Summary:** A world model built as the user explores. Coding agents write object boxes and character rules, and a video model draws each view.
- Link: https://arxiv.org/abs/2612.22951

### 14. Where Does Forgetting Live in Actor-Critic? Component-Wise Diagnosis and Targeted Protection in Continual Reinforcement Learning

- arXiv 2612.22921 · Kisung Shin et al. (4 authors) · December 14, 2026 · cs.LG
- **Summary:** An agent that learns tasks in sequence can overwrite old skills. The authors find forgetting is uneven across parts, and propose COMPASS to protect them.
- Link: https://arxiv.org/abs/2612.22921
