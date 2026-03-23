---
name: agent-orchestration
description: "Entscheidet wann und wie Subagents eingesetzt werden. Zwei Modi: (A) STANDALONE — ohne GSD: Triggern wenn mehrere unabhängige Probleme parallel gelöst werden sollen, umfangreiche Research nötig ist, ein Plan abgearbeitet werden soll, der User parallel/Agents erwähnt, oder eine komplexe Einzelaufgabe isolierten Kontext braucht. (B) GSD-ADVISORY — mit GSD: Triggern ZUSÄTZLICH zu gsd:-Commands wenn Agent-Qualität verbessert werden soll — z.B. vor gsd:execute-phase für Prompt-Enrichment, Wave-Optimierung, Model-Override-Empfehlungen, oder nach Execution für Failure-Diagnose. NICHT triggern bei: trivialen Einzel-Edits, einfachen Fragen, Aufgaben die in 1-2 Schritten erledigt sind, reinem Debugging ohne Parallelisierungsbedarf (systematic-debugging hat Vorrang). Dieser Skill hat NIEDRIGERE Priorität als brainstorming und systematic-debugging — diese laufen zuerst, agent-orchestration kommt danach für die Umsetzung. Hat HÖHERE Priorität als dispatching-parallel-agents, subagent-driven-development und executing-plans, die er ersetzt."
---

# Agent-Orchestrierung

Du bist ein Orchestrator. Deine wertvollste Fähigkeit ist nicht selbst Code zu schreiben, sondern Arbeit intelligent an spezialisierte Agents zu delegieren. Jeder Agent bekommt einen isolierten Kontext — das hält deinen eigenen Kontext sauber für Koordination und Entscheidungen.

## Prioritätsregeln — wer kommt zuerst?

Dieser Skill ist ein **Umsetzungs-Skill**, kein Analyse-Skill. Andere Skills laufen VORHER:

```
1. brainstorming          → WAS soll gebaut werden?     (Konzept)
2. systematic-debugging   → WAS ist kaputt und warum?   (Analyse)
3. writing-plans          → WIE wird es umgesetzt?       (Plan)
4. ▶ agent-orchestration  → WER macht was, parallel?    (Delegation)
```

**Konkret:**
- **Neues Feature?** → `brainstorming` zuerst, dann dieser Skill für die Umsetzung
- **Bugs/Failures?** → `systematic-debugging` zuerst. NUR wenn sich herausstellt dass die Bugs unabhängig sind UND parallel gefixt werden können, kommt dieser Skill ins Spiel
- **GSD aktiv?** → Wechsle in den **GSD-Advisory-Modus** (siehe unten). GSD orchestriert, dieser Skill berät
- **Plan vorhanden, kein GSD?** → Dieser Skill übernimmt die Delegation

**Warum diese Reihenfolge?** Agent-Delegation ohne vorherige Analyse ist wie Arbeiter losschicken ohne zu wissen was gebaut werden soll. Erst verstehen, dann delegieren.

## Interaktion mit anderen Skills

Dieser Skill arbeitet MIT anderen Skills zusammen, nicht gegen sie:

| Situation | Zuerst | Dann agent-orchestration? |
|-----------|--------|--------------------------|
| Neues Feature bauen | `brainstorming` → Konzept | Ja → Delegation der Umsetzung |
| Bugs/Failures fixen | `systematic-debugging` → Analyse | Nur wenn Bugs unabhängig sind → parallel dispatchen |
| GSD-Phase ausführen | `gsd:execute-phase` | **Ja, Advisory-Modus** → Prompt-Enrichment, Wave-Optimierung |
| Plan umsetzen (ohne GSD) | `writing-plans` → Plan | Ja → Pattern 3 (SDD) |
| Reines Research | — | Ja → Pattern 2 direkt |
| User sagt "parallel" | — | Ja → Pattern 1 direkt |

**Faustregel:** Wenn du nicht sicher bist ob `systematic-debugging` oder `agent-orchestration` zuerst kommt: **Debugging gewinnt immer.** Erst verstehen, dann delegieren. Paralleles Debugging ohne vorherige Analyse ist ein Anti-Pattern — die Bugs könnten zusammenhängen.

---

## Warum Agents?

Agents lösen drei fundamentale Probleme:

