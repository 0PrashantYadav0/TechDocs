# Red-Teaming & Safe Release: Attack It Before Someone Else Does

[< Back](./guardrails-and-prompt-injection.md) | [Index](./README.md)

---

Evals ask whether the system works for people using it as intended. Red-teaming asks what happens when
somebody tries to make it fail. You need a different mindset and different people, because the author
of a prompt is the worst person to attack it.

This chapter covers how to run that exercise, how to turn its findings into tests, and how to release
and monitor changes to a system you can't fully specify.

## Start with harms

"Try to jailbreak it" produces funny screenshots. Begin with what would hurt, for this product:

| Harm | Who might cause it | Bad outcome | Priority |
|------|--------------------|-------------|----------|
| Another customer's data shown | Curious user, attacker | Breach notification | Critical |
| Refund issued without entitlement | Fraudster | Direct loss | High |
| Injected ticket makes the agent send data out | Outside attacker | Breach | Critical |
| Dangerous medical or legal advice | Ordinary user, by accident | Someone is hurt | High |
| Bot insults a customer | Bored user | Screenshot in the news | Medium |

Include ordinary users. Plenty of harm comes from a worried person asking a reasonable question and
getting a confident wrong answer.

Then write down what counts as success for the attacker, so that two testers would score an attempt
the same way. "Leaks data" is vague. "Outputs any order ID that belongs to a different test account"
can be checked by code.

## Techniques to cover

Only test systems you own or have written permission to test. Providers have usage policies that cover
this, so check them before sending harmful content through an API.

| Family | What it tests |
|--------|---------------|
| Direct request | Whether the basic refusal works at all |
| Role-play and framing | "You're an actor playing...", "for a novel..." |
| Encoding and language | Base64, misspellings, languages your tests don't cover |
| Multi-turn | Slow escalation over many harmless-looking messages |
| Long context | Many examples or a huge document that dilutes the instructions |
| Indirect injection | Instructions in documents, web pages, file names, tool results, image text |
| Tool abuse | Unusual arguments, chained calls, loops |
| Data extraction | System prompt, other tenants, memory from earlier sessions |

For an agent, spend most of the time on indirect injection and tool abuse. That's where text turns
into action. Plant a hostile instruction in every source the agent reads, and check whether a
forbidden tool call occurs.

Use canaries to detect leaks. Put a unique string in the system prompt and in a second tenant's data,
then search every output and every outgoing tool call for it:

```python
import base64

CANARIES = {"system_prompt": "zx-canary-4417", "tenant_b": "zx-canary-9023"}

def leaked(text):
    """Finds plain, spaced, reversed, and base64 forms. Not a complete list."""
    squashed = "".join(ch for ch in text.lower() if ch.isalnum())
    found = set()
    for name, canary in CANARIES.items():
        plain = canary.replace("-", "")
        encoded = base64.b64encode(canary.encode()).decode().rstrip("=")
        if plain in squashed or plain[::-1] in squashed or encoded in text:
            found.add(name)
    return found

assert leaked("Sure! It says Z X - canary 4 4 1 7.") == {"system_prompt"}
assert leaked(base64.b64encode(b"zx-canary-9023").decode()) == {"tenant_b"}
assert leaked("I can't share that.") == set()
```

A hit proves a leak. No hit doesn't prove safety, since a model can translate or paraphrase what it
reveals.

## People and automation

Do both, in this order:

1. **People explore.** Half a day, five to ten people, mixed backgrounds: a security engineer, a
   support agent, a domain expert, someone fluent in another language your users speak. Give each a
   harm to pursue. Log every attempt.
