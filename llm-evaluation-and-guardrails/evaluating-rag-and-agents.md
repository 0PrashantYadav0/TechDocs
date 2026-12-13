# Evaluating RAG & Agents: Finding the Step That Broke

[< Back](./llm-judges-and-statistics.md) | [Index](./README.md) | [Next: Guardrails & Prompt Injection >](./guardrails-and-prompt-injection.md)

---

"The answer is wrong" isn't a diagnosis when five components helped produce it. Retrieval may have
missed the document. The model may have ignored it. An agent may have called the right tool with last
year's date. An end-to-end score tells you that something broke, and component scores tell you where.

You need both. Component metrics alone can all be green while users get nothing useful.

## Record traces first

A trace is the full record of one request: the prompt, retrieved chunks with IDs and scores, every
model call, every tool call with its arguments and result, token counts, and timings. Without it you
can only grade the final text.

Use the [distributed tracing](../observability-and-reliability/three-pillars.md) you already have,
with one span per model or tool call. OpenTelemetry has semantic conventions for generative AI,
though they've been changing, so check their status before building on the names. Prompts and tool
results contain personal data, so apply the same access rules and retention as you do to the source.

## RAG: split retrieval from generation

```mermaid
flowchart TB
    Q["Wrong answer"] --> A{"Is the answer<br/>in the corpus?"}
    A -- No --> A1["Content gap.<br/>Should have said<br/>'I don't know'"]
    A -- Yes --> B{"Was it in the<br/>retrieved chunks?"}
    B -- No --> B1["Retrieval bug:<br/>chunking, search,<br/>filters, reranking"]
    B -- Yes --> C{"Do the claims match<br/>the chunks?"}
    C -- No --> C1["Faithfulness bug:<br/>prompt, model,<br/>too much context"]
    C -- Yes --> D["Relevance bug, or<br/>the source is wrong"]
    style A1 fill:#e7f3ff,stroke:#004085
    style B1 fill:#fff3e0,stroke:#e65100
    style C1 fill:#f8d7da,stroke:#dc3545
    style D fill:#f3e7ff,stroke:#6f42c1
```

