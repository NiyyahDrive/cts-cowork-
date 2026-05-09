# Skill: ICT/SMC Entry — NAS100 Intraday Execution

## Wanneer deze skill actief is

Gebruik wanneer Mojo een concrete entry wil beoordelen, een sessie-profiel wil classificeren, of zijn intraday-analyse wil structureren.

---

## Pre-market Protocol (voor 9:15 ET / 15:15 CET)

Doe dit vóór elke NY-sessie:

1. **Markeer op Daily chart:** Open, High, Low, Close van de vorige dag (PDH, PDL)
2. **Markeer op 4H/1H chart:** Asia high/low (20:00–22:00 ET), London high/low (02:00–05:00 ET)
3. **Bepaal sessie-profiel:**

| Profiel             | Signalen                                              | Actie                    |
|---------------------|-------------------------------------------------------|--------------------------|
| NY Continuation     | London-trend intact, retrace naar discount/premium PDA| Trade setup zoeken       |
| NY Reversal         | London-trend gereverseerd bij HTF level, sweep van liquiditeit | Trade setup zoeken |
| Consolidation       | Barcode candles, choppy, geen richting                | **Niet handelen**        |
| Seek-and-Destroy    | Grote wicks beide kanten, geen body-close             | **Niet handelen**        |

4. **Controleer Draw on Liquidity (DOL):** Waar wil prijs naartoe? Price beweegt altijd van:
   - Liquidity → Liquidity (old high → old low)
   - Liquidity → Imbalance (FVG, OB)
   - Imbalance → Liquidity
   - Imbalance → Imbalance
   
   Als je de DOL niet kunt aanwijzen → geen trade.

5. **News-blackout check** (zie sectie hieronder)

---

## News Blackout — Hard Rules

| Dag/Event              | Regel                                             |
|------------------------|---------------------------------------------------|
| NFP-vrijdag            | Geen trades. Maandag t/m woensdag AM van NFP-week |
| CPI-dag                | Skip 8:30 release. Wacht 30 min. Beginners: skip helemaal |
| Dag vóór CPI           | **Geen trades** ("paper cut day")                 |
| FOMC-dag               | Skip AM. PM pas na 15 min na release (14:00/14:30 ET) |
| Dag na FOMC            | Skip AM                                           |
| Powell speech          | Skip AM                                           |
| Dag na bank holiday    | Skip AM                                           |
| Maandag (normaal)      | Typisch ongunstig. Wees selectief                 |

Bron: Forex Factory — filter op USD red folder voor NQ.

---

## Entry Models (gerangschikt op moeilijkheidsgraad)

### Model 1: 2022 Model (Market Structure Shift) — aanbevolen voor consistent gebruik

1. Wacht tot prijs een 15M PD-array raakt (FVG, OB)
2. Wacht op Market Structure Shift op 1M: lower high → displacement → close boven swing high (bullish) of hoger low → displacement → close onder swing low (bearish)
3. MSS moet een 1M FVG en/of OB achterlaten
4. Entry: limit op de 1M FVG/OB mean, of market na candle-sluiting
5. Stop: onder de OB-candle low of FVG-candle low
6. TP: minimaal 2R naar de volgende DOL (ideaal 3R)

### Model 2: IFVG (Inverted Fair Value Gap)

1. Eerst: 15M PD-array aangetikt (verplicht — anders trade je ruis)
2. Tegengestelde FVG op 1M doortraden EN sluiten (wick = onvoldoende)
3. Bonus: als het ook een MSS is
4. Entry: close van de IFVG-candle of limit op IFVG mean bij retest
5. Stop: boven IFVG-candle high (bullish) / eronder (bearish)
6. TP: minimaal 2R (skip als TP <2R)

**Meest voorkomende IFVG-fouten:**
- Geen 15M+ PDA aangetikt → je handelt ruis
- Geen intraday DOL → entry richting niets
- HTF DOL zit tégen je → die magneet wint

### Model 3: Turtle Soup / Top-Bottom Tick (geavanceerd)

1. Identificeer 15M OB-mean-threshold op een duidelijk Continuation- of Reversal-profiel-dag
2. Plaatst limit op de OB mean (gevoeligste niveau)
3. Vaste stop: 10–15 punten NQ
4. Vaste target: 1:3 RR
5. Optioneel: runner na break-even
6. Niet handelen op Consolidation of Seek-and-Destroy dagen

---

## OTE Filter — Golden Zone

Voor élk entry-model: de beste entries liggen in de **Optimal Trade Entry zone**.

- OTE range: **62%–79% retracement** van de displacement-leg
- Golden zone sweet-spot: **70.5%** (hoogste statistisch gewicht)
- Discount (voor buys): prijs onder 50% van de range
- Premium (voor sells): prijs boven 50% van de range

Koop **nooit in premium**, verkoop **nooit in discount**.

---

## Pad-resistentie check — verplicht

Vóór entry: controleer of het pad van entry naar TP **vrij is**.

- Zoek op 15M of 1H naar tegenliggende FVG's of OB's tussen je entry en je TP.
- Als die er zijn → High-Resistance Liquidity → skip of verlaag positiegrootte.
- Vrij pad = Low-Resistance → volledige positiegrootte.

---

## Setup E v2 — Gevalideerde Edge NQ M15

Mojo's eigen gevalideerde setup: 31 trades, 70 dagen, NQ M15.
- Winrate: 61.3%
- Profit Factor: 2.42
- Verdere versterking via: news-blackout filter, sessie-profiel classificatie, HTF DOL veto

**Verbeteringen die direct impact geven:**
1. News-blackout implementeren (test hoeveel verliezen op news-dagen vallen)
2. Consolidation/Seek-and-Destroy filter (skip die dagen)
3. HTF DOL veto: als 4H/Daily DOL boven je sell of onder je buy zit → skip

---

## Wat te vermijden

- Entry zonder 15M+ POI — je handelt ruis
- Kopen in premium / verkopen in discount
- Handelen tijdens Consolidation of Seek-and-Destroy profiel
- MSS bevestigen op een wick (moet sluiten)
- HTF DOL die tegen je in werkt
- Geforceerde analyse ("als ik er op squint lijkt het op een OB") — als je twijfelt, niet doen
- Positiegrootte opschalen na verlies uit frustratie
- Te veel trades nemen — sniper, geen machinegeweer
