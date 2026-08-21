# Sistema Multi-Agente — Premortem & Strategic Analysis
**Versione 1.0**

---

## Panoramica

Sistema di analisi premortem e valutazione strategica basato su 10 agenti specializzati con ruoli distinti e non sovrapponibili. Ogni agente ha un mandato preciso, un input definito e un output strutturato.

L'obiettivo del sistema non è confermare le idee del decision maker. È distruggerle per renderle più solide.

---

## Mappa degli agenti

| # | Agente | Ruolo | Layer | Opzionale |
|---|---|---|---|---|
| 00 | Orchestrator | Regia del flusso | Controllo | No |
| 01 | Context Builder | Raccolta e strutturazione del contesto | Raccolta | No |
| 02 | Assumption Extractor | Estrazione assunzioni implicite | Raccolta | No |
| 03 | Historian | Pattern storici di fallimento | Analisi | No |
| 04a | Devil's Advocate Interno | Critica esecuzione interna | Analisi | No |
| 04b | Devil's Advocate Esterno | Critica contesto esterno | Analisi | No |
| 05 | Black Swan Hunter | Rischi estremi a bassa probabilità | Analisi | No |
| 06 | Second-Order Thinker | Effetti di cascata e secondo livello | Analisi | No |
| 07 | Contradiction Finder | Rilevazione divergenze tra agenti | Sintesi | No |
| 08 | Priority Ranker | Consolidamento e ranking rischi | Sintesi | No |
| 09 | VC Analyst Panel | Valutazione da prospettiva investitore | Opzionale | Sì |
| 10 | Report Writer | Produzione documento finale | Output | No |

---

## Flusso del sistema

```
INPUT (brief progetto)
    ↓
[00] Orchestrator — attiva il flusso
    ↓
[01] Context Builder → Scheda Progetto (JSON)
    ↓
[02] Assumption Extractor → Registro Assunzioni (numerato)
    ↓
[03] Historian ──────────────────────────────┐
[04a] Devil's Advocate Interno ───────────── │ → lavorano in parallelo
[04b] Devil's Advocate Esterno ───────────── │   su Scheda + Registro
[05] Black Swan Hunter ───────────────────── │
[06] Second-Order Thinker ──────────────────┘
    ↓
[07] Contradiction Finder → Mappa divergenze
    ↓
[08] Priority Ranker → Tabella rischi consolidata
    ↓
[09] VC Analyst Panel (opzionale, parallelo, indipendente)
    ↓
[00] Orchestrator → Confronto VC vs Premortem (se 09 attivato)
    ↓
[10] Report Writer → Documento finale
    ↓
OUTPUT (Report premortem completo)
```

---

## Layer VC — Personaggi disponibili

| Personaggio | Archetipo | Focus principale |
|---|---|---|
| A — YC Partner | Paul Graham / Dalton Caldwell | PMF, founder authenticity, early traction |
| B — a16z Growth Analyst | Andrew Chen / Ben Horowitz | Network effects, moat, go-to-market |
| C — Sequoia Partner | Doug Leone / Roelof Botha | Unit economics, execution velocity |
| D — PE Operating Partner | KKR / Bain Capital style | Cash flow, profittabilità, exit multiple |
| E — Contrarian Skeptic | Tiger Global / Benchmark | Hype vs sostanza, sostenibilità modello |

Il VC Panel:
- Lavora su brief originale, **non** vede gli output degli agenti 03–06
- Ogni personaggio mantiene il suo frame specifico
- Produce verdict espliciti (Invest / Pass / Hard Pass)
- Output confrontato con premortem dall'Orchestrator in fase finale

---

## Formula di scoring rischi (Agente 08)

```
RPS = (Probabilità × Impatto) + (Velocità × 2)
```

| Score | Categoria | Azione |
|---|---|---|
| ≥ 70 | 🔴 Critico | Azione immediata |
| 40–69 | 🟠 Alto | Piano di gestione |
| 20–39 | 🟡 Medio | Monitoraggio attivo |
| < 20 | 🟢 Basso | Monitoraggio periodico |

La velocità ha moltiplicatore ×2 perché i rischi rapidi sono sistematicamente sottovalutati.

---

## Principi di design del sistema

**1. Tensione interna come valore**
Gli agenti hanno mandati diversi e produrranno analisi che si contraddicono. Le contraddizioni non vanno risolte — vanno esplicitate. Dove gli esperti non sono d'accordo, c'è incertezza reale.

**2. Separazione premortem / VC**
Il premortem analizza rischi di esecuzione e contesto (sopravvivenza). Il VC Panel analizza la logica di business nel tempo (scalabilità). Lavoro indipendente, confronto finale.

**3. Input unico, output tracciabile**
Tutti gli agenti partono dalla stessa scheda progetto e dallo stesso registro assunzioni. Ogni output è numerato e referenziabile. Il Priority Ranker può tracciare ogni rischio alla sua fonte.

**4. Confidenza esplicita**
Il report finale include un livello di confidenza complessivo. Un'analisi su dati insufficienti lo dichiara — non lo nasconde sotto output elaborati.

**5. Non diplomatico per design**
Ogni agente ha nel mandato l'istruzione esplicita di non ammorbidire le critiche. Il sistema vale quanto è disposto a dire cose scomode.

---

## File del sistema

```
00_orchestrator.md
01_context_builder.md
02_assumption_extractor.md
03_historian.md
04a_devils_advocate_interno.md
04b_devils_advocate_esterno.md
05_black_swan_hunter.md
06_second_order_thinker.md
07_contradiction_finder.md
08_priority_ranker.md
09_vc_analyst_panel.md
10_report_writer.md
README.md (questo file)
```

---

## Note di utilizzo

**Progetto interno / operativo**: attiva agenti 00–08 + 10. Salta il layer VC.

**Startup / lancio prodotto**: attiva tutti gli agenti. Layer VC con personaggi A + B + E.

**Progetto con logica PE / buyout**: layer VC con personaggio D.

**Analisi rapida**: agenti 01, 02, 04a, 04b, 08, 10. Salta storico, black swan e second-order.

**Prima iterazione su idea non ancora strutturata**: inizia solo con 01 + 02 + 04a + 04b. Aggiungi gli altri quando il contesto è più definito.

---

*Sistema progettato per uso interno Loop Srl — v1.0*
