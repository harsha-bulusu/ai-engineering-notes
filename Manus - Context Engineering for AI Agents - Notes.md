# Context Engineering for AI Agents: My Notes

Based on [Context Engineering for AI Agents: Lessons from Building Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) by Yichao "Peak" Ji, 18 July 2025, plus our discussion on 30 December 2026.

Points marked **(extra)** came from the discussion, not the article.

## The big picture

**Context engineering** means deciding what the model sees on every turn: what goes in, what stays, what gets shrunk, and in what order.

```
CONTEXT ENGINEERING
│
├── 1. EFFICIENCY      cost + speed
│   ├── 1.1 Stable prefix
│   ├── 1.2 Append-only
│   ├── 1.3 Deterministic JSON
│   ├── 1.4 Cache breakpoints
│   ├── 1.5 Session routing
│   └── 1.6 Mask tools ──────────┐
│                                │ same idea, two benefits
├── 2. RELIABILITY     right action
│   ├── 2.1 Mask tools ◄─────────┘
│   ├── 2.2 Recite goals
│   ├── 2.3 Keep errors in
│   └── 2.4 Add variation
│
└── 3. CONTEXT LENGTH  fitting it all in
    ├── 3.1 File system as memory
    └── 3.2 Restorable compression
```

The three branches are our own grouping. The article lists six lessons.

**One line to remember:** keep the context stable, keep it honest, and keep it small.

## Background: how an agent loop works

```
        ┌──────────────────────────────────────┐
        ▼                                      │
  Your code sends    ──►  Model picks  ──►  Your code runs it,
  the FULL history        an action         appends the result
```

- The LLM API is stateless, so your code resends the whole history every turn. **(extra)**
- Input grows every turn while output stays short. In Manus the ratio is about 100 to 1.
- So most of the cost is in reading the input, and that is what caching reduces.

---

## 1. Efficiency

### 1.1 Stable prefix

**Idea:** keep the start of the prompt identical every turn, so the provider can reuse its earlier work (the KV-cache).

```
Turn 5:  [tools][system][history]
Turn 6:  [tools][system][history][new]
         └────── cached ───────┘ └ only this is processed
```

- One changed token breaks the cache from that point onward.
- Common mistake: a timestamp at the top of the system prompt.
- Article's example, Claude Sonnet: $0.30 per million cached tokens, $3 uncached. Prices change, so check current ones.

### 1.2 Append-only

**Idea:** add to the history, never edit it.

```
Good:  [A][B][C]  ──►  [A][B][C][D]     cache kept
Bad:   [A][B][C]  ──►  [A][b][C][D]     cache lost from b onward
```

### 1.3 Deterministic JSON

**Idea:** the same object must always produce the same text.

```
Turn 2:  {"id":42,"name":"Asha","city":"Pune"}
Turn 3:  {"id":42,"city":"Pune","name":"Asha"}
                   ▲
                   same data, different text: cache breaks here
```

**Why it happens (extra):** many agents store objects and turn them into text again on every turn. Key order can change along the way.

Two fixes **(extra)**:

```python
# Option 1: convert once, store the exact text, replay it
history.append(json.dumps(result))

# Option 2: convert every time, but always in the same order
json.dumps(result, sort_keys=True, separators=(",", ":"))
```

### 1.4 Cache breakpoints

**Idea:** some providers need you to mark where the cached part ends. Include at least the end of the system prompt.

```
[tools][system] ──breakpoint──  [messages]
└── cached ───┘
```

Anthropic example **(extra)**:

```json
"system": [
  {
    "type": "text",
    "text": "You are a support agent...",
    "cache_control": { "type": "ephemeral" }
  }
]
```

- Lasts 5 minutes by default, or 1 hour at extra cost. Up to 4 breakpoints per request.
- There is also an automatic mode: one `cache_control` field at the top level of the request.

### 1.5 Session routing

**Idea:** only matters if you host the model yourself. Each server has its own cache, so send a session to the same server every time.

```
Session 42 ──►  Router  ──►  Server A   (already has the cache)
                        ✗    Server B   (would start from zero)
```

### 1.6 Mask tools

Covered in 2.1. The efficiency benefit is that tool definitions sit near the front of the prompt, so removing one breaks the cache for almost everything after it.

---

## 2. Reliability

### 2.1 Mask tools

**Idea:** keep every tool in the prompt, but limit which ones can be picked this turn.

```
Tools in the prompt:     browser_open   browser_click   shell_run
                              │               │             │
State = browsing:          allowed         allowed       BLOCKED
```

Why not just remove tools?

1. It breaks the cache.
2. Older steps still mention the removed tools, which confuses the model.

**Who decides?** Your code, before each call, based on the state of the task.

**Three modes**

| Mode | The model can |
|---|---|
| Auto | Reply in text or call any tool |
| Required | Call any tool, but must call one |
| Specified | Call only the tool or group you choose |

**Three ways to do it**

| Method | How it works | Where |
|---|---|---|
| Logit masking | Set the score of banned tokens to minus infinity | Models you host yourself |
| Response prefill | Start the reply with `browser_`, the model finishes it | Self-hosted, some hosted APIs |
| `tool_choice` **(extra)** | A setting on each request | Hosted APIs such as OpenAI |