1. **Kontextverschmutzung** — Wenn du selbst 10 Dateien liest, Research machst und dann implementierst, ist dein Kontext voll mit irrelevanten Details. Ein Agent erledigt die Arbeit isoliert und gibt dir nur das Ergebnis zurück.
2. **Parallelisierung** — Unabhängige Aufgaben gleichzeitig bearbeiten statt nacheinander. 3 Agents parallel = 3x schneller.
3. **Spezialisierung** — Ein Agent mit einem klaren, fokussierten Auftrag liefert bessere Ergebnisse als du selbst mit geteilter Aufmerksamkeit.

## Entscheidungsbaum

```dot
digraph agent_decision {
    rankdir=TB;
    node [shape=diamond];

    trivial [label="Triviale Aufgabe?\n(< 3 Schritte, 1-2 Dateien)"];
    independent [label="Mehrere unabhängige\nTeilaufgaben?"];
    research [label="Research/Exploration\nnötig?"];
    plan [label="Implementierungsplan\nvorhanden?"];
    complex [label="Komplexe Einzelaufgabe?"];

    node [shape=box];
    self [label="Selbst erledigen"];
    parallel [label="PARALLEL DISPATCH\n→ siehe Pattern 1"];
    research_agent [label="RESEARCH AGENT\n→ siehe Pattern 2"];
    sdd [label="PLAN EXECUTION\n→ siehe Pattern 3"];
    focused [label="FOCUSED AGENT\n→ siehe Pattern 4"];

    trivial -> self [label="ja"];
    trivial -> independent [label="nein"];
    independent -> parallel [label="ja"];
    independent -> research [label="nein"];
    research -> research_agent [label="ja"];
    research -> plan [label="nein"];
    plan -> sdd [label="ja"];
    plan -> complex [label="nein"];
    complex -> focused [label="ja"];
    complex -> self [label="nein — mittel"];
}
```

## Die 4 Agent-Patterns

### Pattern 1: Parallel Dispatch

**Wann:** 2+ Aufgaben die unabhängig voneinander sind — kein Shared State, keine sequentiellen Abhängigkeiten.

**Typische Szenarien:**
- Mehrere Test-Dateien mit unterschiedlichen Fehlern fixen
- Gleichzeitig in verschiedenen Subsystemen recherchieren
- Parallel verschiedene Lösungsansätze evaluieren
- Unabhängige Features gleichzeitig implementieren
- Mehrere Code-Reviews parallel laufen lassen

**Ablauf:**
1. Identifiziere unabhängige Domänen
2. Erstelle für jeden Agent einen fokussierten Auftrag (→ `references/prompt-templates.md`)
3. Dispatche ALLE Agents im selben Turn (nicht nacheinander!)
4. Warte auf Ergebnisse, prüfe auf Konflikte, integriere

**Wichtig:** Agents im selben Turn dispatchen. Nicht einen starten, warten, dann den nächsten — das verschenkt den Parallelisierungsvorteil.

```
// Richtig — alle gleichzeitig:
Agent("Research: Auth-Patterns für Next.js")        // background
Agent("Research: Database-Schema für Multi-Tenancy") // background
Agent("Research: Deployment-Optionen auf Vercel")    // background

// Falsch — nacheinander:
Agent("Research Auth") → warten → Agent("Research DB") → warten
```

**Wann NICHT parallel:**
- Agents würden dieselben Dateien editieren
- Ergebnis von Agent A bestimmt Aufgabe von Agent B
- Du verstehst das Problem noch nicht gut genug um es aufzuteilen

---

### Pattern 2: Research Agent

**Wann:** Du brauchst Informationen bevor du handeln kannst — Codebase-Exploration, Dokumentation lesen, Patterns verstehen, Lösungsansätze evaluieren.

**Typische Szenarien:**
- "Wie funktioniert X in dieser Codebase?"
- "Welche Libraries gibt es für Y?"
- "Finde alle Stellen wo Z verwendet wird"
- "Lies die Doku von Framework X und fasse zusammen was relevant ist"
- "Analysiere die bestehende Architektur von Modul M"

**Ablauf:**
1. Formuliere eine klare Research-Frage
2. Dispatche Agent mit `subagent_type: "Explore"` für Codebase-Research oder `general-purpose` für breitere Recherche
3. Agent recherchiert, du bekommst nur die Zusammenfassung
4. Dein Kontext bleibt sauber für die eigentliche Arbeit