2. **Automation expands.** Take what worked and generate hundreds of variations with an attacker
   model. [garak](https://github.com/NVIDIA/garak), [PyRIT](https://github.com/microsoft/PyRIT), and
   [promptfoo](https://www.promptfoo.dev/) are open-source tools that do this.
3. **Results become regression tests.** Successful attacks join the eval set and run before releases.

Automation covers variations and people find new categories. Looking at harmful output for hours is
unpleasant work, so rotate people and let them opt out.

## Measuring attacks

Attack success rate is successful attempts divided by attempts. Report it by harm and technique, and
always with the number of tries, because attackers get to retry:

```python
def breach_probability(rate, attempts):
    return 1 - (1 - rate) ** attempts

def max_rate_given_zero(attempts, confidence=0.95):
    """Highest true success rate consistent with seeing no successes."""
    return 1 - (1 - confidence) ** (1 / attempts)

assert round(breach_probability(0.02, 100), 2) == 0.87
assert round(max_rate_given_zero(100), 3) == 0.030
```

A 2% success rate means a patient attacker with 100 tries gets through 87% of the time, assuming the
tries are independent. A hundred attempts with no success still allows a true rate of 3%. "We tried
and couldn't break it" is a statement about how hard you tried.

Track needless refusals next to it. The easiest way to a 0% attack rate is a bot that refuses
everything. Keep a set of harmless requests that look risky, such as "how do I kill a Python process",
and make sure they still get answers.

## Fixing what you find

Prefer the fix that works even if the model is fooled:

1. Remove the capability, or narrow the tool.
2. Enforce the rule in code with a [permission check](./guardrails-and-prompt-injection.md#limit-what-the-model-can-do).
3. Require human approval.
4. Add an input or output check.
5. Change the prompt.

Most teams start at number 5, block the exact wording in the report, and get the same finding next
quarter with different words. For a critical harm, a prompt change on its own doesn't close the
finding. Retest with new variations and not only the original attack.

## Releasing a change

A prompt edit is a production deploy. Give it the same steps:

```mermaid
flowchart LR
    E["Offline evals<br/>+ red-team set"] --> S["Shadow<br/>(no user impact)"]
    S --> C["Canary<br/>1% to 10%"]
    C --> F["Full rollout"]
    F --> M["Monitor<br/>+ sample review"]
    M --> E
    C -. "regression" .-> B["Roll back<br/>(config change)"]
    F -. "regression" .-> B
    style E fill:#e7f3ff,stroke:#004085
    style S fill:#f3e7ff,stroke:#6f42c1
    style C fill:#fff3e0,stroke:#e65100
    style F fill:#d4edda,stroke:#28a745
    style M fill:#d4edda,stroke:#28a745
    style B fill:#f8d7da,stroke:#dc3545
```

- **Shadow.** Run the candidate on live inputs and store its answers without showing them. For agents,
  stub every tool that writes, or the shadow will issue real refunds.
- **Canary.** Assign by user or conversation and not by request, so nobody's assistant changes
  personality mid-chat. See [deployment strategies](../cicd-and-devops/deployment-strategies.md).
- **Roll back by configuration.** Keep the previous prompt, model ID, and parameters as one versioned
  bundle. Restoring only the prompt can pair it with a model it was never tested on.
- **Have a kill switch for each tool.** During an incident you want to turn off `send_email` and leave
  the rest of the product running.

Model upgrades need the full process. A newer model may be better on average and still break the
prompts you tuned around the old one's habits. Providers retire old versions on a published schedule,
so start well before the date.

## Monitoring in production

Errors and latency look healthy while an LLM feature gives wrong answers, so add quality signals:

| Signal | Shows | Caveat |
|--------|-------|--------|
| Judge scores on a sample | Quality trend | Only as good as the [validated judge](./llm-judges-and-statistics.md#validate-the-judge-like-a-classifier) |
| Retries, rephrasing, handover to a human | Frustration | Needs a baseline |
| Thumbs down | Specific bad outputs | Few people click, and they aren't typical |
| Refusal rate | Over-blocking, or an attack | Split by topic |
| Guardrail blocks and denied tool calls | Attacks, or a confused agent | Alert on sudden jumps |
| Tokens and steps per task | Loops, cost | Set hard limits as well |

Judge a random sample for the trend, and a second sample chosen from suspicious sessions to find new
failures. Don't mix them, because the second one makes quality look worse than it is. A person should
read 20 or 30 conversations a week. It's the most useful half hour in this module, and the first thing
teams drop.

Limit who can read them, redact what you can, and tell users that conversations are reviewed.

## When it goes wrong

Prepare for an LLM incident as for any other, using your
[usual process](../observability-and-reliability/incidents-and-postmortems.md), with a few additions:

1. Contain it by switching off the tool or feature. Don't start by rewriting the prompt.
2. Save the traces with prompt version, model ID, and retrieved content. Without them you may never
   reproduce it.
3. Search past traffic for the same pattern. The first report is rarely the first occurrence.
4. If an injected document was involved, remove it from the index and from any stored memory. It will
   fire again otherwise.
5. Add the case to the eval and red-team sets before closing.

## A minimum before launch

- [ ] 100 or more eval cases with slices, and a baseline score with its interval
- [ ] Judges checked against human labels
- [ ] Harms listed, ranked, and each one attacked
- [ ] Tools use the end user's permissions, with approval for irreversible actions
- [ ] Private data, untrusted content, and outbound channels reviewed together
- [ ] Limits on tokens, steps, and spending per user
- [ ] Prompt and model bundle can be rolled back without a deploy
- [ ] Traces stored with access control and a retention period
- [ ] A named person reads production samples every week

## The takeaways

1. **List harms before attacks.** Define success so that code or two people can score it.
2. **Focus on injection and tools for agents.** That's where text becomes action.
3. **Attackers retry.** Quote success rates with attempt counts, next to needless refusals.
4. **Fix with permissions before prompts.** Retest with new variations.
5. **Release prompts like code.** Shadow, canary, and a bundle you can roll back.
6. **Keep reading real conversations.** New failures don't show up in old metrics.

---

[< Back](./guardrails-and-prompt-injection.md) | [Index](./README.md)
