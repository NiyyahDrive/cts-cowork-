# /cycle-trading:session-end

## Beschrijving

End-of-sessie review. Gebruik na het sluiten van de laatste positie of na het afsluiten van de trading-dag. Geeft een gestructureerde terugkoppeling: wat werkte, wat niet, statistieken, en focus voor morgen.

---

## Uitvoering

Vraag Mojo om de trades van vandaag samen te vatten, of accepteer als hij ze via /trade-log al heeft ingevoerd:

1. **Aantal trades** vandaag
2. **Per trade:** asset, richting, setup-type, win/loss, P&L in R of EUR
3. **Zijn er regels gebroken?** (vroeg ingegaan, stop verbreed, news-dag genegeerd, etc.)
4. **Emotie score** voor de dag (1=volledig robotisch, 5=ronduit chaotisch)
5. **Beste setup** vandaag — wat klopte er aan?
6. **Slechtste moment** vandaag — wat was het moeilijkst?

---

## Output Structuur

### 1. Sessie Statistieken
```
SESSIE REVIEW — [datum]
════════════════════════════════════
Trades:         [X]
Winst:          [X]  |  Verlies: [X]  |  BE: [X]
Winrate:        [X]%  (target: ≥47% voor OB, ≥61% voor Setup E)
Totale P&L:     [+/-] €[X]  ([+/-] [X]R aggregate)
Profit Factor:  [X]  (target: >1.5)
Max drawdown:   [X]R / €[X]

Dagbudget gebruik: [X]% van [X]% max
```

### 2. Setup Kwaliteits-analyse
Per trade: beoordeel of alle condities voldaan waren op het moment van entry.
- Regels gevolgd? Ja/Nee
- Zo nee: welke afwijking en wat was het gevolg?
- Sessie-profiel correct geclassificeerd? Ja/Nee/Niet gecheckt
- HTF EMA richting correct? Ja/Nee/Niet gecheckt

### 3. Patroonherkenning
Kort, max 3 zinnen:
- "Verliezen kwamen [wanneer / waarom] — gemeenschappelijke factor: [X]"
- "Winsten kwamen [wanneer / waarom] — gemeenschappelijke factor: [X]"
- Als te weinig data voor patroon: "Te vroeg voor conclusies — log door."

### 4. Emotie Check
Op basis van emotie-score:
- Score 1–2: "Goed. Mechanisch gebleven."
- Score 3: "Acceptabel. Let op [specifieke trigger die hij noemde]."
- Score 4–5: "Verhoogde alertheid. Overweeg morgen halve size tot je hersteld bent."

### 5. Aanpassing voor morgen

Geef maximaal 3 concrete punten:
```
Morgen focus:
1. [Specifiek iets wat beter kan — formuleer als actieregel]
2. [Specifiek iets wat werkte — bevestig om te herhalen]
3. [Risk-parameter: normaal / halve size / bewaar]
```

### 6. Running Stats Update

Vraag Mojo om zijn cumulative stats (of houdt hij dit zelf bij):
- Totaal trades (all-time of afgelopen 30 dagen)
- Cumulatieve winrate
- Cumulatieve PF
- Vergelijking met gevalideerde benchmarks:
  - OB Confluence: target 47% WR, 0.24R expectancy per trade
  - Setup E v2 benchmark: 61.3% WR, PF 2.42

---

## Hard Rules Reminder

Sluit altijd af met een van de volgende als relevant:

Bij verliesdag:
"Morgen: halve size tot verlies teruggewonnen."

Bij news-afwijking:
"Morgen: check Forex Factory voor red folder events vóór eerste entry."

Bij profiel-afwijking:
"Morgen: sessie-profiel bepalen vóór 09:15 ET. Geen trade zonder classificatie."

Bij 2+ regel-afwijkingen:
"Overweeg morgen observe-only: bekijk maar plaats geen orders."

---

## Toon

Analytisch en eerlijk. Geen sugarcoating maar ook geen zelfkastijding. Een verliesdag is data, geen ramp. Een winstdag met slechte uitvoering is een probleem. Focus op de kwaliteit van beslissingen, niet de uitkomst.
