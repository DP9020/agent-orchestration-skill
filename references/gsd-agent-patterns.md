# GSD Agent-Patterns Reference

Patterns und Empfehlungen die GSD-Agents (besonders gsd-executor und gsd-planner) nutzen können, um bessere Ergebnisse zu liefern.

## Inhaltsverzeichnis

1. [Executor Sub-Dispatching](#executor-sub-dispatching)
2. [Decision-Summary Pattern](#decision-summary-pattern)
3. [Stub-Detection Patterns](#stub-detection-patterns)
4. [Wave-Optimierung](#wave-optimierung)
5. [Failure-Recovery Playbook](#failure-recovery-playbook)

---

## Executor Sub-Dispatching

GSD-Executors bearbeiten einen Plan sequentiell. Bei großen Plänen (8+ Tasks) wird der Executor-Kontext voll. **Sub-Dispatching** löst das Problem.

### Wann Sub-Dispatching empfehlen?

- Plan hat 8+ Tasks
- Tasks sind in klar trennbare Gruppen aufteilbar (z.B. "Backend" und "Frontend")
- Einzelne Tasks sind so komplex, dass sie einen eigenen isolierten Kontext brauchen

### Pattern: Executor-Splitting

```
Statt 1 Executor für den ganzen Plan:

Plan mit 12 Tasks:
├── Tasks 1-4: Datenbank-Schema + Models     → Executor A
├── Tasks 5-8: API-Endpoints + Middleware     → Executor B (wartet auf A)
└── Tasks 9-12: Frontend-Komponenten          → Executor C (parallel zu B möglich)
```

### Empfehlung an den Orchestrator

```
"Dieser Plan hat 12 Tasks in 3 logischen Gruppen. Empfehlung:
- Wave 1: Executor für Tasks 1-4 (DB-Fundament)
- Wave 2: Executor für Tasks 5-8 (API, braucht DB) + Executor für Tasks 9-12 (Frontend, unabhängig)
Dies verkürzt die Gesamtzeit und hält die Executor-Kontexte fokussiert."
```

---

## Decision-Summary Pattern

GSD-Executors bekommen Dateipfade, aber keine Zusammenfassung vorheriger Entscheidungen. Das führt dazu, dass Executors Entscheidungen neu treffen, die schon getroffen wurden.

### Template: Decision-Summary Block

```markdown
## Bisherige Entscheidungen (Phase 1-3)

- **Auth:** JWT mit Refresh-Token, Middleware in src/middleware/auth.ts
- **DB:** PostgreSQL mit Prisma ORM, Schema in prisma/schema.prisma
- **API-Pattern:** REST mit Express, Router in src/routes/
- **State Management:** Zustand (kein Redux), Stores in src/stores/
- **Testing:** Vitest für Unit, Playwright für E2E

Diese Entscheidungen sind fix — nicht neu evaluieren, sondern nutzen.
```

### Wann erstellen?

- Vor jeder Phase ab Phase 2
- Aus STATE.md und vorherigen VERIFICATION.md extrahieren
- Max 10 Zeilen — nur Entscheidungen, keine Details

### Wo einfügen?

Als zusätzlicher Kontext-Block im Executor-Prompt, VOR dem Plan-Text:

```
<prior_decisions>
[Decision-Summary hier]
</prior_decisions>

<plan>
[Der eigentliche Plan]
</plan>
```

---

## Stub-Detection Patterns

GSD-Executors können "fertig" melden, obwohl nur Stubs implementiert wurden. Diese Patterns helfen, Shallow Execution zu erkennen.

### Red Flags in Executor-Output

| Pattern | Beispiel | Bedeutung |
|---------|----------|-----------|
| `TODO`/`FIXME` in neuen Dateien | `// TODO: implement validation` | Unfertig |
| Leere Handler | `async handle() { return {} }` | Stub |
| Hardcoded Values statt Logik | `return { status: 'ok' }` | Fake-Implementierung |
| Kein Error-Handling | Nur Happy-Path implementiert | Fragil |
| Tests ohne Assertions | `test('works', () => { })` | Fake-Tests |
| `any`-Type überall | `data: any` | Lazy-Typing |

### Verification-Checkliste nach Executor

```
Nach jedem Executor-Completion prüfe:

1. Neue Dateien: Enthalten sie echte Logik oder nur Scaffolding?
2. Geänderte Dateien: Wurde die Änderung substantiell oder nur ein Import hinzugefügt?
3. Tests: Testen sie tatsächlich Behavior oder nur dass "kein Error geworfen wird"?
4. Exports: Werden neue Exports auch von anderen Modulen importiert/genutzt?
```

---

## Wave-Optimierung

GSD's Wave-System führt Pläne parallel aus, aber die Standard-Wave-Zuordnung ist oft suboptimal.

### Analyse-Kriterien

```
Für jeden Plan im Wave prüfe:

1. DATEIEN: Welche Dateien werden editiert?
   → Überlappung = Merge-Konflikt-Risiko → sequentiell statt parallel

2. DEPENDENCIES: Importiert Plan B etwas das Plan A erst erstellt?
   → Ja = B muss NACH A → verschiedene Waves

3. KOMPLEXITÄT: Wie viele Tasks hat jeder Plan?
   → Ungleichgewicht (2 vs 15 Tasks) = Bottleneck → großen Plan splitten

4. SHARED STATE: Greifen Plans auf dieselbe DB-Tabelle/API/Config zu?
   → Ja = Race Condition Risiko → sequentiell oder Coordination-Point
```

### Optimierungs-Empfehlungen

| Problem | Standard-GSD | Optimierte Empfehlung |
|---------|-------------|----------------------|
| 3 Plans, alle editieren `config.ts` | Parallel in Wave 1 | Sequentiell: Plan A → B → C |
| Plan A erstellt API, Plan B nutzt API | Beide in Wave 1 | A in Wave 1, B in Wave 2 |
| 1 Plan mit 15 Tasks, 2 Plans mit 3 Tasks | Alle in Wave 1 | Großen Plan splitten, dann parallel |
| Frontend + Backend unabhängig | Möglicherweise sequentiell | Parallel — kein Shared State |

---

## Failure-Recovery Playbook

Wenn ein GSD-Agent fehlschlägt, folge diesem Diagnose-Baum:

```
Agent meldet nicht "fertig"
│
├── git log prüfen — Hat der Agent Commits gemacht?
│   ├── JA, Commits vorhanden
│   │   ├── Letzter Commit = letzter Task im Plan?
│   │   │   → Signal-Timeout. Agent war fertig, Completion-Signal ging verloren.
│   │   │   → Aktion: Manuell als "completed" markieren, Verifier starten
│   │   │
│   │   └── Letzter Commit ≠ letzter Task?
│   │       → Agent crashed mid-execution
│   │       → Aktion: Neuen Executor mit verbleibendem Plan + <prior_state> Block
│   │
│   └── NEIN, keine Commits
│       ├── Worktree existiert mit geänderten Dateien?
│       │   → Agent crashed vor erstem Commit
│       │   → Aktion: Änderungen reviewen, manuell committen oder verwerfen
│       │
│       └── Worktree leer/unverändert?
│           → Agent hat nie wirklich gestartet
│           → Aktion: Plan + Dependencies prüfen, dann erneut starten
│
Agent meldet BLOCKED
│
├── Lies den BLOCKED-Grund im Report
│   ├── "Missing dependency" → Vorherigen Wave/Plan prüfen
│   ├── "Unclear requirement" → Plan nachschärfen, erneut starten
│   ├── "Access denied" → Permissions/Env prüfen
│   └── "Conflicting instructions" → Plan hat Widerspruch → fixen
│
Agent meldet DONE_WITH_CONCERNS
│
├── Concerns lesen
│   ├── "Workaround used" → Ist der Workaround akzeptabel?
│   │   → Ja: Weiter. Nein: Fix-Agent starten
│   ├── "Test failed but implementation correct" → Test fixen, nicht Code
│   └── "Scope exceeded" → Was wurde extra gemacht? Revert wenn nötig
```

### Diagnostik-Agent Prompt

Wenn ein gsd-executor fehlschlägt und die Ursache unklar ist:

```
Agent(subagent_type="general-purpose"):
  description: "Diagnose: Executor-Failure Phase X"
  prompt: |
    Ein gsd-executor für Phase [X], Plan [Y] hat nicht korrekt abgeschlossen.

    ## Beobachtungen
    - Git-Log der letzten 10 Commits: [einfügen]
    - Executor-Worktree Pfad: [Pfad]
    - Letzte bekannte SUMMARY.md: [Inhalt oder "nicht vorhanden"]

    ## Aufgabe
    1. Analysiere was der Executor geschafft hat (basierend auf Commits + Dateien)
    2. Identifiziere wo er stecken geblieben ist
    3. Klassifiziere: Signal-Timeout | Crash | Real-Failure | Blocked
    4. Empfehle nächsten Schritt: Retry | Fix | Skip | Manual-Intervention

    Berichte kompakt: Diagnose + empfohlene Aktion.
```

---

## Zusammenfassung: Wann welches Pattern?

| Phase | Pattern | Trigger |
|-------|---------|---------|
| Vor Planning | Decision-Summary | Ab Phase 2 |
| Vor Execution | Wave-Optimierung | Immer wenn 2+ Pläne |
| Vor Execution | Executor-Splitting | Pläne mit 8+ Tasks |
| Nach Execution | Stub-Detection | Immer |
| Bei Failure | Recovery-Playbook | Agent-Failure oder Timeout |
