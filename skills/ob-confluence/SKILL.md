# Skill: OB Confluence — De Gevalideerde Kern-Edge

## Wanneer deze skill actief is

Gebruik wanneer Mojo vraagt of een setup A+ is, of een Order Block geldig is, of wanneer hij een entry wil toetsen aan de gevalideerde strategie.

---

## Gevalideerde Edge (OOS, 2026-05-06 — backtest_ob_confluence.mjs)

**OB Confluence v1:**
- Conditie: cycle bias + Daily ∪ 4H Order Block at price + 1H BOS bonus + 3R target
- Resultaat: **+8.31R / +0.24R expectancy / 47% WR over 34 trades** (Gold + EURUSD)
- Max drawdown: 5.4%
- Frequentie: ~22 trades/jaar — te laag als enige strategie, combineer met Option C entries

**D∩4H overlap subset (sterkste subset):**
- Zowel Daily als 4H OB overlappen op hetzelfde prijsgebied
- Resultaat: 3/3 winners (+5.66R) — klein sample maar consistent
- Dit is het A+ criterium — geef voorkeur aan deze confluentiepunten

---

## Order Block definitie

Een Order Block is de **laatste tegengestelde candle vóór een krachtige beweging met BOS**.

**Bullish OB:** laatste bearish candle vóór een bullish impulse die een swing high breekt.
**Bearish OB:** laatste bullish candle vóór een bearish impulse die een swing low breekt.

### Wat maakt een OB valide?
1. Er moet een Break of Structure (BOS) zijn na de OB-candle — beweging zonder structuurbreuk = geen echte OB.
2. De impulse-candle moet substantieel zijn: idealiter ≥ 1.5× ATR.
3. Prijs moet voor het eerst terugkomen naar de OB (eerste retest is de schoonste).

### OB invalidatie
- Prijs **sluit** door de OB heen (wick door = niet geïnvalideerd, sluiting door = geïnvalideerd).
- Na 1 volledige retest + bounce: OB mag als "gedeeltelijk gebruikt" worden beschouwd. Tweede retest = lagere kwaliteit.

---

## Multi-TF Stack Protocol

**Stap 1 — Daily OB identificeren:**
- Zoek op Daily chart de meest recente bullish OB die nog niet geïnvalideerd is
- Noteer het prijsbereik (open t/m close van de OB-candle)
- Is prijs er nu in? → potentieel entry-gebied

**Stap 2 — 4H OB confirmeren:**
- Zoom in op 4H chart. Is er een 4H OB die overlapt met de Daily OB?
- D∩4H overlap → A+ kwaliteit (voorkeur)
- D zonder 4H overlap → standaard kwaliteit (tradeable, 47% WR)
- Geen Daily OB maar alleen 4H OB → sub-A+ (niet backtested met positief resultaat)

**Stap 3 — HTF EMA check:**
- Daily 50 EMA: prijs erboven? → alleen long OB's
- Daily 50 EMA: prijs eronder? → alleen short OB's

**Stap 4 — 1H BOS als trigger:**
- Na aanraking van de OB op Daily/4H niveau
- Wacht op Break of Structure op 1H chart boven de vorige swing high (bullish) of onder swing low (bearish)
- BOS = bevestiging dat buyers/sellers actief zijn op het OB-niveau

**Stap 5 — Entry en targets:**
- Entry: marktorder na 1H BOS-candle sluit, of limit order op 50% van de OB (OB mean)
- Stop Loss: onder de OB-candle low (bullish) / boven OB-candle high (bearish)
- Target: 3R (gevalideerde RR — gebruik geen lagere RR dan 3)

---

## Waarom RR 3 en niet minder

Gevalideerd: RR 1 met cycle-reversal is structureel verliezend. RR 3 + HTF filter geeft de enige positieve OOS-resultaten. Neem geen OB-confluence setup aan met een target onder 3R.

---

## Frequency en combinatie

22 trades/jaar is te weinig voor dagelijkse trading. Combineer met:
- **London Liquidity Sweep** (Option C)
- **PDH/PDL retest** (Option C)
- **NY Open Imbalance** (Option C)

Deze zijn gedesigned maar nog niet gebacktest. Gebruik OB-confluence als anker (A+ kwaliteit); Option C als volume-aanvulling.
