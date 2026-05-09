# /cycle-trading:trade-log

## Beschrijving

Gestructureerd trade-log commando. Gebruik direct na het plaatsen van een order (entry) of na het sluiten van een trade (exit). Geeft een geformatteerde log-entry die Mojo in zijn journal kan plakken.

---

## Uitvoering

### Bij Entry

Vraag of accepteer de volgende velden:

```
Asset:          [NAS100 / EURUSD / XAUUSD / etc.]
Richting:       [Long / Short]
Datum + Tijd:   [YYYY-MM-DD HH:MM UTC]
Entry prijs:    [X]
Stop Loss:      [X]  → [X punten risico]
TP1:            [X]  → [20% van positie]
TP2:            [X]  → [30% van positie]
TP3:            [X]  → [50% of runner]
Positiegrootte: [X lot]
Risico EUR:     €[X]
RR gepland:     1:[X]

Setup type:     [OB Confluence / ICT 2022 / IFVG / Turtle Soup / Option C]
Sessie profiel: [NY Continuation / NY Reversal]
HTF EMA:        [Long boven / Short onder]
Cycle fase:     [MARKUP / MARKDOWN / RIPE / etc.]
OB niveau:      [Daily + 4H overlap / Daily only / 4H only]
1H BOS:         [Ja / Nee]
DOL target:     [Beschrijving van waar prijs naartoe wil]

Notes:          [Vrij veld — wat zag je op het chart?]
```

**Output:** geformatteerd log-blok klaar om te plakken.

---

### Bij Exit (Trade Sluiten)

Vraag of accepteer:

```
Exit reden:     [TP1 / TP2 / TP3 / SL Hit / Manueel (met reden)]
Exit prijs:     [X]
Exit tijd:      [HH:MM UTC]
P&L:            +/- €[X]  (of +/- [X]R)
Actual RR:      1:[X]
```

**Post-trade review (Tom-stijl, kort):**
- Wat werkte?
- Wat had beter gekund?
- Regels gevolgd? Ja/Nee
- Emotie score 1–5?

---

## Output Format

### Entry Log
```
═══════════════════════════════════════════
TRADE LOG — ENTRY
═══════════════════════════════════════════
Datum/Tijd:    [YYYY-MM-DD HH:MM UTC]
Asset:         [X]        Richting: [Long/Short]
Setup:         [type]
Sessie:        [Continuation/Reversal]

LEVELS:
  Entry:       [X]
  Stop Loss:   [X]  (-[X] pts)
  TP1 (20%):   [X]  (+[X] pts) 1:[X]R
  TP2 (30%):   [X]  (+[X] pts) 1:[X]R
  TP3 (50%):   [X]  (+[X] pts) 1:[X]R

POSITIE:
  Lot size:    [X]
  Risico:      €[X]  ([X]% van account)

CONTEXT:
  HTF EMA:     [boven/onder]
  Cycle:       [fase]
  OB quality:  [D∩4H / D / 4H]
  1H BOS:      [ja/nee]
  DOL:         [beschrijving]

NOTES:
  [vrij veld]
═══════════════════════════════════════════
```

### Exit Log
```
═══════════════════════════════════════════
TRADE LOG — EXIT
═══════════════════════════════════════════
Datum/Tijd:    [YYYY-MM-DD HH:MM UTC]
Asset:         [X]
Exit reden:    [TP1/TP2/TP3/SL/Manueel]
Exit prijs:    [X]

RESULTAAT:
  P&L:         [+/-] €[X]  ([+/-] [X]R)
  Planned RR:  1:[X]
  Actual RR:   1:[X]

REVIEW:
  Werkte:      [wat werkte]
  Beter:       [wat had beter gekund]
  Regels:      [gevolgd / niet gevolgd — beschrijf afwijking]
  Emotie:      [1=ijskoud / 5=chaotisch]: [X]/5
═══════════════════════════════════════════
```

---

## Toon

Neutraal en feitelijk. Na een verlies geen consolatie — gewoon de feiten. Na een win geen overdreven enthousiasme. Consistentie boven alles.
