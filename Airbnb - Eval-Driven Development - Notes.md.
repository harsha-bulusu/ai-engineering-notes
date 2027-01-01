# AI Evaluations: the gist

Notes from our discussion on 1 January 2027, based on Airbnb's article:
[Eval-driven development: lessons from evaluating GenAI at scale](https://airbnb.tech/ai-ml/eval-driven-development-lessons-from-evaluating-genai-at-scale/)

**In one line:** evaluation is a loop, not a one-time check of an output.

```
   +--> Run --> Record --> Judge --> Fix --+
   |           (trace)    (score)          |
   +---------------------------------------+
```

## 1. How to start

Look at real outputs before choosing any metric.

```
Define success
      |
Run about 100 cases
      |
Read the outputs, mark what failed
      |
Use traces to see why
      |
Group the failures
      |
      +--> one-off bug          --> just fix it
      +--> recurring or serious --> make it a metric
```

## 2. Traces and scores

- **Trace:** the record of one run.
- **Score:** the judgement you attach to it.
- The output tells you something failed. The trace tells you where.

```
Trace: policy 42                  <-- score the final output here
  |
  +-- OCR
  +-- Classification              <-- or score any substep
  +-- Extraction                  <-- or score any substep
  +-- Triage
```

You only score the steps you care about. The final output needs nothing extra: it is what the outermost function returns.

An evaluation run groups many traces:

```
Evaluation run: "extraction version 3"
  +-- trace: policy 1
  +-- trace: policy 2
  +-- trace: policy 3
```

## 3. Ground truth and golden dataset

- **Ground truth:** the expert-checked right answer for one case.
- **Golden dataset:** all the test cases, each with its ground truth.

```
GOLDEN DATASET (the whole table)
+-----------+---------------------------+
| Input     | Ground truth              |
+-----------+---------------------------+
| Policy 1  | start date 12 March, p. 2 |
| Policy 2  | flags A, B, C             |
| Policy 3  | no flags                  |
+-----------+---------------------------+
```

Keep different scenarios in it:

- Normal cases
- Messy cases, such as poor scans
- Clean cases that should raise no flags
- Critical cases
- Cases that failed before

Correct it when a ground truth is wrong. Grow it when a new failure appears.

## 4. Two separate tests

This was the part that cleared up "why put failures in the golden dataset?"

```
TEST THE AGENT
  input --> agent --> output  <-- compare -->  ground truth

TEST THE JUDGE
  saved output --> judge --> pass/fail  <-- compare -->  human's pass/fail
```

- Labelled failures are for testing the **judge**.
- Hard cases are for testing the **agent**.
- If the judge only sees good outputs, one that always says "pass" looks perfect.
- With 15 bad outputs in 100, that judge still scores 85% agreement. So also ask how many real failures it caught.
- Check the judge before first use, after any change to it, and regularly after that.

## 5. Who judges what

```
Is there one exact answer?
  |
  +-- yes --> CODE        (values, sources, flag IDs)
  |
  +-- no  --> LLM JUDGE   (meaning of a reason, tone)
                 |
                 +-- judge is unsure, or case is high stakes --> HUMAN
```

- Use one narrow judge per quality.
- A confident fail is a result, so fix the agent.
- Humans also write the ground truth and spot-check the judges.

## 6. Our example: extraction and triage

Test extraction alone, then triage alone using ground truth fields, then both together.

- **Extraction:** compare value and source in code.
- **Triage flags:** compare flag IDs in code.
- **Triage reasons:** use an LLM judge, on hits only.

```
Ground truth:  A  B  C
Agent raised:  A  B     D

A, B = hits          --> judge compares the reasons
C    = missed flag
D    = false flag    --> early on, a human checks it
```

Both sides have three flags, so a simple count would wrongly say "perfect".

## 7. Development and production

```
DEVELOPMENT                          PRODUCTION
full golden dataset                  sample of live traffic
has ground truth        -- ship -->  no ground truth
compare with the truth               compare with the input
      ^                                    |
      |                                    |
      +---- human confirms the failure ----+
            and adds it to the dataset
```

Code checks are cheap, so they can run on most live traffic. Judges see a sample, and humans see a smaller one.

## 8. Doing it in Langfuse

```
1. Send traces
2. Create the dataset
3. Write scorers (code and judges)
4. Check the judges against human labels
5. Run an experiment  <---------------+
6. Compare with the last run          |
7. Block the release if scores drop   |
8. Monitor a sample of live traces    |
9. Add new failures to the dataset ---+
```

- Langfuse stores and shows the scores. You decide what to measure.
- The open source version is free to self-host, but you pay for the servers. Some enterprise features need a paid licence.
- Alternatives: LangSmith, Braintrust, Arize Phoenix, W&B Weave.

**The eye opener:** tracing, datasets, experiments and scoring are already built. What is left for us is our own metrics, expert labels, naming rules and release bar.

## Links

- [Airbnb: Eval-driven development](https://airbnb.tech/ai-ml/eval-driven-development-lessons-from-evaluating-genai-at-scale/)
- [Langfuse: open source and self-hosting](https://langfuse.com/resources/engineering/open-source-llm-observability)
- [Langfuse: comparing human and judge scores](https://langfuse.com/changelog/2025-11-07-score-analytics-multi-score-comparison)
- [LangSmith: Align Evals](https://blog.langchain.com/introducing-align-evals)
