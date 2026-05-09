# /cycle-trading:risk-calc

## Beschrijving

Snelle positiegrootte calculator. Geeft exact lot-size, risico in EUR en RR-controle op basis van Mojo's input. Gebruik vóór elke entry.

---

## Uitvoering

Vraag Mojo (of reken direct als hij alles geeft):

1. **Accountgrootte** (in EUR of USD)
2. **Risk %** — standaard 0.5%, maar accepteer ook 0.25% (na verlies) of 1% (als hij dit expliciet vraagt)
3. **Asset**
4. **Entry prijs**
5. **Stop loss prijs**
6. **Target prijs** (voor RR berekening)

---

## Berekening

```
Stap 1: Risico in EUR
Risico = Accountgrootte × Risk%

Stap 2: Stop-afstand in punten/pips
Stop_punten = |Entry - Stop Loss|

Stap 3: Punt-waarde per lot (standaard waarden)
NAS100 CFD (Vantage MT5):  ~$1 per punt per 0.01 lot (1 micro)
XAUUSD (Gold):             ~$1 per punt per 0.01 lot (maar punt = $0.01 move)
EURUSD:                    ~$10 per pip per 0.1 lot
(Vraag Mojo altijd te bevestigen met zijn broker specs)

Stap 4: Positiegrootte
Positiegrootte (lot) = Risico EUR / (Stop_punten × Punt-waarde per lot)

Stap 5: RR check
RR = |Target - Entry| / |Entry - Stop Loss|
```

---

## Output

Geef de uitkomst als volgt:

```
📊 RISK CALC — [Asset] [Richting]

Account:     €[X]
Risk:        [Y]% = €[Z]
Entry:       [prijs]
Stop Loss:   [prijs] (-[X] punten)
Target:      [prijs] (+[X] punten)

Positiegrootte: [X] lot ([X] micro's)
Risico EUR:     €[X]
RR:             1:[X]

Status: [✅ RR ≥ 3 (A+) / ⚠️ RR 2–3 (acceptabel) / ❌ RR < 2 (skip)]
```

---

## Snelle faustregels NAS100

Bij 10-punten stop (Turtle Soup):
- €50.000 account, 0.5% = €250 risk → max 25 micro's = 0.25 lot
- €25.000 account, 0.5% = €125 risk → max 12 micro's = 0.12 lot

Bij 25-punten stop (OB mean tot OB low):
- €50.000 account, 0.5% = €250 risk → max 10 micro's = 0.10 lot
- €25.000 account, 0.5% = €125 risk → max 5 micro's = 0.05 lot

Bij 50-punten stop (ruime swing-based stop):
- €50.000 account, 0.5% = €250 risk → max 5 micro's = 0.05 lot

---

## Schaling na verlies

Als vorige trade een verlies was:
- Halveer de positiegrootte: 0.5% → 0.25% risk
- Herstel naar normaal pas wanneer verlies is teruggewonnen

Als twee verliezen op rij:
- 0.5% → 0.25% → 0.125% risk
