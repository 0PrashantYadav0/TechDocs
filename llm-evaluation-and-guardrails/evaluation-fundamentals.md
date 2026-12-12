# Evaluation Fundamentals: Knowing Whether a Prompt Change Helped

[< Back to index](./README.md) | [Next: LLM Judges & Statistics >](./llm-judges-and-statistics.md)

---

Someone edits the system prompt to fix a complaint about long answers. The answers get shorter,
the ticket closes, and a week later support notices that the bot stopped mentioning the refund
deadline. Nobody saw it happen because nobody was looking for it.

Normal software has tests for this. LLM features need them more, because a one-word edit can
change every output, and because the provider can change the model underneath you. The tests look
different, though. The same input can produce different text twice, and many different texts are
correct. An eval is a test built for that situation: a set of inputs, a way to run the system,
and graders that turn each output into a score.

```mermaid
flowchart LR
    D["Dataset<br/>(inputs, references)"] --> S["System under test<br/>(prompt, model,<br/>retrieval, tools)"]
    S --> G["Graders<br/>(code, judge, human)"]
    G --> R["Report<br/>(per slice, vs baseline)"]
    R --> C["Read the failures"]
    C --> D
    style D fill:#e7f3ff,stroke:#004085
    style S fill:#fff3e0,stroke:#e65100
    style G fill:#f3e7ff,stroke:#6f42c1
    style R fill:#d4edda,stroke:#28a745
    style C fill:#f8d7da,stroke:#dc3545
```

## A benchmark is not an eval

Public benchmarks rank models on exam questions, coding tasks, and puzzles. They help you pick
three models to try. They can't tell you whether your support bot quotes the right refund policy.

| | Public benchmark | Your eval |
|---|---|---|
| Question it answers | Which model is generally strong? | Does our system work for our users? |
| What it tests | A bare model | Prompt, model, retrieval, tools, and parsing together |
| Data | Published, so it may be in the training set | Private, from your traffic |
| Who maintains it | Someone else | You, every week |

Test the whole system. Users never talk to the bare model.

## Start by reading outputs

The tempting first step is to pick metrics such as "helpfulness" and "coherence" and score them
from 1 to 5. Skip that. Generic scores move around without telling you what to fix.

Read outputs first:

1. Collect about 100 real inputs with their outputs. Before launch, write them yourself and ask
   colleagues who know the users.
2. For each bad output, write one sentence on what went wrong. No categories yet.
3. Group the sentences. Categories appear on their own.
4. Count them.

A tally for a support bot might look like this:

| Failure | Count in 100 | Fix |
|---------|--------------|-----|
| Answered from the wrong policy version | 11 | Retrieval filter on effective date |
| Promised something only a human can approve | 6 | Prompt rule and a grader |
| Ignored the second question in the message | 5 | Prompt rule and a grader |
| Broke the JSON format | 2 | Structured outputs |
| Wrong tone | 1 | Leave it for now |

Now you know what to build graders for. The biggest item is a retrieval bug, and no amount of
prompt editing would have fixed it.

Have one person who knows the domain make the pass or fail calls. A committee takes longer and
the labels are no more consistent.

## Building the dataset

Each case needs an input, whatever the grader needs to judge the output, and tags for slicing:

```json
{"id": "refund-017", "input": "I bought this 40 days ago, can I return it?",
 "must_include": ["30 days"], "must_not_include": ["we will refund"],
 "tags": ["refunds", "policy-edge"], "source": "ticket"}
```

Where cases come from, best first:

- **Production failures.** Every bug report becomes a case, as it would with a regression test.
- **Sampled traffic.** This keeps the mix honest. Strip personal data before it enters the repo.
- **Expert-written edge cases.** Use these for rare and expensive situations.
- **Synthetic cases.** A model can write 200 variations in a minute. They're useful before launch
  and for filling gaps, but they're cleaner and more polite than real users. Read them before
  keeping them, and tag them so you can report them separately.

Include cases where the right behaviour is to refuse, to ask a question, or to say "I don't know".
A dataset with only answerable questions rewards a system that always answers.

Keep a held-out set. If you tune the prompt against the same 100 cases for a month, the score
rises and users notice nothing. Tune on one set, and check the other before release.

