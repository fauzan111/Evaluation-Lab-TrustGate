# TrustGate

**Is the new version of your LLM app really worse, or did you just get unlucky with 50 test cases? TrustGate answers ship, block, or "you need more data".**

![Python 3.10+](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Runs offline](https://img.shields.io/badge/Runs-offline%2C_no_API_key-2E7D32)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

![A clear regression is blocked, an uncertain result asks for more labels, and the same comparison with more samples ships](demo.gif)

*Real command output on synthetic scores. A clear drop is blocked. Two equal versions get "investigate" at 200 samples, because the data can't rule out a drop, and "ship" at 800.*

## Results

| Question | Result |
|---|---|
| How many human labels does it take to measure quality to ±5 points? | **About half as many:** 160 instead of 320 |
| Does the 95% confidence interval still hold? | **Yes**, it contained the true value in 97% of 200 runs |
| Unit tests | **51 passing** |

The saving comes from Prediction-Powered Inference: an AI judge scores everything, and a small set of human labels corrects its mistakes.

> **What this does and doesn't show:** these are simulations, where the true quality is known and the judge is simulated. The saving depends on how good the judge is, and I haven't measured it with real human labels yet.

**What I learned:** asking humans to label only the cases the judge is unsure about sounds smart, but it broke the statistics. The 95% interval then contained the truth just 2% of the time. Random or stratified sampling kept it valid.

[Technical report →](REPORT.md) · [Design →](DESIGN.md)

## Key features

- **Three verdicts, not two.** If the data can't settle it, the gate asks for more labels instead of guessing.
- **Works in CI.** A packaged GitHub Action fails a pull request when quality drops beyond your tolerance.
- **Tests the judge too.** Probes check whether an LLM judge prefers longer answers or is swayed by their order.
- **RAG and agent metrics.** Citation precision and recall, nDCG, tool-call correctness, and a hard safety check.
- **Protected test data.** Datasets are versioned by content, and hidden test cases are checked for overlap with development data.

## How it works

```mermaid
flowchart LR
    T[Versioned<br/>test set] --> B[Current version]
    T --> C[New version]
    B --> S[Score each answer]
    C --> S
    S --> E[Quality drop<br/>+ confidence interval]
    E --> D{Compare with<br/>tolerance}
    D -->|clearly within| SH[Ship]
    D -->|clearly beyond| BL[Block]
    D -->|can't tell| IN[Investigate]
```

## Tech stack

**Core:** Python, Pydantic, Typer, SQLite · **Statistics:** Prediction-Powered Inference, Wilson, Wald and Hoeffding intervals, written from scratch · **Judge:** simulated, or a local model through Ollama · **CI:** GitHub Actions, pytest

## Setup

```bash
git clone https://github.com/fauzan111/Evaluation-Lab-TrustGate.git
cd Evaluation-Lab-TrustGate
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
```

**Try the gate:**

```bash
trustgate gate-ci --baseline-quality 0.95 --candidate-quality 0.60          # BLOCK
trustgate gate-ci --baseline-quality 0.90 --candidate-quality 0.90 --n 800  # SHIP
```

**Use your own scores.** Each file is a JSON list with one score from 0 to 1 per test case:

```bash
trustgate gate-ci --baseline-scores old.json --candidate-scores new.json
```

**Check the results yourself:**

```bash
trustgate label-efficiency   # the label-saving experiment
pytest -q                    # 51 tests
```

To test a real local model as the judge, see [OLLAMA.md](OLLAMA.md).

## Limits

- The headline numbers come from simulation, not from human labels.
- The hand-written benchmark has 30 cases. The larger 500-case set is synthetic.
- The groundedness check compares words, not meaning.

## Roadmap

- [x] Evaluation pipeline, judge probes, label-saving experiment, release gate, GitHub Action
- [ ] Repeat the experiment with real human labels
- [ ] Publish bias results for a real local judge
- [ ] Run the unit tests in CI
- [ ] Compare versions case by case, which needs fewer samples

## License

[MIT](LICENSE)
