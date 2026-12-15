# B portfólió – megengedő validáció (2020-tól)

**Állapot (2026-12-11):** elméleti / papírkereskedésre jelölt. Nem valódi pénzre validált.
A robusztus, 2015-től vizsgált „A” vonal (S024, S032) külön marad; ez a portfólió attól független kísérlet.

## Mi ez, és miben más

- **Kiválasztás:** azok a már tesztelt stratégiák, amelyek **2020-01-01 – 2026-12-08** között költség után
  napi-sor Sharpe ≥ 0,5-öt értek el (eseményalapúaknál ≥ 40, a többinél ≥ 150 kötéssel). 42 tesztelt
  stratégiából 11 felelt meg; a két ES-es duplikátumot (S040 ES-változata, S039 ES-változata) kihagytuk → **9 stratégia**.
  2026-12-11: **10. tag: S047 (S047 v2)**, a 16. kör alapján (2020–26 Sharpe 1,43; a nem látott
  2015–18-on 0,52; az S032-val +0,53 korreláció – lásd lent).
- **Különbség az A vonalhoz képest:** nincs 2015–2019-es kapu. A 2020–26-os időszak erősen emelkedő
  részvény- és arany-piac volt, ezért a long felé húzó stratégiák itt jobban néznek ki, mint hosszabb távon.
- **Méret a riportokban:** stratégiánként 1 micro kontraktus (MNQ / MES / MGC), Lucid-költséggel.
  A dollár-eredmények egy 50K-s számlára vonatkoznak; a quantstats-riportok erre vetítve számolnak hozamot.

## A 10 stratégia

A belépési és kilépési szabályok nem nyilvánosak.

| # | Stratégia | Piac | Kötés/hét | Forrás (jelölt #) |
|---|---|---|---|---|
| 1 | S024 | MNQ | 1,3 | S024 |
| 2 | S044 | MNQ | 2,2 | S044 |
| 3 | S032 | MNQ | 6,3 | S032 |
| 4 | S025 | MNQ | 0,5 | S025 |
| 5 | S011 | MES | 0,9 | S011 |
| 6 | S038 | MGC | 0,3 | S038 |
| 7 | S043 | MES | 0,2 | S043 |
| 8 | S040 | MNQ | 0,1 | S040 |
| 9 | S039 | MNQ | 0,4 | S039 |
| 10 | S047 | MNQ | 2,7 | S047 |

Minden pozíció ugyanazon a CME kereskedési napon belül zár (16:15 ET előtt) – a Lucid-szabálynak megfelel.

## Eredmények 2020–2026 (1 micro / stratégia, költséggel)

| Stratégia | Kötés | Nettó $ | $/kötés | Nyerő nap % | PF (napi) | Sharpe | Max DD $ | Legrosszabb nap $ | Pozitív év | Sharpe 2015–19 |
|---|---|---|---|---|
| S024 | 464 | 12 029 | 25,9 | 42 | 1,55 | 1,39 | 1 462 | −848 | 7/7 | 0,53 |
| S044 | 792 | 24 389 | 30,8 | 38 | 1,49 | 1,26 | 2 300 | −622 | 6/7 | −0,26 |
| S032 | 2 276 | 23 997 | 10,5 | 38 | 1,43 | 1,24 | 2 796 | −618 | 7/7 | 0,38 |
| S025 | 188 | 5 465 | 29,1 | 49 | 1,47 | 0,86 | 863 | −123 | 6/7 | 0,54 |
| S011 | 336 | 7 362 | 21,9 | 57 | 1,33 | 0,75 | 2 203 | −614 | 5/7 | −0,50 |
| S038 | 121 | 6 406 | 52,9 | 62 | 1,61 | 0,65 | 1 354 | −406 | 5/7 | −0,27 |
| S043 | 59 | 1 511 | 25,6 | 58 | 1,53 | 0,48* | 571 | −259 | 6/7 | 0,16 |
| S040 | 40 | 4 608 | 115,2 | 65 | 2,84 | 0,77 | 626 | −526 | 5/7 | −0,20 |
| S039 | 160 | 7 406 | 46,3 | 60 | 1,61 | 0,58 | 2 790 | −1 460 | 6/7 | 0,63 |
| S047 | 965 | 37 134 | 38,5 | 57 | 1,40 | 1,43 | 2 753 | −502 | 7/7 | 0,46 |
| *Portfólió (9 × 1 micro, S047 nélkül)* | *4 436* | *93 174* | *21,0* | *45* | *1,71* | *2,16* | *3 269* | *−1 462* | *7/7* | *0,16* |
| **Portfólió (10 × 1 micro)** | **5 401** | **130 308** | **24,1** | **46** | **1,68** | **2,19** | **4 902** | **−1 754** | **7/7** | **0,32** |

