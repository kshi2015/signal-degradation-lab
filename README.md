# Signal Degradation Lab 📉

> *What happens to ad targeting when behavioral signals erode — and what are the PM decisions at each threshold?*

[![Open Notebook 1 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kshi2015/signal-degradation-lab/blob/main/notebooks/01_auction_simulator.ipynb)
[![Open Notebook 2 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kshi2015/signal-degradation-lab/blob/main/notebooks/02_signal_degradation.ipynb)
[![Open Notebook 3 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kshi2015/signal-degradation-lab/blob/main/notebooks/03_intent_recovery.ipynb)
[![Open Notebook 4 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kshi2015/signal-degradation-lab/blob/main/notebooks/04_propensity_uplift.ipynb)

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

Four notebooks, each a self-contained layer of the argument:

### [01 — Auction Simulator](notebooks/01_auction_simulator.ipynb)
Simulates a multi-advertiser ad auction using the Ad Rank mechanism (bid × quality score). Demonstrates why quality score matters more than bid size, how second-price auctions work, and what happens to auction dynamics when quality signals degrade. No dataset needed — fully synthetic.

**Key finding:** A high-QS advertiser with half the budget can outbid a low-QS competitor *and* pay less per click. When QS signals degrade (due to poor behavioral data), this advantage collapses — the auction becomes a pure bid war, which is worse for advertisers, users, and the platform.

### [02 — Signal Degradation](notebooks/02_signal_degradation.ipynb)
Trains a CTR prediction model on synthetic ad impression data with realistic behavioral + contextual features. Then progressively masks behavioral features (simulating 0% → 100% signal loss) and measures model accuracy (AUC) at each level. Runs a parallel contextual-only model as a baseline.

**Key finding:** Behavioral model AUC degrades sharply past ~50% signal loss. Contextual model holds a floor but underperforms. The gap between them is the market opportunity for first-party data solutions.

### [03 — Intent Recovery](notebooks/03_intent_recovery.ipynb)
Given heavily degraded behavioral signal, how much intent can you recover by adding back sparse first-party proxies — a single conversion event, a login signal, a purchase history flag? Models the minimum viable signal threshold and quantifies the marginal value of each signal type.

**Key finding:** A single high-quality first-party signal (e.g., a prior purchase event) recovers more AUC than restoring 30% of behavioral features. Signal *quality* matters more than signal *quantity* past a threshold — with direct implications for how advertisers should prioritize their first-party data strategy.

### [04 — Propensity & Uplift Modeling](notebooks/04_propensity_uplift.ipynb)
Builds propensity and uplift models on a synthetic A/B dataset and shows why optimizing for conversion probability (propensity) is the wrong target. Implements T-Learner and S-Learner meta-learners, evaluates with Qini curves, and measures how signal degradation affects uplift model quality — separately from its effect on propensity. Then applies the same framework to the Amazon storefront misrouting problem as an ingress targeting case study.

**Key finding:** Uplift models (which drive ROI) degrade faster under signal loss than propensity models (which drive reach). The economic impact of signal loss is systematically underestimated when evaluated only on AUC. For ingress routing, `search_ref_tag` and cart state are the highest-value signals for identifying which misrouted users benefit most from routing correction — consistent with the intent recovery findings in Notebook 3.

---

## Key Charts

| Chart | What it shows |
|---|---|
| Ad Rank vs. Bid (Notebook 1) | Why QS beats raw budget |
| Degradation Curve (Notebook 2) | Behavioral vs. contextual AUC across signal loss % |
| Signal Recovery (Notebook 3) | Marginal AUC gain per first-party signal added |
| Four Quadrants (Notebook 4) | Propensity vs. uplift — which users are actually worth targeting |
| Qini Curves (Notebook 4) | T-Learner and S-Learner vs. propensity and random baselines |
| Uplift Degradation (Notebook 4) | Qini coefficient vs. AUC under signal loss — uplift drops faster |
| Ingress Routing Uplift (Notebook 4) | Routing correction value by user type (B2B, international, consumer) |

---

## PM Implications

### From the Degradation Curve (Notebooks 2 & 3)

The degradation curve reveals three distinct zones:

**Zone 1: 0–40% signal loss** — Performance degradation is modest. Contextual + behavioral together hold up well. Standard optimization (QS improvements, better creative) compensates. *PM decision: monitor, don't panic.*

**Zone 2: 40–70% signal loss** — AUC drops meaningfully. Contextual targeting alone is insufficient for high-value audience segments. First-party data begins to differentiate advertisers who invested in it vs. those who didn't. *PM decision: build first-party data onboarding urgently; the advertisers who did this work now have a structural advantage.*

**Zone 3: 70–100% signal loss** — Behavioral model collapses to near-random. Contextual targeting becomes the ceiling. Only advertisers with strong first-party signals (CRM data, loyalty programs, logged-in user bases) can compete effectively. *PM decision: the product must offer first-party data tools as a core feature, not an add-on.*

**The insight that doesn't show up in the chart:** The advertisers who suffer most in Zone 3 are SMBs — they don't have CRM infrastructure, loyalty programs, or large logged-in user bases. This creates a concentration risk: signal loss advantages large advertisers, which reduces platform diversity and long-term health. A PM thinking about ecosystem health would prioritize tools that help SMBs compete with first-party data without requiring enterprise infrastructure.

### From the Propensity & Uplift Analysis (Notebook 4)

**Propensity targeting has a structural flaw** — it preferentially captures "Sure Things" (users who would have converted regardless) and "Sleeping Dogs" (users who convert *less* when shown an ad), while missing "Persuadables" (users who convert only because of the ad). This is not a model quality problem; it is a metric problem.

**Uplift models close this gap**, but they require holdout experiment data to train. The PM implication: investing in experimentation infrastructure (holdout groups, randomized assignment at scale) is a prerequisite for uplift-based targeting, and its ROI compounds over time as more treatment/control data accumulates.

**The hidden cost of signal loss:** Uplift model Qini coefficient degrades faster than propensity AUC under the same level of signal degradation. This means ad systems that report targeting performance using AUC are systematically underreporting the ROI impact of signal loss. The advertiser sees flat reach metrics while incremental ROAS is quietly eroding.

---

## Connection to Prior Work

This experiment mirrors a problem I worked on at Amazon: a dual-account misrouting issue where 14.3M annual user sessions were being served the wrong storefront, degrading ad/marketing relevance and causing up to 52% engagement decline.

The structural parallel is exact. In both cases:
- A user's **behavioral identity signal** (who they are, what they've done) is mismatched or unavailable
- The system falls back to **weaker contextual proxies** (what page they're on, what they searched)
- The result is **reduced targeting precision** that compounds across the funnel

At Amazon, I analyzed clickstream data to quantify misrouting impact. The solution was to understand how an ML intent model using abandoned-cart signals and search ref tags could recover user intent, and how incrementality could be measured.

Notebook 3 models the signal recovery question directly. Notebook 4 extends it to the full uplift framing: not just "can we recover intent?" but "for which users does recovering intent generate the most incremental value?" — which is the right question for prioritizing ML model investment. The answer in the Amazon ingress context: B2B buyers misrouted to the consumer storefront have the highest uplift from correct routing, and are identifiable primarily via commercial search intent signals (ref tags) and cart state — the exact signals the original analysis flagged.

---

## What I'd Build Next

1. **Auction simulation under signal loss** — connect Notebooks 1 and 2: what does the auction price distribution look like as behavioral signals erode? Does the second-price mechanism break down when QS estimates become noisy?

2. **Advertiser segmentation by signal resilience** — model which advertiser types (by size, vertical, business model) are most exposed to each zone of the degradation curve. This is the input to a PM roadmap for which tools to build first.

3. **First-party signal value calculator** — given an advertiser's existing first-party data (email list size, purchase history depth, login rate), estimate where they land on the degradation curve and what additional signals would move them most. Practical tool for advertiser onboarding conversations.

4. **X-Learner uplift model** — extend Notebook 4 with the X-Learner meta-learner, which handles imbalanced treatment/control splits more robustly and is better suited to real-world holdout experiments where treatment rates are low (5–15%).

5. **Uplift-based budget allocation** — given a fixed ad budget and a trained uplift model, compute the optimal targeting threshold that maximizes incremental conversions. This connects the Qini curve directly to a bid strategy recommendation.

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

*Built as part of exploring adtech PM problems — specifically the intersection of signal loss, intent modeling, propensity vs. uplift targeting, and the product decisions that follow from degradation thresholds.*
