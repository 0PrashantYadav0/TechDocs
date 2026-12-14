# LLM Evaluation, Guardrails & Red-Teaming

Getting an LLM demo to work takes an afternoon. Knowing whether it works is harder. The output varies
from run to run, a small prompt edit can change every answer, and anyone who can put text in front of
the model can try to steer it. This module is about shipping such a system with evidence: how to
measure quality, how to tell a real improvement from noise, how to limit the damage when the model is
fooled, and how to attack it yourself before release.

## Contents

| # | Topic | File | Level |
|---|-------|------|-------|
| 0 | The map (this file) | *(here)* | L3 · Intermediate |
| 1 | Evaluation fundamentals: error analysis, datasets, graders, slices, evals in CI | [evaluation-fundamentals.md](./evaluation-fundamentals.md) | L3 · Intermediate |
| 2 | LLM judges & statistics: judge prompts, biases, validation, confidence intervals, paired tests | [llm-judges-and-statistics.md](./llm-judges-and-statistics.md) | L4 · Advanced |
| 3 | Evaluating RAG & agents: traces, faithfulness, abstention, outcome grading, pass^k | [evaluating-rag-and-agents.md](./evaluating-rag-and-agents.md) | L4 · Advanced |
| 4 | Guardrails & prompt injection: threats, least privilege, taint, input and output checks | [guardrails-and-prompt-injection.md](./guardrails-and-prompt-injection.md) | L4 · Advanced |
| 5 | Red-teaming & safe release: harms, attack success rate, shadow and canary, monitoring | [red-teaming-and-safe-release.md](./red-teaming-and-safe-release.md) | L4 · Advanced |

---

## How to read this module

- **Chapter 1** builds an eval from nothing. Read 100 outputs, count the failures, write graders for
  those, and run them on every prompt change.
- **Chapter 2** asks whether to believe the score. It covers checking an LLM judge against people and
  working out whether two points of improvement mean anything.
- **Chapter 3** handles systems with several steps, where the useful question is which step broke.
- **Chapter 4** is the security chapter. It explains why prompt injection has no complete fix and how
  to design permissions so that a fooled model can't do much.
- **Chapter 5** covers attacking your own system, releasing changes gradually, and watching quality
  afterwards. It ends with a launch checklist.

If you're about to give an agent tools that write or send anything, read chapter 4 first.

The Python examples use only the standard library and work with any model provider.

```mermaid
flowchart LR
    F["Fundamentals<br/>(datasets,<br/>graders, CI)"] --> J["Judges & stats<br/>(validation,<br/>intervals)"]
    J --> A["RAG & agents<br/>(traces, outcomes,<br/>consistency)"]
    A --> G["Guardrails<br/>(injection,<br/>permissions)"]
    G --> R["Red team & release<br/>(attacks, canary,<br/>monitoring)"]
    style F fill:#e7f3ff,stroke:#004085
    style J fill:#fff3e0,stroke:#e65100
    style A fill:#d4edda,stroke:#28a745
    style G fill:#f3e7ff,stroke:#6f42c1
    style R fill:#f8d7da,stroke:#dc3545
```

## Related modules

- [ai-ml/generative-ai-in-practice.md](../ai-ml/generative-ai-in-practice.md): prompting, RAG, and
  agents, the systems this module evaluates.
- [ai-ml/mlops.md](../ai-ml/mlops.md): versioning, monitoring, and retraining for models you train.
- [vector-databases/vector-search-in-production.md](../vector-databases/vector-search-in-production.md):
  recall@k, nDCG, and permission-aware retrieval.
- [testing-and-quality/](../testing-and-quality/README.md): the testing pyramid that evals extend.
- [auth/authorization-patterns.md](../auth/authorization-patterns.md): the access control that tools
  have to respect.
- [cicd-and-devops/deployment-strategies.md](../cicd-and-devops/deployment-strategies.md): canary
  releases and rollback.

## The one idea

> **Measure what the model usually does, and limit what it can ever do.** Evals describe typical
> behaviour, and no score rules out the bad case. Anything that must never happen needs to be
> impossible in code, whatever the model decides.

Start with [evaluation-fundamentals.md](./evaluation-fundamentals.md). **Next >**
