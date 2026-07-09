# Cross-Market Event Analytics & Probabilistic Risk Pipeline

An automated data engineering pipeline built in Python that aggregates telemetry across multiple prediction platforms (Polymarket, Kalshi, Manifold, Metaculus) and applies Large Language Models to generate narrative-free, institutional-grade risk matrix evaluations.

## 🏗️ Architecture Blueprint
1. **Extraction Layer**: Multi-threaded request routing designed to poll raw REST endpoints.
2. **Self-Healing Safeguards**: Implements localized sandbox data fallbacks to guarantee downstream application uptime when encountering cloud-hosting network walls or Cloudflare Turnstile blocks.
3. **Data Visualization Layer**: Utilizes Seaborn and Pandas to map cross-platform liquidity metrics on a standardized scale to audit market depth and slippage risks.
4. **LLM Context Synthesis Engine**: Feeds normalized JSON data strings into Gemini using strict systemic prompt formatting constraints to eradicate qualitative bias and enforce probability-driven risk verdicts.

## 📊 Sample Pipeline Output

| Platform Source | Topic / Market Scenario | Implied Odds / Probability | Systemic Risk or Arbitrage Verdict |
| :--- | :--- | :--- | :--- |
| Kalshi | SCOTUS Case | 99% | High Conviction - Potential Arbitrage Target |
| Manifold | France Index | 67% | Thin Liquidity - Elevated Risk |
| Metaculus | Anthropic IPO | 45% | Thin Liquidity - Elevated Risk |
