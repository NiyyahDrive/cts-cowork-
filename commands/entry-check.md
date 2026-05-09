# /cycle-trading:entry-check

## Beschrijving

Realtime entry-verificatie. Gebruik dit commando wanneer Mojo een potentiële setup ziet en wil weten of hij mag ingaan. Checkt alle condities van de gevalideerde OB-confluence edge en ICT/SMC entry-modellen.

---

## Uitvoering

Vraag Mojo voor de volgende input (als hij ze niet spontaan geeft):

1. **Asset** (NAS100, Gold, EURUSD, etc.)
2. **Richting** (Long of Short)
3. **Huidig prijsniveau**
4. **Welk setup-type?**
   - OB Confluence (Daily/4H OB + 1H BOS)
   - ICT 2022 Model (15M PDA + 1M MSS)
   - IFVG
   - Turtle Soup (15M OB limit order)
   - Option C (London Sweep / PDH-PDL retest / NY Imbalance)
5. **Stop loss niveau** (in punten of prijs)
6. **Target (TP) niveau** (in punten of prijs)
7. **Daily 50 EMA** — prijs erboven of eronder?
8. **Sessie-profiel vandaag** (Continuation / Reversal / Consolidation / Seek-and-Destroy)

---

## Verificatie Checklist

Loop elk punt door en geef een ✅ of ❌:

### A. Hard Blocks (één ❌ = geen trade)

```
☐ Geen news blackout actief?
   (NFP-dag, CPI-dag, FOMC-dag, dag-vóór-CPI, dag-na-FOMC)
   
☐ Sessie-profiel = Continuation of Reversal?
   (Consolidation of Seek-and-Destroy → STOP hier)

☐ HTF EMA richting klopt met trade-richting?
   (Long boven Daily 50 EMA; Short eronder)

☐ Intraday DOL identificeerbaar?
   (Waar wil prijs naartoe? Naam het niveau.)
```

### B. Setup Kwaliteit (beoordeel per type)

**Voor OB Confluence:**
```
☐ Daily OB aanwezig op of nabij huidig prijsniveau?
☐ 4H OB overlapt met Daily OB? (A+ als ja — D∩4H subset)
☐ 1H BOS bevestigd richting van trade?
☐ RR ≥ 3:1?
☐ Cycle fase ondersteunt richting? (MARKUP voor long, MARKDOWN voor short)
```

**Voor ICT 2022 Model:**
```
☐ 15M PD-array (FVG of OB) aangetikt?
☐ 1M MSS gevormd (displacement + close boven/onder swing)?
☐ Entry in discount (long) of premium (short)?
☐ OTE 62–79% retracement? Golden zone 70.5%?
☐ RR ≥ 2:1?
```

**Voor Turtle Soup:**
```
☐ Duidelijk Continuation of Reversal profiel?
☐ 15M OB mean-threshold geïdentificeerd?
☐ Stop maximaal 10–15 punten?
☐ Target 1:3 RR?
```

### C. Pad Check (altijd)
```
☐ Geen tegenliggende HTF FVG/OB tussen entry en TP?
   (Low-resistance pad → volledige size)
   (High-resistance pad → verlaag size of skip)
```

### D. Risk Check
```
☐ Dagbudget nog beschikbaar? (max 1% per dag)
☐ Is dit na een verlies? (zo ja → halve positiegrootte)
☐ Stop level in punten: ___
☐ Positiegrootte berekend: ___ lot / ___ micro's
☐ Risico in EUR: ___
```

---

## Output

Geef een van de drie uitkomsten:

**GROEN — Trade mag:**
"Alle condities voldaan. [Setup type], [richting] op [asset]. Stop: [niveau], TP: [niveau], Size: [lot]. RR: [X]:1. Vergeet stop in de markt te zetten."

**GEEL — Trade met voorbehoud:**
"Setup is [X/Y condities] groen maar [conditie] ontbreekt. Kan tradeable zijn op eigen discretie, maar dit is buiten de gevalideerde parameters. Risico maximaal [halve size]."

**ROOD — Geen trade:**
"Hard block aanwezig: [reden]. Geen trade. [Wat te doen in plaats daarvan.]"

---

## Toon

Snel en direct. Mojo beslist zelf — jij geeft de objectieve check, geen overtuiging.
