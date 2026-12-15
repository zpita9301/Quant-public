# Kutatási napló – nyilvános változat

Időszak: 2026. december 10–15. A stratégiák pontos szabályai (belépés, kilépés, stop, paraméterek, időablakok)
**szándékosan nincsenek benne** – csak az, hogy milyen ötletcsaládot teszteltünk, hogyan, és mi lett az eredmény.

## Hogyan dolgozunk

- **Adat:** CME futures 1 perces adatok (ES, NQ, GC, CL, 6E), 2015-től, mikro kontraktusokkal és valós költséggel
  (csúszás + jutalék).
- **Napon belüli kereskedés:** a célplatform (Lucid prop-számla) nem enged pozíciót a 17:00–18:00 ET szünet és a hétvége
  fölött, ezért minden stratégia ugyanazon a CME kereskedési napon belül zár.
- **Előzetes rögzítés:** minden kör szabályait, paramétereit és a sikerkritériumot (kaput) a futtatás *előtt* beírjuk a
  naplóba, és egyszer futtatjuk. Utólagos „csak még egy változat” nincs – az adatbányászat elleni fő védelem.
- **Két validációs vonal:**
  - **A-vonal (szigorú):** fejlesztés 2015–2022-n, érintetlen holdout 2023–24-en, walk-forward, plató- és
    költségstressz-teszt.
  - **B-vonal (megengedő):** egyetlen előre rögzített specifikáció, kapu: 2020–2026 között napi Sharpe ≥ 0,5 és
    ≥ 150 kötés (eseményalapúnál ≥ 40). Sok változatból álló rácsnál a változatot 2015–19-en választjuk ki, és
    2020–26-on egyszer ellenőrizzük.
- **Elsődleges piac:** minden ötletnél előre rögzítjük; a rokon piac (pl. ES helyett NQ) csak tájékoztató. Utólag nem
  váltunk át a jobban kinéző piacra.

## Körök összefoglalója