Twenty cases are enough to start. A few hundred let you detect changes of several points, and the
[next chapter](./llm-judges-and-statistics.md#how-many-cases-do-you-need) has the arithmetic.

## Choosing a grader

Use the cheapest grader that can answer the question.

| Grader | Good for | Cost | Weakness |
|--------|----------|------|----------|
| Code | Format, exact facts, length, citations exist, tool called | Free, instant | Can't judge meaning |
| Reference comparison | Extraction, classification, short answers | Free | Needs one right answer |
| LLM judge | Faithfulness, tone, "did it answer both questions" | A model call per check | Has its own error rate |
| Human | Setting the standard, checking the judge | Minutes per item | Slow |

More can be checked with code than people expect. Did the output parse? Is every cited document ID
one that retrieval returned? Is the total the sum of the line items? Did it call `lookup_order`
before quoting a delivery date?

Avoid BLEU, ROUGE, and embedding similarity for judging correctness. "You can return it" and
"You can't return it" are nearly identical to all three.

Prefer pass or fail to a 1 to 5 scale. Two people rarely agree on what separates a 3 from a 4, and
a mean of 3.7 doesn't tell anyone what to do. If a quality has several parts, write a separate
pass or fail check for each.

## A runner in 40 lines

You don't need a platform to begin. This runs each case several times and reports by tag:

```python
from collections import defaultdict

def contains_required(case, output):
    return all(s.lower() in output.lower() for s in case.get("must_include", []))

def avoids_forbidden(case, output):
    return not any(s.lower() in output.lower() for s in case.get("must_not_include", []))

GRADERS = {"required": contains_required, "forbidden": avoids_forbidden}

def run_eval(cases, system, trials=3):
    """system: input text -> output text. Returns pass rates and failing outputs."""
    totals, passes, failures = defaultdict(int), defaultdict(int), []
    for case in cases:
        for _ in range(trials):
            output = system(case["input"])
            failed = [name for name, grade in GRADERS.items() if not grade(case, output)]
            for tag in ["all", *case["tags"]]:
                totals[tag] += 1
                passes[tag] += not failed
            if failed:
                failures.append((case["id"], failed, output))
    return {tag: passes[tag] / totals[tag] for tag in totals}, failures

cases = [
    {"id": "refund-017", "input": "Return after 40 days?", "tags": ["refunds"],
     "must_include": ["30 days"], "must_not_include": ["we will refund"]},
    {"id": "hours-002", "input": "When are you open?", "tags": ["hours"],
     "must_include": ["9am"]},
]
rates, failures = run_eval(cases, lambda text: "Returns close after 30 days.")
assert rates == {"all": 0.5, "refunds": 1.0, "hours": 0.0}
assert failures[0][:2] == ("hours-002", ["required"])
```

Add these things as you outgrow it: parallel calls with a rate limit, a cache keyed on the full
request, and stored results so runs can be compared.

If a system call raises an error, count it as a failure and report the error rate next to the score.
Dropping errored cases makes an outage look like an improvement.

## Slices beat averages

An overall 91% can hide a 60% on the cases that matter most:

| Slice | Cases | Baseline | Candidate |
|-------|-------|----------|-----------|
| All | 400 | 90% | 91% |
| Order status | 280 | 93% | 96% |
| Refunds | 80 | 86% | 86% |
| Cancellations | 40 | 77% | 66% |

The average went up and the candidate shouldn't ship. Tag by task, language, customer tier, and
input length. Keep a small set of must-pass cases, such as legal wording or safety behaviour, where
a single failure blocks the release whatever the average says.

## Evals in CI

Split them by speed and cost, as in the [testing pyramid](../testing-and-quality/README.md):

| When | What runs | Gate |
|------|-----------|------|
| Every commit | Code graders on recorded outputs, prompt template tests | Must pass |
| Every PR touching prompts, model, tools, or retrieval | Full dataset, live calls | No slice regresses beyond noise, all must-pass cases pass |
| Nightly | Full dataset, several trials, the judge | Alert on drift |
| Before a model upgrade | Everything, plus held-out and red-team sets | Human review of changed outputs |

Pin the model version if the provider lets you. An alias that points to "latest" can change your
behaviour with no commit to blame. Version the prompt, the model ID, the parameters, and the
dataset together, for the reasons given in [MLOps](../ai-ml/mlops.md#the-three-things-you-must-version).

Setting temperature to 0 reduces variation. It doesn't guarantee identical output on hosted models,
and some don't let you set it. Plan for variation rather than trying to remove it.

## The takeaways

1. **Evaluate your system, not the model.** Benchmarks only shorten the list of candidates.
2. **Read 100 outputs before choosing a metric.** The failures tell you what to measure.
3. **Turn every production failure into a case.** Keep a held-out set you don't tune against.
4. **Use code graders first.** Save judges for questions about meaning.
5. **Score pass or fail.** Split a vague quality into several specific checks.
6. **Report by slice.** Averages hide the regression that matters.

---

[< Back to index](./README.md) | [Next: LLM Judges & Statistics >](./llm-judges-and-statistics.md)