\* Az S043 bázispontban számolva 0,57 volt (ez alapján került be); dollárban 0,48 – határeset.

Éves nettó (10 stratégia): 2020: 9 590 $ · 2021: 8 984 $ · 2022: 26 108 $ · 2023: 11 283 $ · 2024: 17 753 $ ·
2025: 26 046 $ · 2026 (dec. 8-ig): 30 544 $. Átlag kb. 18 900 $/év, kb. 15 kötés/hét.
(9 stratégiával: átlag kb. 13 400 $/év, max DD 3 269 $.)

**Az S047 hatása:** az S032-val +0,53, az S044-pal +0,34 a korreláció (ugyanaz a reggeli kitörés),
ezért hozzáadva a Sharpe csak 2,16 → 2,19, a max DD viszont 3 269 → 4 902 $. Az S032 helyett: Sharpe 2,28,
max DD 3 452 $. A 10-es összetétel átmeneti: a kutatás folytatódik, a végleges lista az élesítés előtt dől el.
A Lucid-szimuláció (szorzó, átmenési esély) még a 9 stratégiás változatra vonatkozik.

**Korreláció (napi):** a 9 stratégia között szinte mindenhol 0,15 alatt; a legmagasabbak:
S044 – S032 0,37, S024 – S032 0,24, S024 – S044 0,19. A diverzifikáció ezért erős:
a portfólió Sharpe-ja (2,16) jóval magasabb bármelyik stratégiáénál.

**A legfontosabb figyelmeztetés:** ugyanez a portfólió **2015–2019-ben Sharpe 0,16-ot, öt év alatt összesen
+1 254 $-t** hozott. Hat stratégia 2015–19-ben nulla körül vagy negatív volt. A 2020–26-os eredmény tehát
egy kedvező piaci korszakra és utólagos kiválasztásra épül; élesben szinte biztosan gyengébb lesz.

## Kiegészítő ellenőrzések a B-vonalon (2026-12-13-tól kötelező)

A B-kapu (2020–26 Sharpe ≥ 0,5) után minden új B-tagra:
1. **Véletlen adatos próba** az éles kóddal: a stratégiát összekevert, nullára átlagolt perces hozamokon is lefuttatjuk,
   legalább 3 keveréssel. Feltétel: nincs következetes előny (ha véletlen adaton is nyer, a kódban hiba van, jellemzően
   előretekintés).
2. **Deflated Sharpe** a kiválasztási időszakon (2020–26), N = az addig kipróbált jelöltek száma.
   Nem kizáró kapu, de meghatározza az élő értékelés viszonyítási alapját:
   - DSR ≥ 0,8: az élő teljesítményt a backtesthez mérjük (visszalépés, ha a Sharpe a backtest felénél rosszabb);
   - DSR < 0,8: az élő viszonyítási alap a **nulla** – ha 6–12 hónap után sem egyértelműen pozitív, kikerül.

Eredmény a jelenlegi B9-re (2026-12-13, N = 42): S024 0,93 · S044 0,92 · S032 0,90 · S025 0,52 ·
S011 0,41 · S040 0,40 · S038 0,28 · S039 0,23 · S043 0,15. Véletlen adatos próba: mind a 9 rendben
(3 keverésen a portfólió Sharpe −1,27 … −1,89; az S025 véletlen adaton nem köt, így nem értékelhető).
Részletek: `docs/kutatasi_naplo.md`.

