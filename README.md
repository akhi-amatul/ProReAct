# ProReAct

A proactive AI coding assistant that detects when a learner is stuck and offers help — without being asked.

Most AI coding assistants are reactive: they wait for you to type a question. But a struggling student often does not know what to ask. ProReAct watches for behavioural signals of difficulty and intervenes on its own, adapting the kind of help it gives to how badly the learner seems stuck.

## How it works

ProReAct runs as a four-stage pipeline:

1. **Context Monitoring** — a background thread tracks inactivity duration, compilation errors within a rolling time window, and cyclic edit behaviour (code being written, reverted, and rewritten).
2. **Trigger Detection** — three independent strategies (`InactivityTrigger`, `ErrorBurstTrigger`, `CyclicEditTrigger`) each classify the signal as *mild*, *moderate*, or *severe*. A cooldown period prevents the system from interrupting too often.
3. **Reasoning** — the highest-severity trigger is sent to an LLM, which returns a structured thought / action / response.
4. **Response** — the intervention is delivered, scaled to severity: a hint for mild, an explanation for moderate, a step-by-step debugging walkthrough for severe.

The design uses the Observer pattern for monitoring and the Strategy pattern for triggers, so new difficulty signals can be added without touching existing code.

## Evaluation

The notebook contains 15 scenarios (S1–S15) covering:

- **Error types** — runtime errors, type errors, off-by-one logic errors, index errors, indentation errors, import errors
- **Multi-language** — a JavaScript TypeError case, to test whether the approach generalises beyond Python
- **Edge cases** — thinking pauses, rapid experimentation, and struggle below threshold, to probe for false positives and false negatives
- **Threshold ablation** — how detection quality changes as the trigger thresholds are varied

There are also 10 unit tests, and a consolidated results table at the end.

## Getting started

The project is a single Colab notebook.

1. Open `proreact.ipynb` in Google Colab
2. Get a free API key from [console.groq.com/keys](https://console.groq.com/keys)
3. Paste it into `GROQ_API_KEY` in Cell 1
4. Run the cells in order

**Requirements:** Python 3.8+ and the `groq` package (installed by Cell 1). No other dependencies.

## Repository contents

| File | Description |
|------|-------------|
| `proreact.ipynb` | Full implementation, evaluation scenarios, and unit tests |

## Status

This repository accompanies a paper currently under review. Author details, citation information, and a license will be added once the review process concludes.