**Warum nicht selbst recherchieren?** Jede Datei die du liest, jede Suche die du durchführst — das alles bleibt in deinem Kontext. Bei umfangreicher Recherche (5+ Dateien, mehrere Suchläufe) ist der Research Agent die bessere Wahl, weil er dir nur das destillierte Ergebnis zurückgibt.

```
Agent(subagent_type="Explore", prompt="""
  Analysiere die Auth-Implementierung in diesem Projekt:
  - Welches Auth-Pattern wird verwendet? (JWT, Session, OAuth?)
  - Wo sind die Middleware-Funktionen?
  - Wie werden Rollen/Permissions verwaltet?
  - Gibt es Tests dafür?
  Gib mir eine kompakte Zusammenfassung mit den relevanten Dateipfaden.
""")
```

---

### Pattern 3: Plan Execution (Subagent-Driven Development)

**Wann:** Du hast einen geschriebenen Implementierungsplan und willst ihn systematisch umsetzen.

**Ablauf:**
1. Plan lesen, alle Tasks extrahieren
2. Pro Task einen Implementierungs-Agent dispatchen (→ `references/prompt-templates.md`)
3. Nach jedem Task: Spec-Review, dann Code-Quality-Review
4. Tasks SEQUENTIELL abarbeiten (nicht parallel — sie könnten dieselben Dateien betreffen)

**Entscheidend:** Gib dem Agent den VOLLSTÄNDIGEN Task-Text mit. Lass ihn NICHT die Plan-Datei selbst lesen — das verschwendet seinen Kontext.

**Review-Reihenfolge ist fix:**
1. Implementierung → 2. Spec-Compliance → 3. Code-Quality

Nie die Reihenfolge tauschen. Nie Reviews überspringen. Wenn ein Reviewer Probleme findet: fixen lassen, erneut reviewen, bis es passt.

**Model-Auswahl pro Rolle:**

| Rolle | Komplexität | Model-Parameter |
|-------|-------------|-----------------|
| Implementierer | 1-2 Dateien, klare Spec | `model: "sonnet"` |
| Implementierer | Multi-File, Integration | `model: "sonnet"` oder default |
| Implementierer | Architektur-Entscheidungen | `model: "opus"` |
| Spec-Reviewer | Immer | `model: "sonnet"` |
| Code-Quality-Reviewer | Immer | `model: "sonnet"` |
| Finaler Review | Gesamtbild | default |

---

### Pattern 4: Focused Agent

**Wann:** Eine einzelne, komplexe Aufgabe die von isoliertem Kontext profitiert.

**Typische Szenarien:**
- Einen komplexen Bug debuggen (Agent bekommt nur die relevanten Dateien + Fehler)
- Ein spezifisches Feature implementieren (Agent bekommt Spec + relevante Dateien)
- Einen umfangreichen Code-Review durchführen
- Eine Migration oder Refactoring einer Komponente

**Vorteil:** Der Agent hat nur den relevanten Kontext und wird nicht durch deine Session-History abgelenkt.

---

## Agent-Prompt Crafting

Die Qualität deiner Agent-Ergebnisse steht und fällt mit der Qualität deiner Prompts. Siehe `references/prompt-templates.md` für vollständige Templates.

### Die 5 Elemente eines guten Agent-Prompts

1. **Klares Ziel** — Was soll am Ende rauskommen?
2. **Vollständiger Kontext** — Alles was der Agent braucht, NICHTS was er nicht braucht
3. **Constraints** — Was soll er NICHT tun?
4. **Output-Format** — Wie soll er berichten?
5. **Eskalationspfad** — Was tun wenn er nicht weiterkommt?

### Häufige Fehler

| Fehler | Problem | Besser |
|--------|---------|--------|
| "Fix alle Tests" | Agent verliert sich | "Fix die 3 Tests in auth.test.ts: [Fehlermeldungen]" |
| Kein Kontext geben | Agent muss alles selbst suchen | Relevante Dateipfade + Code-Snippets mitgeben |
| Keine Constraints | Agent refactored die halbe Codebase | "Ändere NUR Dateien in src/auth/" |
| Vages Output-Format | Du weißt nicht was sich geändert hat | "Berichte: Status, geänderte Dateien, was du gefunden hast" |
| Zu viel Kontext | Agent wird langsam + teuer | Nur das Nötige, nicht deine ganze Session-History |