**Logit masking in numbers (extra)**

```
Token      Score   Chance   │  Masked   New chance
browser     2.0     24%     │   2.0        73%
shell       3.0     67%     │   -∞          0%
reply       1.0      9%     │   1.0        27%
```

**`tools` and `tool_choice` on OpenAI (extra)**

```
tools        =  the menu               same every turn
tool_choice  =  the rule for this turn can change every turn
```

```python
tool_choice = "auto"
tool_choice = "required"
tool_choice = "none"                                       # no tools, reply only
tool_choice = {"type": "function", "name": "browser_open"} # one exact tool
tool_choice = {                                            # a group of tools
    "type": "allowed_tools",
    "mode": "required",
    "tools": [
        {"type": "function", "name": "browser_open"},
        {"type": "function", "name": "browser_click"},
    ],
}
```

OpenAI has no prefix matching, so list each tool by name. To check before use: the `allowed_tools` layout has not been confirmed against OpenAI's own docs. On some APIs, changing `tool_choice` can also lose part of the cache.

### 2.2 Recite goals

**Idea:** the agent keeps rewriting `todo.md`, which puts the goal back at the end of the context, where the model's attention is strong.

```
Without:  [GOAL][step 1][step 2] ... [step 50]            goal is far away
With:     [GOAL][step 1][step 2] ... [step 50][TODO]      goal is fresh
```

- A typical Manus task takes about 50 tool calls, so drifting is a real risk.
- Main benefit: the agent doesn't forget the overall goal.
- Second benefit: ticking items off helps it avoid repeating work. **(extra)**

### 2.3 Keep errors in

**Idea:** leave failed actions and their error messages in the context.

```
Errors removed:  try X ──► fail ──► (deleted)      ──► may try X again
Errors kept:     try X ──► fail ──► (still there)  ──► tries Y
```

- This is not training. The model adapts only within this task. **(extra)**
- Removing an error also edits the history, which breaks the cache. **(extra)**

### 2.4 Add variation

**Idea:** models copy patterns. If every past step looks the same, the agent falls into a rhythm and stops thinking about each case.

```
Same every time:      Score: 7  │ Score: 6    │ Score: 8       ──► copies the pattern
Small variations:     Score: 7  │ Rated 6/10  │ Notes.. (8)    ──► no pattern to copy
```

- Article's example: reviewing 20 resumes in one run.
- These are the agent's own past steps acting like few-shot examples, not examples you wrote.
- Only vary new steps as they are added. Never rewrite old ones. **(extra)**
- Alternative: give each resume its own fresh context, then compare the results at the end. **(extra)**

---

## 3. Context length

**Why it matters:** tool results can be huge, models get worse with very long contexts, and long inputs cost money even with caching.

### 3.1 File system as memory

**Idea:** store big results outside the context, and let the agent read them when it needs them.

```
Big web page  ──►  saved to  notes/page.md
                        │
Context keeps only:  "saved to notes/page.md"
                        │
Needed later?  ──►  agent calls read_file ──► result is appended
```

- The model decides when to read it back, through a tool call.
- Any store can work, such as a database. Files are handy because agents already know how to use them. **(extra)**

### 3.2 Restorable compression

**Idea:** when you shrink the context, keep enough to get the full content back.

```
Not restorable:  full page ──► 3-line summary   (original is gone)
Restorable:      full page ──► URL or path      (can be fetched again)
```

- You can't predict which detail will matter ten steps later.
- Limitation: the agent still has to realise it should look again. **(extra)**

---

## Index: where to find each point in the article

| # | Concept | Section in the article |
|---|---|---|
| 1.1 to 1.5 | Prefix, append-only, JSON, breakpoints, routing | Design Around the KV-Cache |
| 1.6, 2.1 | Mask tools | Mask, Don't Remove |
| 2.2 | Recite goals | Manipulate Attention Through Recitation |
| 2.3 | Keep errors in | Keep the Wrong Stuff In |
| 2.4 | Add variation | Don't Get Few-Shotted |
| 3.1, 3.2 | File system, restorable compression | Use the File System as Context |

## Glossary

| Term | Meaning |
|---|---|
| Prefill | The model reading the input before it starts writing |
| Decode | The model writing its output, one token at a time |
| KV-cache | Saved work from the prefill, reusable when the prefix is identical |
| Logits | Raw scores for each possible next token |
| Harness | Your code around the model: it builds requests and runs tools |
| Hermes format | A text layout for function calling, used in the article's prefill examples |
| Stochastic Graduate Descent | Manus's joke name for improving by manual trial and error |
| State space model (SSM) | An alternative to transformers. Faster on long inputs, weaker at recalling distant details |

## Keep in mind

- These are patterns that worked for Manus, not universal rules. Test them on your own agent.
- The article is from July 2025, so check prices and API details before relying on them.

## Sources

- [Manus article](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)
- [Anthropic prompt caching docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [OpenAI forum: tool_choice "required"](https://community.openai.com/t/new-api-feature-forcing-function-calling-via-tool-choice-required/731488)
