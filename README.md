# Algorithmic Trading Lectures 2027

**Alejandro Reynoso · AI for Finance Lab**

A guided course in algorithmic trading, from the foundations of credible research to the design of governed agentic trading systems.

## Course architecture

The course follows four stages. We begin by learning how to measure and test, acquire the tools to implement a strategy, investigate where alpha might exist, and finally examine how AI agents can contribute to a trading system under human oversight.

| Stage | Course collection | Guiding question |
| --- | --- | --- |
| 1 · Foundations | [Foundations of Modern Algorithmic Trading](https://alexdibol.github.io/foundations_algo_trading/) | Are we measuring and testing the market correctly? |
| 2 · Implementation | [QuantConnect Step by Step](https://alexdibol.github.io/quantconnect_tutorial/) | How does a decision become an order and a portfolio position? |
| 3 · Research | [AI and Algorithmic Trading Labs](https://alexdibol.github.io/algo_lab/) | Where might alpha exist, and what evidence would support it? |
| 4 · Agentic systems | [Agentic Algo Trading Systems](https://alexdibol.github.io/agentic_trading_systems/) | How can we integrate LLM agents into an auditable trading workflow? |

## 1. Foundations — Measure before you predict

Begin with the three volumes of *Foundations of Modern Algorithmic Trading* and their 25 companion Colab notebooks. Volume I develops market data, risk mathematics, causal features and realistic backtesting. Volume II introduces supervised learning, neural networks, regimes and event-driven information under chronological validation. Volume III connects forecasts to portfolios, execution, model risk, governance and AI-native systems.

The notebooks make the assumptions visible through executable experiments. Start with controlled synthetic data, inspect what was known at each decision, and test the effect of costs and changing conditions.

[Explore the foundations](https://alexdibol.github.io/foundations_algo_trading/) · [Books and notebook index](https://github.com/alexdibol/foundations_algo_trading#chapter-and-notebook-index) · [Audio class](https://drive.google.com/file/d/1D5OtVm5-law4kBKAE6SuWmG3YVoZOqrk/view?usp=sharing)

## 2. QuantConnect — Turn an idea into an executable strategy

The ten lessons in *QuantConnect Step by Step* introduce the LEAN engine, Python algorithms, data events, scheduled orders and fills. Examples progress from a single index ETF to technical indicators, CAPM, Black–Litterman, hidden Markov models, pairs and commodity futures.

Run the first backtest, inspect orders and compare decisions with actual fills. Use the tutorial’s checks for look-ahead bias, survivorship bias, overfitting and trading costs throughout the course.

[Open the tutorial](https://alexdibol.github.io/quantconnect_tutorial/) · [Python examples](https://github.com/alexdibol/quantconnect_tutorial/tree/main/code_files)

## 3. Algo Trading Labs — Look for alpha with discipline

The labs investigate financial hypotheses across equities, rates, credit, commodities, options and trading mechanics. Begin with the economic rationale and research literature, establish a transparent conventional algorithm, and then examine what machine learning and language-model assistance may add.

Use the monographs and infographics to frame each question, the Colab notebooks to explore it, and the QuantConnect implementations to inspect execution and risk. Compare results with benchmarks, account for frictions and distinguish systematic risk premia from evidence of persistent skill. Some experiments use proxies or require additional data or model access.

[Explore the labs](https://alexdibol.github.io/algo_lab/) · [Colab notebooks](https://github.com/alexdibol/algo_lab/tree/main/notebooks) · [QuantConnect implementations](https://github.com/alexdibol/algo_lab/tree/main/quantconnect)

## 4. Agentic Trading Systems — Design the complete workflow

Ask how AI can take the work further once the evidence and implementation are understood. The handbook and five market studies cover equities, oil futures, FX carry, credit and volatility. The foundational papers on trading surfaces and algorithmic contracts establish what the system observes and what each component may do.

The Colab capstones combine structured evidence, validation, regime analysis, specialized LLM agents, stress tests and audit reports. Agents interpret evidence and challenge proposals within defined mandates. Deterministic calculations, risk limits and accountable human approval retain authority.

[Explore agentic systems](https://alexdibol.github.io/agentic_trading_systems/) · [Consolidated handbook and papers](https://github.com/alexdibol/agentic_trading_systems#repository-resources) · [Audio classes](https://drive.google.com/drive/folders/1Vl6TW7BlCO-a7tkVUfatQNeTVsTjKYo-?usp=sharing)

## How to study

1. Read the relevant foundation and state the hypothesis in economic terms.
2. Run the Colab experiment and inspect the data, timing and baseline.
3. Where available, run the QuantConnect version and trace orders, costs and risk.
4. Compare conventional, machine-learning and AI-assisted approaches on consistent evidence.
5. Document limitations, stress tests and the human decisions required before deployment.

The course asks students to build a portfolio of well-researched, implementable and governed strategies. Alpha is difficult to establish. A convincing result must survive independent testing and realistic costs.

## Authorship and AI disclosure

AI tools assisted with writing, editing and coding. Alejandro Reynoso retains full editorial agency and responsibility for the design, methodology, code, judgments and final content.

## Educational scope

These materials are for research and teaching. They do not constitute investment, legal or regulatory advice or a recommendation to trade. Backtests are hypothetical and depend on assumptions. Real-capital use requires independent validation and accountable human approval.

## License and copyright

Copyright © 2026 Alejandro Reynoso.

This repository is distributed under the [MIT License](LICENSE). Linked collections retain their own notices and terms.