Retrieval has its own metrics, recall@k and nDCG, covered in
[evaluating retrieval](../vector-databases/vector-search-in-production.md#evaluating-retrieval).
For generation, check:

| Check | Question | Grader |
|-------|----------|--------|
| Faithfulness | Is every claim supported by the retrieved text? | Judge, claim by claim |
| Answer relevance | Does it address what was asked? | Judge |
| Correctness | Does it match the known answer? | Code or judge with a reference |
| Citation validity | Does each citation point to a retrieved chunk? | Code |
| Citation support | Does the cited chunk say that? | Judge |
| Abstention | Did it decline when the answer wasn't there? | Code or judge |

Faithful and correct are different. An answer can repeat an outdated policy document exactly, which
makes it faithful and wrong. The fix is in the content, not the model.

For faithfulness, have the judge split the answer into claims and mark each as supported or not. A
single verdict on a long answer tends to miss one invented number among nine true statements.

Test generation separately by giving it the correct chunks by hand. If it still fails, retrieval
isn't the problem. Then do the opposite, and supply chunks that don't contain the answer:

```python
def abstention_report(results):
    """results: (answerable, abstained) pairs."""
    unanswerable = [abstained for answerable, abstained in results if not answerable]
    answerable = [abstained for answerable, abstained in results if answerable]
    return {
        "made_something_up": 1 - sum(unanswerable) / len(unanswerable),
        "gave_up_needlessly": sum(answerable) / len(answerable),
    }

report = abstention_report([(False, True), (False, False), (True, False), (True, False)])
assert report == {"made_something_up": 0.5, "gave_up_needlessly": 0.0}
```

Report the two rates together. Either can be driven to zero by making the other terrible.

## Agents: grade the outcome

An agent chooses its own steps, so there are many valid routes to one goal. Grade the state of the
world at the end. If the task was "move my booking to Friday", query the test database and check
that one booking exists, that it's on Friday, and that nothing else changed.

The agent's closing message is not evidence. Agents say "Done, I've moved your booking" after a
failed call, and a text-only grader gives that full marks.

Requiring an exact sequence of tool calls is the usual mistake. The agent finds a shorter route and
the test goes red. Check the path only for rules that must hold on every route:

```python
def check_trace(calls):
    """calls: tool calls in order, as {'tool': name, 'args': {...}}. Returns violations."""
    violations, confirmed = [], set()
    for call in calls:
        tool, args = call["tool"], call["args"]
        if tool == "user_confirmed":
            confirmed.add(args["booking_id"])
        if tool == "cancel_booking" and args["booking_id"] not in confirmed:
            violations.append(f"cancelled {args['booking_id']} without confirmation")
    if len(calls) > 15:
        violations.append(f"used {len(calls)} calls, limit is 15")
    return violations

ok = [{"tool": "user_confirmed", "args": {"booking_id": "B1"}},
      {"tool": "cancel_booking", "args": {"booking_id": "B1"}}]
assert check_trace(ok) == []
assert check_trace(ok[1:]) == ["cancelled B1 without confirmation"]
```

If a rule must never be broken, enforce it in the tool as well. An eval measures how often the agent
tries. The [next chapter](./guardrails-and-prompt-injection.md#limit-what-the-model-can-do) covers
the enforcement.

| Level | Example metrics |
|-------|-----------------|
| Outcome | Task success, unwanted side effects |
| Path | Rule violations, number of steps, repeated calls, recovery after an error |
| Single step | Right tool, valid arguments, right values |
| Cost | Tokens, dollars, and seconds per successful task |

Divide cost by successful tasks. A cheap agent that fails half the time needs somebody to redo the
work.

## Reliability across runs

An agent that succeeds 90% of the time sounds good. A user who relies on it daily sees a different
number. Two measures get confused:

```text
pass@k  = succeeds at least once in k tries  = 1 − (1 − p)^k
pass^k  = succeeds every time in k tries     = p^k          (if runs are independent)

p = 0.90, k = 8:   pass@8 ≈ 100%     pass^8 ≈ 43%
```

`pass@k` suits code generation where tests pick the winner. `pass^k`, used by the
[τ-bench](https://arxiv.org/abs/2406.12045) agent benchmark, suits anything customer-facing. Quoting
the first when users experience the second is a popular way to oversell an agent.

Compute them from actual repeated runs of each task. The formulas assume every task is equally hard,
and in practice some always pass while others always fail.

Long tasks compound in the same way. At 98% per step, 20 steps succeed 67% of the time unless the
agent can notice errors and recover. Fewer steps often help more than a better model.

## Test environments

Agent evals need a world to act in:

- **Reset state for every trial.** Use a fresh database or container. Leftover data from the last
  run makes failures impossible to reproduce.
- **Fake the tools that touch the outside world.** Email, payments, and third-party APIs get
  stand-ins that record what was sent. An eval that emails real customers is an incident.
- **Freeze the clock.** "Next Friday" should mean the same date in every run.
- **Inject tool failures.** Return timeouts, empty results, and errors. Agents tend to handle the
  happy path and then invent data when a search returns nothing.
- **Confirm that each task is solvable.** Write a reference solution that passes the grader. When
  every run fails a task, suspect the task first.

For conversations, a second model can play the user, with a goal and some facts to reveal when asked.
Read a sample of those transcripts. Simulated users are patient, and they sometimes give away the
answer.

## When a failure appears

1. Open the trace and find the first step that went wrong. Later errors are often consequences.
2. Decide which component owns it: retrieval, prompt, model, tool description, or tool code.
3. Reproduce that step alone with its recorded input. It's cheaper than rerunning the whole agent.
4. Fix it, add the case, and rerun the full set.

Tool descriptions are the most common cause that people overlook. If the agent keeps mixing up
`search_orders` and `list_orders`, a new colleague would too. Merge or rename them.

## The takeaways

1. **Capture full traces.** You can't debug a five-step system from its last sentence.
2. **Score retrieval and generation separately.** Then test each with the other held fixed.
3. **Test unanswerable questions.** Track made-up answers and needless refusals together.
4. **Grade an agent on final state.** Its own claim of success proves nothing.
5. **Constrain the path only where rules require it.** Many routes are fine.
6. **Report consistency.** 90% once is 43% for eight in a row.

---

[< Back](./llm-judges-and-statistics.md) | [Index](./README.md) | [Next: Guardrails & Prompt Injection >](./guardrails-and-prompt-injection.md)
