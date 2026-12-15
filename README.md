# Quant futures kutatás – nyilvános változat

Egy napon belüli CME futures stratégiaportfólió kutatási anyaga, prop-számlán (Lucid Trading) való futtatáshoz.
**A stratégiák szabályai és kódja nem nyilvánosak**; ez a repó a módszertant, a kutatási naplót, és az eredményeket mutatja be.

## Mi található itt

| Hely | Tartalom |
|---|---|
| `docs/kutatasi_naplo.md` | **Itt érdemes kezdeni.** A módszertan, mind az 50 kutatási kör eredménye és a tanulságok. |
| `docs/portfolio_b.md` | A 9 (+1) stratégiás B-portfólió eredményei 2020–2026, korrelációk, figyelmeztetések. |
| `docs/jeloltek.md` | A vizsgált stratégiajelöltek listája forrásokkal (szakcikkek, külső ötletek). |
| `docs/eszkozok.md` | Átnézett külső eszközök és könyvtárak. |
| `results/riportok/` | Quantstats HTML-riportok (stratégiánként és a portfólióra). Böngészőben megnyitható. |
| `results/b_portfolio/` | Éves eredmények, statisztikák, korrelációs mátrix. |

## Módszertan röviden

1. **Ötlet → előzetes rögzítés:** a szabályokat és a sikerkritériumot a futtatás előtt leírjuk.
2. **Egyetlen futtatás** valós költséggel (csúszás + jutalék), mikro kontraktusokkal.
3. **Két mérce:** szigorú (2015–22 fejlesztés, érintetlen 2023–24 holdout, walk-forward) és megengedő
   (2020–26 Sharpe ≥ 0,5, elég kötéssel).
4. **Prop-szimuláció:** a portfóliót a prop-cég szabályai szerint is ellenőrizzük (ennek részletei nem nyilvánosak).

## Amire figyelni kell

- Ez kutatás, nem befektetési tanács. A backtest a múltat írja le; élesben a hozam várhatóan jóval kisebb.
- A 2020–26-os időszak kedvező volt; ugyanez a portfólió 2015–19-ben alig hozott valamit.
- Az adatok (Databento 1 perces futures) licenc miatt nincsenek a repóban.