| Kör | Ötletcsalád | Piac | Eredmény | Kulcsszám |
|---|---|---|---|---|
| 1 | Első gyors szűrés (4 szakirodalmi ötlet) | több | elbukott / gyenge | rövid minta, nagy bizonytalanság |
| – | Külső többlábú stratégia napon belüli lábai | NQ | 1 láb továbbvive (→ S024) | 2025–26: Sharpe 1,95 |
| – | Nyitási kitörés (külső) | NQ, ES | elbukott | ES 2015–26: Sharpe −0,34 |
| – | S025 (külső stratégia) | NQ | később a B-vonalba került | 2015–26: Sharpe 0,73 |
| – | S024 (felhasználói forrás) | NQ | **átment (A-vonal)** | 2015–26: Sharpe 1,16; walk-forward 8/9 pozitív év |
| – | S024 short tükörkép | NQ | elbukott | átlag −0,13 R |
| 16 | S016 (szakirodalom) | ES | elbukott | Sharpe −0,45 |
| 2 | 13 szakirodalmi jelölt (S001–S023) | több | mind elbukott | legjobb: 0,39 |
| 3 | Esemény- és naptárhatások (S009, S010, S015, S019, S020) | ES | mind elbukott | S040 (ES): −0,18 |
| 4 | S026–S028 (szakirodalom) | GC, CL, 6E | mind elbukott | bruttóban is ~0 vagy negatív |
| 5 | S031; S032 (szakirodalom alapján) | ES, NQ | S031 határeset; **S032 átment (A)** | S032 holdout 2023–24: Sharpe 1,81 |
| WF | Walk-forward a két nyertesre | NQ | mindkettő átment | OOS Sharpe 1,20–1,39 |
| 6 | A két nyertes más piacokon | GC, CL, 6E | mind elbukott | mindkét edge NQ-specifikus |
| 7 | S037 (külső) | 6E | elbukott | bruttó minta van, a költség megeszi |
| 8 | S038 (külső) | GC | elbukott (A), később B-vonal | a szerző által nem látott 2015–18: PF 0,99 |
| 9 | Session-en belüli éjszakai változatok | ES, GC | elbukott | S040: 0,48 |
| 10 | S043 (külső forrás) | ES | elbukott (A), később B-vonal | 2015–22: 0,22 |
| 11 | S044 (külső) | NQ | elbukott (A), később B-vonal | nem látott 2015–18: PF 1,04 |
| – | **Döntés:** B-portfólió megengedő validációval, külön vonalként | | 9 stratégia | 2020–26 Sharpe 2,16 |
| 12 | Volatilitás-rezsim a B-n | | csak az S032 volatilitásfüggő | |
| 13 | S045 (külső) | GC, ES, NQ | elbukott | a 2025–26-os eredmény 2015–24-ben nem létezik |
| 14–15 | S046 (külső) | GC | elbukott | a bruttó R is negatív |
| 16 | S047 (külső) | NQ | határeset, tartalék | 2015–18: 0,52; az S032-szal +0,53 korreláció |
| 17 | B-szabályok más piacokon (C-keresés) | ES, CL, GC, 6E | 7/8 elbukott, S044 GC határeset | GC 2020–26: 0,56 |
| 18 | S050–S052 (szakirodalom) | 4 piac | mind elbukott | |
| 19–21 | S053–S055 (FVG-család), 3 120 változat | NQ, ES | elbukott | legjobb fejlesztési 0,83 → ellenőrzés −0,28 |
| BE | Breakeven-változatok a B-n | | nem ad hozzá edge-et | max DD −20%, hozam −15–20% |
| 22 | Külső stratégiagyűjtemények (S056–S059) | GC, ES, NQ | mind elbukott | S059 NQ: 0,63 → −0,52 |
| 23–24 | S060–S061 (külső stílus) | GC, CL, 6E | elbukott | arany: 0,58 → −0,52 |
| 25 | S062–S063 (szakirodalom) | ES, NQ | elbukott | S063: 0,45 / 0,18 |
| 26 | Más quant kereskedők ötletei (S064, S065, S066) | ES, NQ | **S065 átment (B)** | 2020–26: 0,69 |
| 27 | S067 (felhasználói ötlet) | NQ | **átment (B)** | 2020–26: 1,24 |
| 28 | S068 (felhasználói forrás) | GC | Lucid-változat határeset | eredeti 2020–26: 0,97, 2015–19: −0,87 |
| V | Validációs ellenőrzés a B9-en: véletlen adatos próba és deflated Sharpe | | nincs kódhiba; a 3 legerősebb tag valószínűleg valódi | DSR (N = 42): S024 0,93, S044 0,92, S032 0,90; a 6 kisebb tag 0,15–0,52 |
| 29 | Külső tanulmányok (S069–S074) | NQ | 5/6 átment (B), a B9-be egyik sem | legjobb 2020–26: 1,11 (DSR 68%), de a nyereség fele egyetlen évből |
| 30–31 | S075–S076 (külső statisztika alapján), szűrős és sávos változatok | NQ | mind elbukott, a család lezárva | a 93%-os „retest-arány” véletlen bolyongáson is 96–97% – mechanikus |
| 32 | S077, S078 (szakirodalom, teljes 6E költséggel) | 6E | elbukott | az európai láb bruttóban valós (1,65 / 0,76), a költség elviszi |
| 33 | S079 (külső) | GC | határeset, nem jelölt | eltolt órás bárokkal 2020–26: −0,13; véletlen adaton is elérhető |
| 34 | S080 (külső) | GC | **átment (B)**, C-jelölt | 2020–26: 1,28; DSR 89%; korr. a B9-cel 0,01 |
| 35 | S081 (külső) | GC | elbukott | 2015–19: −1,27, 2026: negatív |
| 36 | S082 (külső) | NQ | átment (B), gyenge C-jelölt | 2015–19: −0,92, 2020–26: 1,00 |
| PK | Portfólió-összeállítás keresése 19, majd 21 jelöltből | | a keresett összeállítás a nem látott időszakon összeomlik; a B9 marad | a kiválasztáson jobb, a nem látott 2024–26-on jóval rosszabb |
| 37 | S083–S084 (statisztikai modellek, felhasználói forrás) | NQ | S083 elbukott; S084 csak megfigyelés | S083 2015–19: −2,14, 2020–26: −0,24 |
| 38 | S085 (belépési szűrő) a B9-ben | NQ | nincs hasznos szűrő | S032: 1,18 → 1,15 |
| CR | Független újraimplementálás (clean-room) a B9-re, csak a szabályleírásból | | kódszinten nincs eltérés | napi P&L korreláció 0,98–1,00; 2020–26 Sharpe 2,16 vs. 2,14 |
| OOS | Ál-OOS és görgetett kiválasztás (2026 mint nem látott év; 2021–26 évenként, 74 jelölt, túlélési torzítás nélkül) | | a kapu rangsorol, de a jövőbeli nyerteseket nem különíti el | függetlenül rögzített szabályok OOS: 0,24–0,44; a B9 magja OOS: 1,3–1,4 |
| GR | Gördülő újraoptimalizálás 2021-től (paraméterek, tagok ki-be kapcsolása) | NQ | nem jobb a fix paramétereknél | B9 2021–26: fix 2,11, gördülő 2,05–2,11 |
| 2021 | „2021 januárja”: portfólió a 2021-ben ismert ötletekből, ugyanazzal a folyamattal | több | a következő 6 év gyenge lett volna | 2021–26 Sharpe 0,37 |
| 39–42 | Egy külső forrás 58 egyértelmű, napon belüli stratégiája, a leírásból újraírva, hangolás nélkül | NQ, ES, GC | **31 átment (B)**, 27 elbukott | DSR ≥ 95%: S136, S099, S194a, S112, S145 |
| 43 | A B9 és a régebbi tartalékok újramérése a mai B-mércével | | az S038 kevés kötés miatt kiesik, 2 régi tartalék elbukik | összesen 2 szigorúan és 47 megengedően validált stratégia |
| 45 | A legerősebb NQ-stratégiák átvitele más piacokra (80 próba, újrahangolás nélkül) | ES, GC, CL, 6E | 14/80 átment, de a DSR mindegyiknél ≤ 61% | átlagos Sharpe: ES 0,53, GC −0,07, CL −0,38, 6E −2,06 |
| 46 | S208 (külső ötlet), 4 előre rögzített változat | NQ | 1 változat átment (B), DSR 62% → tartalék | 2015–19: 1,00, 2020–26: 1,20 |
| 47 | Ugyanennek validált paraméter-felülvizsgálata (IS/OOS, walk-forward) | NQ | hozamban nincs igazolt javulás, a farok-kockázat kisebb | OOS 1,76 vs. 1,72 (p = 0,79); walk-forward rosszabb |
| 48–49 | Ugyanez más piacokon, változatlanul és piaconként hangolva | ES, GC, CL, 6E | egyik sem fogadható el | GC: fejlesztés 1,02 → ellenőrzés −0,03 |
| 50 | Az A portfólió 14 tagjának validált paraméter-felülvizsgálata (354 próba) | NQ | 1 elfogadott módosítás (S024), 1 kockázatcsökkentő változat (S067) | walk-forward 13/14 tagnál rosszabb a fix paraméternél |
| P | Új portfólió-összeállítások (C: S024 + S032; B47: 7 tag; kezdő portfólió; A: 14 tag) | | a kiválasztás prop-szimuláción alapul, részletei nem nyilvánosak | |

