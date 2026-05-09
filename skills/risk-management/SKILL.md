# Skill: Risk Management — Kapitaalbescherming en Groeipad

## Wanneer deze skill actief is

Gebruik wanneer Mojo vraagt naar positiegrootte, daglimieten, of wanneer hij na een verlies wil weten wat de volgende stap is.

---

## Vaste Risk-Parameters

| Parameter           | Waarde                              |
|---------------------|-------------------------------------|
| Max risk per trade  | **0.5%** van accountkapitaal        |
| Max risk per dag    | **1.0%** (= 2 trades bij 0.5% elk) |
| Max risk per week   | **3.0%**                            |
| Doelstelling        | 10–15% maandelijkse groei           |
| Harde RR-ondergrens | **3:1** (OB-confluence); **2:1** (ICT models minimaal) |

---

## Positiegrootte Berekening

**Formule:**
```
Risico EUR = Accountgrootte × Risk%
Punt-risico = Entry - Stop Loss (in punten/pips)
Positiegrootte = Risico EUR / (Punt-risico × Punt-waarde)
```

**Voorbeeld NAS100 (€50.000 account, 0.5% risk):**
```
Risico EUR = €50.000 × 0.5% = €250
Entry: 19.850, Stop: 19.825 → 25 punten risico
Punt-waarde NAS100 (CFD Vantage): ~€1 per punt per lot
Positiegrootte = €250 / 25 = 10 micro's = 0.1 standaard lot
```

**Schaalmodel per accountgrootte:**
| Account   | Max/trade (0.5%) | Voorbeeld bij 25 pt stop |
|-----------|------------------|--------------------------|
| €10.000   | €50              | 0.02 lot                 |
| €25.000   | €125             | 0.05 lot                 |
| €50.000   | €250             | 0.10 lot                 |
| €100.000  | €500             | 0.20 lot                 |

---

## Risk Protocol na Verlies — Flatline de Equity Curve

Na een verlies: halveer positiegrootte tot je het verlies volledig teruggewonnen hebt.

```
Normaal: €250 risk
Verlies 1 → volgende trade: €125 risk
Verlies 2 → volgende trade: €62.50 risk
Win → terug naar normaal als equity hersteld is
```

**Na dagelijks verliesmax (1%):** Stop onmiddellijk. Geen trades meer die dag.
**Na wekelijks verliesmax (3%):** Overweeg deze week af te bouwen.

---

## Risk Protocol na Winst

Na een win: riseer maximaal 50% van die winst op de volgende trade. Geen volledige give-back.

```
Win +€500 → volgende trade max €250 extra risk (bovenop normale 0.5%)
Of: simpeler — gewoon terug naar standaard 0.5% per trade
```

---

## Dagdiscipline Checklist

```
☐ Risk per trade bepaald vóór entry (niet daarna)
☐ Stop altijd in de markt geplaatst (nooit "in je hoofd")
☐ TP in twee of drie lagen:
   → 33% bij 1R (bescherm positie)
   → 33% bij 2R
   → 34% bij 3R (of runner laten lopen)
☐ Na TP1 hit: stop naar break-even
☐ Stop NOOIT verbreden ("just one more pip")
☐ Na 2 verliezen op een dag: overweeg stoppen
☐ Dagmax bereikt: verplicht stoppen
```

---

## Groeipad — 100K → 4M EUR

| Maandelijkse return | Tijdsduur tot 4M | Realistisch?                    |
|---------------------|------------------|---------------------------------|
| 5%                  | 76 maanden       | Conservatief, duurzaam          |
| 10%                 | 39 maanden       | **Realistisch met discipline**  |
| 15%                 | 27 maanden       | Ambitieus maar haalbaar         |
| 20%+                | <22 maanden      | Niet duurzaam op lange termijn  |

**Doelband: 10–15% per maand.** Edge moet eerst OOS gevalideerd zijn voor opschaling.

---

## Prop Firm Specifieke Regels (indien van toepassing)

- Kies account met drawdown ≥ profit target (minimaal 1:1 ratio)
- Eerste payout-doel: alleen kosten + kleine buffer. Niet flexen.
- Verberg P&L op scherm. Trade ticks, niet dollars.
- "Stop, look, listen" na elk verlies dat je daily buffer raakt
- Na loss op prop account: 24 uur rust overwegen afhankelijk van buffermarges

---

## Anti-Tilt Regels

1. **Een win = "regels gevolgd", niet "geld gemaakt"**. Regels gebroken + winst = fout.
2. Verberg cumulative P&L tijdens sessie als je gevoelig bent voor equity-bias.
3. Na 3 verliezen op rij: observe-only modus. Analyseer maar place geen orders.
4. Trade op "surviving" in de eerste plaats. Winst volgt discipline.
5. Als je denkt "ik moet dit terugverdienen" — stop dan onmiddellijk voor die dag.