## Volatilitás-rezsim elemzés (12. kör)

Egy külső visszajelzés felvetette, hogy a 2015–19-es gyengeség a nyugodt piacból fakadhat. Eredmény:
- **Csak az S032 (S032) esetében igaz:** 2015–19-ben is erős volt a magas volatilitású harmadban (Sharpe 1,62),
  és egy előre rögzített szűrővel (a legnyugodtabb harmad kihagyva) 2015–19-ben 0,77, 2015–22-ben 1,00.
- A többieknél a régi évek gyengesége nem a nyugodt piacból jön; az S024 eleve nem volatilitásfüggő.
- A teljes portfóliót ugyanezzel a szűrővel futtatva (csak megfigyelés): 2015–19 Sharpe 0,16 → 0,81, 2020–26 2,16 → 1,70.

## Következő lépések (rövidített menetrend, 2026-12-11 döntés)

Teljes tesztidőszak **2 hét**, utána éles indulás prop-számlán (várhatóan 2027 január eleje).

1. **1. hét (dec. 11–18):** mind a 9 stratégia DryRun-ban fut Quantoweren; a replay- és az élő „dry” kötések
   összevetése a Python-referenciával (friss Databento-letöltés). Közben: közös éles megbízáskezelés megírása.
2. **2. hét (dec. 18–24):** megbízáskezelés tesztje a Quantower szimulátorán (nyitás, stop/cél, időzárás,
   16:10-es vészzárás, több stratégia egy szimbólumon egymás megbízásainak érintése nélkül).

Továbblépési feltételek (ha bármelyik nem teljesül, a teszt meghosszabbodik):
- a „dry” és a „replay” kötések a Python-referenciával egyeznek (ismert eltérés csak kontraktusváltási napokon);
- 5 kereskedési napon át nincs futási hiba vagy kimaradt nap;
- a szimulátoros teszten minden kilépéstípus lefutott, és 16:10 ET-re minden pozíció zárva volt.

**Indulási csomag és frissítések (2026-12-11 döntés):**
- Januárban a december 18-ig DryRun-ban futó **9 stratégia** indul (az S047 nélkül). A kutatás közben
  felkerülő új tagok nem tolják ki az indulást.
- **Havi frissítés** (a hónap első hétvégéje): az addig összegyűlt változások egy csomagban. Az S047 legkorábban
  a februári frissítéssel jöhet.
- Új tag feltétele: validáció + harness-paritás a Python-referenciával + **3–5 nap DryRun** (élő adatfolyam, előzmények,
  kontraktusváltás). A 2 hetes teszt egyszeri: az infrastruktúrát (Quantower, megbízáskezelés, napló) ellenőrzi.
- A portfólió **bővül, nem cserélődik.** Kikerülni csak három okból lehet: (1) a stratégia élőben elromlik
  (visszalépési szabály), (2) egy új jelölt ugyanazt az edge-et adja jobban (pl. S047 – S032), erről élő adat
  alapján döntünk, (3) elfogy egy számla kockázati kerete → új számlára kerül, vagy kisebb szorzóval fut.
- Futó evalon/fundolt számlán az összetétel nem változik; új tag csak új számla indulásakor kerül be.
- Értékelés stratégiánként (külön napló, a saját indulásától), nem számlánként.

**Visszalépés élesben (pontosítva):** rövid távon egy stratégia csak akkor kerül ki, ha a drawdownja eléri a 2020–26-os
backtest legrosszabb drawdownjának másfél–kétszeresét. Sharpe-alapú értékelés legkorábban 6 hónap / kb. 100 kötés
után (ha az élő Sharpe a backtest felénél rosszabb). Egy rossz hónap önmagában nem ok a kivételre.

## Fájlok

- Riportok (quantstats, HTML): `results/riportok/b_portfolio/` – a `00_Portfolio_9x1_micro.html` a teljes portfólió.
- Adatok: `results/b_portfolio/stats_2020_2026.csv`, `yearly_usd.csv`, `correlation.csv`.