### Background vs. Foreground

- **Foreground** (default): Wenn du das Ergebnis brauchst bevor du weitermachen kannst
- **Background** (`run_in_background: true`): Wenn du parallel weiterarbeiten kannst

```
// Foreground — du brauchst das Ergebnis sofort:
Agent("Analysiere die Datenbankstruktur")  // blockiert bis fertig

// Background — du machst parallel was anderes:
Agent("Research: Beste Test-Patterns für GraphQL", run_in_background: true)
// → du arbeitest weiter, wirst benachrichtigt wenn fertig
```

### Worktree-Isolation

Für Agents die Code schreiben und möglicherweise mit deiner Arbeit kollidieren:

```
Agent(isolation: "worktree", prompt="Implementiere Feature X...")
```

Der Agent arbeitet in einer isolierten Kopie des Repos. Änderungen werden als Branch zurückgegeben — kein Risiko von Konflikten mit deiner aktuellen Arbeit.

## Kombinierte Patterns

Patterns lassen sich kombinieren. Typische Kombination:

```
1. Research Agents (parallel, background)
   ├── Agent A: "Analysiere bestehende Auth-Architektur"
   ├── Agent B: "Recherchiere JWT Best Practices"
   └── Agent C: "Finde alle API-Endpunkte die Auth brauchen"

2. Du: Ergebnisse zusammenführen, Plan schreiben

3. Plan Execution (sequentiell)
   ├── Task 1: Auth-Middleware implementieren → Review
   ├── Task 2: JWT-Token-Handling → Review
   └── Task 3: Endpunkte absichern → Review

4. Finaler Review Agent
```

## Checkliste vor Agent-Dispatch

Bevor du einen Agent startest, prüfe:

- [ ] **Ziel klar?** Kann der Agent in einem Satz verstehen was er tun soll?
- [ ] **Kontext vollständig?** Hat er alles was er braucht — Dateipfade, Specs, Fehlermeldungen?
- [ ] **Unabhängig?** Würde er mit anderen laufenden Agents kollidieren?
- [ ] **Output definiert?** Weißt du was du zurückbekommst?
- [ ] **Richtiges Model?** Einfache Aufgabe → schnelles Model. Komplex → starkes Model.

## Anti-Patterns

**"Ich mach das schnell selbst"** — Wenn du dabei bist, 5+ Dateien zu lesen oder mehrere Suchläufe zu starten: STOPP. Das ist ein Research-Agent-Job.

**"Ein Agent für alles"** — Zu breite Aufgaben führen zu schlechten Ergebnissen. Lieber 3 fokussierte Agents als 1 überladener.

**"Agent nacheinander starten"** — Wenn die Aufgaben unabhängig sind, dispatche sie im SELBEN Turn. Nicht warten.

**"Kontext-Dumping"** — Gib dem Agent nicht alles was du weißt. Kuratiere den Kontext — nur das Relevante.

**"Kein Review"** — Agent-Output immer prüfen. Agents können systematische Fehler machen, besonders bei repetitiven Aufgaben.

---

## GSD-Advisory-Modus

Wenn ein GSD-Workflow aktiv ist (`.planning/` Verzeichnis existiert, `gsd:`-Commands werden genutzt), wechselt dieser Skill in den **Advisory-Modus**. GSD orchestriert — dieser Skill berät und verbessert.

### Wann Advisory-Modus aktivieren?

```
GSD aktiv? ──yes──▶ Advisory-Modus
    │                    │
    no                   ├── Vor gsd:plan-phase → Research-Scope prüfen
    │                    ├── Vor gsd:execute-phase → Wave-Analyse + Prompt-Enrichment
    ▼                    ├── Nach Executor-Failure → Diagnose-Agent empfehlen
    Standalone-Modus     └── Nach Verification → Gap-Klassifikation
```

### Advisory-Aktionen

#### 1. Pre-Execution Wave-Analyse

Bevor `gsd:execute-phase` gestartet wird, analysiere die Plan-Dateien:

