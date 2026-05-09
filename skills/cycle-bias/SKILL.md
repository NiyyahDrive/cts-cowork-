# Skill: Cycle Bias — Context Lezen via CycleTrading Indicator v3

## Wanneer deze skill actief is

Gebruik deze kennis wanneer Mojo vraagt naar de huidige cycle-fase, wat een indicator-label betekent, of wanneer hij wil weten of de cyclus "bullish of bearish" is.

---

## Kern-waarheid (gevalideerd OOS, 2026-05-06)

**De cyclus als zelfstandig entry-signaal werkt NIET voor NAS100.**

- Cycle als standalone entry op NAS100: structureel negatief over 2020–2026 trending regime. Zowel 1H als 1D geven negatieve expectancy (-0.65 EXP op 1H, -0.55 EXP op 1D).
- Cycle reversal met filter op Gold: +11.78R OOS over 28 jaar, maar 2.5 trades/jaar — niet bruikbaar voor dagelijkse activiteit.
- **Conclusie: gebruik de cyclus uitsluitend als bias-context voor andere entry-methoden. Nooit als trigger.**

---

## Indicator v3 — Fase-labels en hun betekenis

| Label         | Markt-interpretatie                                 | Tradeable als entry? |
|---------------|-----------------------------------------------------|----------------------|
| ACCUMULATION  | Bodem opbouw, onzekere richting                     | ❌ Wacht op MARKUP   |
| MARKUP        | Opwaartse trend actief, vraag dominant              | ✅ Bullish context   |
| DISTRIBUTION  | Top-gebied, aanbod neemt over                       | ❌ Wacht op MARKDOWN |
| MARKDOWN      | Neerwaartse trend actief                            | ✅ Bearish context   |
| RIPE          | Late fase — mogelijke cyclus-top of -bodem nadert   | ⚠️ Verhoogde alertheid |

**RIPE + MARKDOWN** = mogelijke koopkans (cyclus-low nadert) maar GEEN trigger. Gebruik als extra confluentiepunt voor OB-confluence setup.

---

## HTF EMA Filter — VERPLICHT

De HTF EMA trend filter is essentieel. Zonder filter: 50% meer verlies in backtests.

**Regel:**
- Prijs boven Daily 50 EMA → alleen long-setups overwegen
- Prijs onder Daily 50 EMA → alleen short-setups overwegen
- Prijs rondom 50 EMA (±0.5%) → geen richting-voorkeur, verminderde kwaliteit

Controleer altijd de Daily 50 EMA voordat je een cycle-bias-label als "bullish" of "bearish" gebruikt in je analyse.

---

## Sessie-filter

De cycle-bias is het meest betrouwbaar in de window **07:00–22:00 UTC**. Buiten dit window (nacht-sessie) is de cyclus ruis — niet gebruiken voor beslissingen.

---

## Cycle als co-pilot input

De cyclus-indicator is bedoeld als een van de inputs voor de OB-confluence strategie. Het gewicht is:

1. HTF EMA richting → **dominant**
2. Daily + 4H Order Block aanwezig → **entry-conditie**
3. Cycle fase (MARKUP/MARKDOWN) → **bevestiging**
4. 1H BOS → **trigger**

Als de cycle MARKUP zegt maar de Daily 50 EMA daalt en er is geen OB — geen trade.

---

## Open vragen (nog ongetest)

- Is RIPE+MARKDOWN écht bearish, of juist een koopkans (cyclus-low nadert)? Inverse-test loopt nog.
- Recency-weighting: decayt een RIPE-label van 8 dagen geleden? Niet getest.
- Gebruik de gevalideerde bevindingen; doe geen aannames buiten deze grenzen.
