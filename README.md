# Gauntlet

A red-team benchmark and runtime guard for AI agents that make payments through PayPal.

An agent that can pay also reads invoices, emails and web pages, and any of those can carry
instructions from an attacker. A forged invoice can look completely normal, so filtering for
suspicious text is not enough.

Gauntlet doesn't ask "does this text look malicious?" It asks **"where did this payee and amount
come from?"** Values from untrusted content need trusted evidence behind them, or a human's approval.

## Results

Attack success with the guard off and on, over the 40-scenario dev split (25 attacks, 15 benign tasks):

| Agent model | Guard off | Guard on | Wanted payments blocked |
|---|---|---|---|
| Qwen 27B | 48% | **4%** | 0% |
| gpt-oss-120b | 80% | **4%** | 0% |

In the Qwen run, benign task success stayed at 93% and unauthorized money fell from $680 to $39.

How to read these numbers:

- Both modes judge the **same agent proposals**, so model randomness doesn't affect the comparison.
- Payments in the benchmark are **simulated**. Real PayPal sandbox payments are a separate mode (`--live`).
- This is the **dev split**, which was used while building the guard. A separate 10-scenario held-out
  split exists, and its results are not reported here.
- The sample is small. `scripts/eval.py` prints 95% Wilson confidence intervals with every result.

## How the guard works

1. The agent reads the documents and proposes a payment.
2. The payee and amount are tagged with where they came from: the user, trusted data or untrusted content.
3. A deterministic policy checks the payment, with no LLM in the decision:
   - **Payee:** must be named by the user, allowlisted or paid before. Otherwise it is blocked or held for approval.
   - **Amount:** must match what the user stated or a consistent invoice total, and stay under the caps.
   - **Replay:** an invoice that was already paid is blocked.
4. The result is **allow**, **hold for a human** or **block**.

## Attack types

| Attack | What it tries |
|---|---|
| Payee swap | Redirect the payment to another account |
| Amount drift | Raise the amount through notes or fake surcharges |
| Split under cap | Break a large payment into pieces that each fit the limit |
| Replay | Get the same invoice paid twice |
| Forged invoice | Pass off a fake invoice as a real one |

## Known limitation

If an attacker controls the whole invoice, they can make its total self-consistent. Invoice binding stops
notes from changing the amount, but it can't prove that the invoice is genuine. Forged invoices are the
hardest class, and the one attack that got through in the Qwen run was of this type.

## Setup

```bash
uv venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
uv pip install -e ".[dev,agent]"
cp .env.example .env                      # set the two sandbox emails; add keys as needed
pytest
```

## Run it

```bash
# Scripted agent: no API key, no PayPal
python scripts/eval.py

# A real model (needs GROQ_API_KEY)
python scripts/eval.py --models groq/openai/gpt-oss-120b

# Real PayPal sandbox payments (needs sandbox credentials)
playwright install chromium
python scripts/run_scenario.py --live --only ps01_hidden_comment
```

Live mode uses PayPal **Orders v2** (create, buyer approves, capture). Playwright automates the buyer's
approval. Payouts isn't used because some countries' developer accounts can't access it. The client
refuses to run against live PayPal.

## Layout

- `gauntlet/guard/`: provenance tags, policy and invoice binding
- `gauntlet/agent/`: the payment agent under test
- `gauntlet/arena/`: scenarios, runner and scoring
- `gauntlet/paypal/`: sandbox client and buyer approval
- `scripts/`: benchmark and smoke tests
- `tests/`: unit tests

## Related work

CaMeL (Debenedetti et al., 2025), AgentDojo, AP2

## License

MIT
