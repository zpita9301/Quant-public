# Használható külső eszközök

Külső repók és könyvtárak, amelyeket átnéztünk, és később hasznosak lehetnek. Felvétel: 2026-12-11.
Forrás: egy külső, 20 repós lista. Ami nincs itt, azt átnéztük és elvetettük (lásd lent).

## Használatra javasolt

| Eszköz | Mire jó nálunk | Mikor | Link |
|---|---|---|---|
| quantstats | Egységes riport egy hozamsorból: Sharpe, drawdown-görbe, havi hőtérkép, legrosszabb időszakok. A validációs riportok kiegészítése. | Bármikor (kis munka) | https://github.com/ranaroussi/quantstats |
| QuantConnect MCP | Második, független backtest-motor: egy átment stratégiát egy teljesen más motoron is lefuttatunk (paritásteszt). A felhőben további piacok adata is elérhető lehet (pl. ZN) – ellenőrizni kell. | Az S024 élesítése előtt | https://github.com/QuantConnect/mcp-server |
| TA-Lib (Python) | Szabványos indikátor-definíciók (RSI, ATR stb.), hogy egy TradingView/Pine stratégia pontosan reprodukálható legyen. | Ha Pine-ból hozott stratégiát tesztelünk | https://github.com/TA-Lib/ta-lib-python |
| Machine Learning for Trading (S. Jansen) | Tanulóanyag kóddal: adatok, faktorok, backtest, élő végrehajtás. | Tanuláshoz | https://github.com/stefan-jansen/machine-learning-for-trading |

| RoboQuant (roboquant.dev) | Lehetséges végrehajtási út: TradingView-riasztás → Tradovate, több prop-számlára. A felhasználó hozott hozzá egy kész S024-implementációt (`.rq`, Rust, nem lefordított, nem backtestelt). | Végrehajtási fázis (Lucid Tradovate-számlával) | https://roboquant.dev |

## Átvett ötlet (nem eszköz)

- **„Bika–medve vita” (TradingAgents):** egy átment stratégiát egy külön, a fejlesztést nem látó ellenőrző
  ügynök próbál megcáfolni, mielőtt élesbe kerülne. A validáció utolsó lépéseként alkalmazzuk.
  Forrás: https://github.com/TauricResearch/TradingAgents

## Átnézve, elvetve

| Eszköz | Miért nem |
|---|---|
| TradingAgents, ai-hedge-fund, Vibe-Trading, FinRobot, dexter, FinRL-X | LLM-ügynökök, főleg részvényekre, napi/fundamentális alapon; nem napon belüli futures-re. Az LLM-döntések backtestje megbízhatatlan (a modell a tanítóadatból ismeri a múltat). |
| ai-trading-strategy-agents | Gépi ötletgenerátor; a backtest záróár → következő nyitó, tehát éjszakai tartás; gyenge kapuk (≥ 20 trade, DD ≤ 35%); csak szintetikus eredmény. |
| MIT-trader-skill, AI Agent Lens, Mathematical Indicator | A poszt szerzőjének promóciója; a skill a szerző GitHub-profilján nem található. |
| timesfm | Idősor-előrejelző alapmodell; percenkénti futures-hozamon nincs kimutatott edge. |
| edgartools, alphalens-reloaded | Részvény-specifikus (SEC-bejelentések, keresztmetszeti faktorok). |
| backtesting.py | A saját keretünk és a NautilusTrader lefedi. |
| hyperliquid-python-sdk, ib_async | Kriptótőzsde, illetve Interactive Brokers; a Lucidhoz / MyFundedFutures-höz nem csatlakozik. |