Összesen kb. 135 ötletcsalád és több ezer változat; a 43. kör szerinti újramérés után 2 felel meg a szigorú és 47 a megengedő mércének.

## Tanulságok

1. **A legtöbb publikált napon belüli hatás a mi időszakunkban (2015–2026) és mikro költséggel nem létezik.** Sokszor
   már költség nélkül (bruttóban) is nulla.
2. **A 2020–26-os időszak kedvező volt** (erős részvény- és aranypiac). A B-portfólió 2015–19-ben Sharpe 0,16-ot hozott,
   2020–26-ban 2,16-ot – élesben szinte biztosan gyengébb lesz a backtestnél.
3. **Az edge-ek piacspecifikusak.** A két legerősebb (S024, S032) csak NQ-n működik.
4. **Sok változatból kiválasztani veszélyes:** az FVG-rács legjobb változata a fejlesztésen 0,83, az ellenőrzésen −0,28.
5. **Prop-számlán a Sharpe nem minden.** A napon belüli legmélyebb pont és a veszteséghatár (MLL) aránya dönt.
6. **A ritkán kötő stratégiák zajból is szépek lehetnek.** Évi 10–25 kötésnél tiszta véletlen adat is ad 0,5–0,8-as
   Sharpe-ot, ezért minden új jelöltet véletlen adaton és deflated Sharpe-pal is ellenőrzünk.
7. **A portfólió összeállítását sem szabad optimalizálni.** A sok jelöltből keresett összeállítás a kiválasztási
   időszakon kétszer jobbnak látszott, a nem látott időszakon jóval rosszabbul teljesített.
8. **A kiválasztási folyamat sem véd a jövőbe látás ellen.** Ugyanez a folyamat a 2021 elején ismert ötletekből
   2021–26-ra 0,37-es Sharpe-ot adott volna; a tőlünk függetlenül rögzített szabályok OOS-ban 0,24–0,44-et hoztak.
   A mai portfóliók erejének jelentős része olyan ötletekből jön, amelyeket a 2021–26-os adat ismeretében találtunk.
9. **A paraméter-hangolás itt zajt követ.** A walk-forward újraoptimalizálás 14 tagból 13-nál rosszabb, mint a fix
   paraméter, és a piaconkénti hangolás is túlillesztett (GC: 1,02 → −0,03).
