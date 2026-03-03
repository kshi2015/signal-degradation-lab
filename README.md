# Signal Degradation Lab 📉

> *What happens to ad targeting when behavioral signals erode — and what are the PM decisions at each threshold?*

[![Open Notebook 1 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kshi2015/signal-degradation-lab/blob/main/notebooks/01_auction_simulator.ipynb)
[![Open Notebook 2 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kshi2015/signal-degradation-lab/blob/main/notebooks/02_signal_degradation.ipynb)
[![Open Notebook 3 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kshi2015/signal-degradation-lab/blob/main/notebooks/03_intent_recovery.ipynb)

---

## The Problem

Ad systems are built on behavioral signals — the trail of clicks, searches, and visits that tell a system what a user intends to do next. These signals power targeting, bidding, and relevance scoring. They are also disappearing.

Third-party cookie deprecation, device-level privacy restrictions, and consent frameworks are progressively eroding the behavioral data that ad systems depend on. The industry response — contextual targeting, first-party data, probabilistic modeling — each recovers *some* signal but not all. The PM question isn't "will signal loss hurt performance?" (it will). The PM question is: **at what degradation threshold does targeting become economically unviable, and what product decisions follow from that threshold?**

This repo builds the experiment to answer that question.

---

## The Mental Model

```
Full Signal World                     Degraded Signal World
─────────────────────                 ─────────────────────────────
User browses running shoes ──────────► User visits a running page
User adds to cart          ──────────► (cart signal gone — 3P cookie)
User returns 3 days later  ──────────► User returns (identity unknown)
System bids $3.50 (high    ──────────► System bids $1.20 (contextual
  confidence, past intent)               only, no history)

Result: correct ad, high CTR          Result: generic ad, lower CTR
        advertiser pays fair CPC               advertiser over/underpays
```

**Behavioral targeting** uses who the user is (history, identity, past behavior).
**Contextual targeting** uses where the user is (page content, query, time, device).

Signal loss forces a shift from left to right. The question is how much precision you lose at each step — and whether first-party data can close the gap.

---

## The Experiment

Three notebooks, each a self-contained layer of the argument:

### [01 — Auction Simulator](notebooks/01_auction_simulator.ipynb)
Simulates a multi-advertiser ad auction using the Ad Rank mechanism (bid × quality score). Demonstrates why quality score matters more than bid size, how second-price auctions work, and what happens to auction dynamics when quality signals degrade. No dataset needed — fully synthetic.

**Key finding:** A high-QS advertiser with half the budget can outbid a low-QS competitor *and* pay less per click. When QS signals degrade (due to poor behavioral data), this advantage collapses — the auction becomes a pure bid war, which is worse for advertisers, users, and the platform.

### [02 — Signal Degradation](notebooks/02_signal_degradation.ipynb)
Trains a CTR prediction model on synthetic ad impression data with realistic behavioral + contextual features. Then progressively masks behavioral features (simulating 0% → 100% signal loss) and measures model accuracy (AUC) at each level. Runs a parallel contextual-only model as a baseline.

**Key finding:** Behavioral model AUC degrades sharply past ~50% signal loss. Contextual model holds a floor but underperforms. The gap between them is the market opportunity for first-party data solutions.

### [03 — Intent Recovery](notebooks/03_intent_recovery.ipynb)
Given heavily degraded behavioral signal, how much intent can you recover by adding back sparse first-party proxies — a single conversion event, a login signal, a purchase history flag? Models the minimum viable signal threshold and quantifies the marginal value of each signal type.

**Key finding:** A single high-quality first-party signal (e.g., a prior purchase event) recovers more AUC than restoring 30% of behavioral features. Signal *quality* matters more than signal *quantity* past a threshold — with direct implications for how advertisers should prioritize their first-party data strategy.

---

## Key Charts

| Chart | What it shows |
|---|---|
| Ad Rank vs. Bid (Notebook 1) | Why QS beats raw budget |
| Degradation Curve (Notebook 2) | Behavioral vs. contextual AUC across signal loss % |
| Signal Recovery (Notebook 3) | Marginal AUC gain per first-party signal added |

---

## PM Implications

The degradation curve reveals three distinct zones:

**Zone 1: 0–40% signal loss** — Performance degradation is modest. Contextual + behavioral together hold up well. Standard optimization (QS improvements, better creative) compensates. *PM decision: monitor, don't panic.*

**Zone 2: 40–70% signal loss** — AUC drops meaningfully. Contextual targeting alone is insufficient for high-value audience segments. First-party data begins to differentiate advertisers who invested in it vs. those who didn't. *PM decision: build first-party data onboarding urgently; the advertisers who did this work now have a structural advantage.*

**Zone 3: 70–100% signal loss** — Behavioral model collapses to near-random. Contextual targeting becomes the ceiling. Only advertisers with strong first-party signals (CRM data, loyalty programs, logged-in user bases) can compete effectively. *PM decision: the product must offer first-party data tools as a core feature, not an add-on.*

**The insight that doesn't show up in the chart:** The advertisers who suffer most in Zone 3 are SMBs — they don't have CRM infrastructure, loyalty programs, or large logged-in user bases. This creates a concentration risk: signal loss advantages large advertisers, which reduces platform diversity and long-term health. A PM thinking about ecosystem health would prioritize tools that help SMBs compete with first-party data without requiring enterprise infrastructure.

---

## Connection to Prior Work

This experiment mirrors a problem I worked on at Amazon: a dual-account misrouting issue where 14.3M annual user sessions were being served the wrong storefront, degrading ad/marketing relevance and causing up to 52% engagement decline.

The structural parallel is exact. In both cases:
- A user's **behavioral identity signal** (who they are, what they've done) is mismatched or unavailable
- The system falls back to **weaker contextual proxies** (what page they're on, what they searched)
- The result is **reduced targeting precision** that compounds across the funnel

At Amazon, I built clickstream measurement from scratch to quantify misrouting impact, scoped an ML intent model using abandoned-cart signals and search ref tags to recover user intent, and defined incrementality guardrails to validate lift from improved routing.

The intent recovery work in Notebook 3 is a direct extension of that problem — what's the minimum viable signal needed to recover useful intent, and what's the marginal value of each signal type? The answer has the same shape in both contexts.

---

## What I'd Build Next

1. **Auction simulation under signal loss** — connect Notebooks 1 and 2: what does the auction price distribution look like as behavioral signals erode? Does the second-price mechanism break down when QS estimates become noisy?

2. **Advertiser segmentation by signal resilience** — model which advertiser types (by size, vertical, business model) are most exposed to each zone of the degradation curve. This is the input to a PM roadmap for which tools to build first.

3. **First-party signal value calculator** — given an advertiser's existing first-party data (email list size, purchase history depth, login rate), estimate where they land on the degradation curve and what additional signals would move them most. Practical tool for advertiser onboarding conversations.

---

## Stack

- Python 3.10+
- `numpy`, `pandas` — data generation and manipulation
- `scikit-learn` — logistic regression, gradient boosting, AUC metrics
- `matplotlib`, `seaborn` — visualization
- `jupyter` — notebooks

All notebooks run in **Google Colab** with zero setup — click the badge at the top of each notebook.

---

## Running Locally

```bash
git clone https://github.com/kshi2015/signal-degradation-lab
cd signal-degradation-lab
pip install -r requirements.txt
jupyter notebook
```

---

*Built as part of exploring adtech PM problems — specifically the intersection of signal loss, intent modeling, and the product decisions that follow from degradation thresholds.*
