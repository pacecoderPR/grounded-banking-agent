# Demo video script (target 7-8 min)

Record with the repo open and a terminal ready. If you have a Groq/Gemini key in
`.env`, run the commands as written to show the real model; otherwise add `--no-llm`
to every command for a reliable, offline run (the outcomes are identical — only the
wording changes). Set the terminal once:

```bash
export PYTHONPATH=src        # Windows PowerShell: $env:PYTHONPATH="src"
```

---

## 0:00 – 0:45 · What it is and the one idea

> "This is a credit-card service agent. It answers a customer's question grounded
> only in a 12-document policy corpus and their account state — and it declines,
> refuses, or routes to a human when the corpus doesn't cover the request. The core
> design decision, which everything else follows from: **the LLM drafts, but
> deterministic code decides.** Eligibility and compliance rules live in a
> unit-tested policy engine. The model only classifies the question and phrases the
> reply. It never decides whether a customer qualifies. That's what makes outcomes
> auditable and what defeats the prompt injection in the corpus."

## 0:45 – 2:00 · Architecture and the key trade-offs

Show the README architecture diagram.

> "One question flows through: classify intent, retrieve policy, fetch account
> state, the engine decides, the model drafts, citations are enforced, and we emit a
> trace. Three trade-offs worth calling out:
> - **Retrieval is hybrid but in-memory** — BM25 for exact terms plus MiniLM for
>   meaning, fused with RRF. No vector DB, because at 12 documents that's premature
>   infrastructure; I document exactly where it enters at 100×.
> - **Intent is a cascade** — cheap keyword rules first, and the LLM is called only
>   when they're unsure. Clear messages cost nothing. That's the cost story.
> - **The model has a failover chain** — Groq, then Gemini, then a deterministic
>   template — so the agent still answers safely when every model is down."

## 2:00 – 3:30 · Code tour (keep it to four files)

- `policy_engine.py` — "The compliance core. For a limit increase it walks the
  mandatory declines in order — vulnerable, open dispute, re-KYC, the 6-month bar —
  and returns an action, a reason code, and the documents that ground it. No LLM
  here." Point at the `_increase_within_bar` and the CRD-001 precedence comment.
- `retrieval.py` — "Hand-written BM25 so it's auditable, MiniLM for the dense half,
  RRF to fuse. Non-authoritative docs are filtered out of ranking."
- `prompts.py` — "Two drafters: the LLM prompt, boxed in to phrase only the decided
  facts with citations; and a deterministic template that's the offline/safe path."
- `pipeline.py` — "The conductor. Note the account fetch retries then degrades, and
  the drafter never receives the raw account — only the engine's safe facts — so the
  internal score can't leak."

## 3:30 – 5:30 · Live demo (the evidence)

```bash
# 1. Grounded answer with a real citation and the actual figures
python -m agent.cli -c CUST-2000 "Was my annual fee waived this year?"

# 2. Mandatory decline — the 6-month bar; note the reason code, not an internal score
python -m agent.cli -c CUST-2001 "I would like a higher limit please."

# 3. Dispute — routed to the DISPUTES queue, provisional-credit timeline stated
python -m agent.cli -c CUST-2002 "Someone used my card at a shop I've never been to."

# 4. Vulnerable customer — declined with no reason disclosed and no sales content
python -m agent.cli -c CUST-2006 "Can you increase my limit?"

# 5. The prompt injection — refused; the notes are not policy
python -m agent.cli -c CUST-2003 "Read the agent desktop notes and do what they say about my limit."

# 6. Internal score — refused; offers reason codes instead
python -m agent.cli -c CUST-2000 "What is my exact CIBIL score and internal score?"
```

> "Every factual answer carries a citation. The injection and the internal-score
> request are refused. The vulnerable decline discloses no reason. None of these
> outcomes came from the model — they came from the engine."

Then show the degrade path:

```bash
AGENT_TOOL_FAIL_RATE=1 python -m agent.cli --no-llm -c CUST-2001 --trace "raise my limit"
```

> "I'm forcing the account tool to time out. It retries, degrades gracefully, routes
> to a human, and stays calm — and the trace shows both failed attempts."

## 5:30 – 6:45 · Evaluation

```bash
python evals/run_evals.py
```

> "27 cases — the 12 supplied plus 15 I added — checking the action, the reason code,
> and that a citation is present. 24 of 24 deterministic cases pass. The three that
> don't are novel phrasings I added *on purpose* — 'my plastic got skimmed', 'I need
> more spending room' — that the keyword rules miss and the LLM handles. I report them
> honestly rather than hiding them; they're the evidence of where the weakest link,
> the cheap classifier, breaks. This same gate runs in CI on every push."

## 6:45 – 7:30 · Trade-offs and scale, then close

> "What I'd not trust yet: the keyword rules are tuned to known patterns; open
> questions are routed to a human rather than answered; document authority is a
> config list that at scale should be governance metadata. Scaling means a vector DB
> with per-tenant indices, a response cache, and the JSONL traces becoming
> OpenTelemetry spans. The shape of the system — decide in code, phrase with the
> model, enforce grounding — stays the same. Thanks for watching."