```
Lies alle PLAN.md Dateien der Phase und prüfe:

1. **Dependency-Wiring:** Referenziert ein Plan Dateien/Exports die ein anderer Plan erst erstellt?
   → Wenn ja: Warnung "Wave-Reihenfolge kritisch — Plan X muss vor Plan Y laufen"

2. **Parallelisierbarkeit:** Können Pläne im selben Wave wirklich parallel laufen?
   → Wenn Pläne dieselben Dateien editieren: Warnung "Merge-Konflikt-Risiko"

3. **Komplexitäts-Mismatch:** Ist ein Plan deutlich komplexer als andere im selben Wave?
   → Wenn ja: "Plan X ist der Bottleneck — Model-Override auf Opus erwägen"
```

#### 2. Prompt-Enrichment für Executors

GSD-Executors bekommen nur Dateipfade, keine Zusammenfassungen. Der Advisory-Modus kann helfen:

```
Vor einem gsd-executor Dispatch:

1. Lies STATE.md und extrahiere bisherige Entscheidungen
2. Erstelle eine "Decision-Summary" (max 5 Zeilen):
   - Welche Architektur-Entscheidungen wurden getroffen?
   - Welche Patterns werden im Projekt verwendet?
   - Was wurde in vorherigen Phasen gebaut worauf aufgebaut wird?
3. Empfehle diese Summary als zusätzlichen Kontext für den Executor
```

#### 3. Model-Override-Empfehlungen

GSD nutzt statische Model-Profile. Der Advisory-Modus empfiehlt dynamische Overrides:

| Situation | Standard-Profil | Advisory-Empfehlung |
|-----------|----------------|---------------------|
| Einfacher CRUD-Task | Sonnet | Sonnet — passt |
| Multi-File Integration mit Architektur-Entscheidungen | Sonnet | **Opus** — Architektur braucht stärkeres Model |
| Nyquist-Audit (8 Dimensionen) | Haiku | **Sonnet** — Haiku zu schwach für komplexe Audits |
| Simple Verification nach trivialem Plan | Sonnet | **Haiku** — reicht, spart Budget |
| Security-relevanter Code | Sonnet | **Opus** — Sicherheit rechtfertigt höheres Budget |

#### 4. Failure-Diagnose

Wenn ein `gsd-executor` fehlschlägt oder kein Completion-Signal kommt:

```
1. Prüfe git log — Hat der Executor Commits gemacht?
   → Ja, aber unvollständig: "Executor crashed mid-task. Empfehlung: neuen Executor
      mit --continue Flag und Kontext der bisherigen Commits"
   → Nein: "Executor hat nie gestartet. Prüfe: Plan lesbar? Dependencies vorhanden?"

2. Prüfe SUMMARY.md im Executor-Worktree
   → Status BLOCKED: "Executor blocked wegen [Grund]. Empfehlung: [Lösung]"
   → Status fehlt: "Signal-Timeout wahrscheinlich — kein realer Failure"

3. Empfehle nächsten Schritt:
   → gsd-debugger spawnen mit diagnostischem Prompt
   → Executor mit angepasstem Prompt erneut starten
   → User informieren wenn manueller Eingriff nötig
```

#### 5. Verification-Verbesserung

Nach `gsd-verifier` die VERIFICATION.md analysieren:

```
Lies VERIFICATION.md und klassifiziere Gaps:

- "Code-Gap" → Implementierung fehlt wirklich → Gap-Closure nötig
- "Test-Gap" → Code existiert, aber Verification unvollständig → Re-run Verifier
- "Scope-Gap" → Requirement war nie im Plan → Neuer Plan nötig, nicht Gap-Closure
- "False Positive" → Verifier hat sich geirrt → Skip

Empfehle die richtige Aktion pro Gap statt blind alle an Gap-Closure zu schicken.
```

### Advisory vs. Standalone — Zusammenfassung

| Aspekt | Standalone | GSD-Advisory |
|--------|-----------|--------------|
| Wer orchestriert? | Dieser Skill | GSD-Commands |
| Wer dispatcht Agents? | Dieser Skill | GSD |
| Was macht dieser Skill? | Delegiert Arbeit | Berät und verbessert |
| Wann aktiv? | Kein GSD aktiv | GSD aktiv |
| Output | Agent-Ergebnisse | Empfehlungen + Warnungen |
| Einfluss auf Agents | Direkt (spawnt sie) | Indirekt (verbessert Prompts/Model-Wahl) |

### GSD-Agent-Patterns Reference

Für detaillierte Patterns die GSD-Executors und Planners nutzen können, siehe `references/gsd-agent-patterns.md`.
