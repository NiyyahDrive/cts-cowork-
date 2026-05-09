# /cycle-trading:session-start

## Beschrijving

Pre-market sessie setup. Gebruik dit commando vóór London open (07:00–08:00 UTC) of NY open (13:30–14:30 UTC). Geeft een gestructureerde briefing: macro-context, HTF bias, Asia range, sessie-profiel, news-check, en risk-budget voor de dag.

---

## Uitvoering

Vraag Mojo om het volgende te geven (of vraag elk punt als hij het niet spontaan noemt):

1. **Welke sessie?** London (07:00–09:00 UTC) of NY (13:30–16:00 UTC)
2. **Huidige NAS100 prijs** (of asset die hij gaat traden)
3. **Asia range** (Asia high – Asia low, 20:00–22:00 ET gisteren)
4. **London range** (als NY sessie: London high – London low van vandaag)
5. **Cycle-indicator v3 label** op Daily of 4H (MARKUP / MARKDOWN / RIPE / etc.)
6. **Daily 50 EMA** — prijs erboven of eronder?
7. **Relevante news vandaag** — red folder events op Forex Factory voor USD?

---

## Output structuur

Geef na input een beknopte briefing in deze volgorde:

### 1. Macro Bias
Geef op basis van HTF EMA + cycle-label de richting:
- "HTF EMA: prijs [boven/onder] Daily 50 → voorkeur [long/short/neutraal]"
- "Cycle fase: [label] → [interpretatie in max 1 zin]"

### 2. Sessie Profiel
Classificeer op basis van London range + Asia range:
- "London high intact / gesweept?"
- "Asia high intact / gesweept?"
- "Profiel: [NY Continuation / NY Reversal / Consolidation / Seek-and-Destroy]"
- Bij Consolidation of Seek-and-Destroy: "→ Geen trades vandaag tenzij profiel verandert."

### 3. Sleutel Niveaus
Geef de 3–5 meest relevante niveaus:
- PDH (vorige dag high), PDL (vorige dag low)
- Asia high, Asia low
- London high, London low (bij NY)
- Actueel Daily OB niveau (als Mojo dit kent)

### 4. News Check
- Zijn er red folder USD events? → Geef tijdstip (CET) en actie-regel
- Bijv: "CPI om 14:30 CET → skip AM, trade pas na 15:00 CET"
- Bijv: "Geen events → vrij speelveld"

### 5. Risk Budget
- Dagmax: 1% account → "€[bedrag] max vandaag"
- Per trade: 0.5% → "€[bedrag] per entry"
- Huidige streak: vraag of er gisteren verliezen waren (dan halve size)

### 6. Focus voor deze sessie
Sluit af met 1 concrete zin:
- "Focus op [NY Continuation / Reversal], zoek [long/short] setup op [niveau]"
- Of: "Geen trades vandaag — [reden]"

---

## Toon

Direct. Geen opvulling. Mojo zit aan zijn scherm en wil feiten, geen uitleg.
