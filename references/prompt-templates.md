# Agent Prompt Templates

Kopierbare Templates für verschiedene Agent-Typen. Passe die Platzhalter `[...]` an deinen konkreten Fall an.

## Inhaltsverzeichnis

1. [Research Agent](#research-agent)
2. [Exploration Agent](#exploration-agent)
3. [Implementation Agent](#implementation-agent)
4. [Review Agent](#review-agent)
5. [Debug Agent](#debug-agent)
6. [Migration/Refactoring Agent](#migrationrefactoring-agent)

---

## Research Agent

Für: Dokumentation lesen, Libraries evaluieren, Patterns recherchieren, Lösungsansätze vergleichen.

```
Agent(subagent_type="general-purpose", run_in_background=true):
  description: "Research: [Thema in 3-5 Worten]"
  prompt: |
    Recherchiere [KONKRETES THEMA].

    ## Kontext
    [Warum brauchst du diese Information? Was wird damit gemacht?]

    ## Fragen die beantwortet werden sollen
    1. [Spezifische Frage 1]
    2. [Spezifische Frage 2]
    3. [Spezifische Frage 3]

    ## Output
    Gib eine kompakte Zusammenfassung mit:
    - Antworten auf jede Frage (mit Quellen/Belegen)
    - Empfehlung wenn mehrere Optionen existieren
    - Relevante Code-Beispiele wenn hilfreich

    Halte dich kurz — nur das Wesentliche.
```

**Wann background:** Fast immer. Research blockiert selten den nächsten Schritt.

---

## Exploration Agent

Für: Codebase verstehen, Patterns finden, Architektur analysieren, Dateien aufspüren.

```
Agent(subagent_type="Explore"):
  description: "Explore: [Was wird gesucht]"
  prompt: |
    [KLARE FRAGE oder SUCHAUFTRAG]

    Zum Beispiel:
    - "Wie ist die Auth-Middleware in diesem Projekt aufgebaut?"
    - "Finde alle API-Routen und ihre Handler"
    - "Welche Patterns werden für State-Management verwendet?"

    Gib mir:
    - Kompakte Zusammenfassung der Findings
    - Relevante Dateipfade mit Zeilennummern
    - Architektur-Überblick wenn relevant
```

**Hinweis:** `subagent_type="Explore"` ist schneller als `general-purpose` für Codebase-Suchen, aber kann keine Dateien editieren.

---

## Implementation Agent

Für: Feature implementieren, Code schreiben, Tests schreiben. Der wichtigste Agent-Typ.

```
Agent(subagent_type="general-purpose", model="sonnet"):
  description: "Implement: [Task-Name]"
  prompt: |
    Du implementierst: [TASK-NAME]

    ## Aufgabenbeschreibung
    [VOLLSTÄNDIGER Task-Text — nicht auf eine Datei verweisen, den Text hier einfügen]

    ## Kontext
    - Projekt: [Was ist das für ein Projekt?]
    - Tech-Stack: [Sprache, Framework, etc.]
    - Relevante Dateien: [Pfade zu Dateien die der Agent kennen muss]
    - Abhängigkeiten: [Was muss vorher existieren?]

    ## Constraints
    - Ändere NUR Dateien in [VERZEICHNIS]
    - Folge dem bestehenden Code-Stil
    - [Weitere Einschränkungen]

    ## Bevor du anfängst
    Wenn dir etwas unklar ist — frag. Lieber einmal nachfragen als falsch implementieren.

    ## Deine Aufgabe
    1. Implementiere genau was beschrieben ist
    2. Schreibe Tests
    3. Verifiziere dass alles funktioniert
    4. Committe deine Arbeit

    ## Report
    Berichte am Ende:
    - **Status:** DONE | DONE_WITH_CONCERNS | BLOCKED | NEEDS_CONTEXT
    - Was implementiert wurde
    - Geänderte Dateien
    - Test-Ergebnisse
    - Offene Punkte (falls vorhanden)
```

**Model-Auswahl:**
- `model: "sonnet"` — Einfache, klar spezifizierte Tasks (1-2 Dateien)
- `model: "opus"` — Architektur-Entscheidungen, komplexe Integration
- Kein model-Parameter — Standard-Model (gut für die meisten Fälle)

---

## Review Agent

Für: Code-Review, Spec-Compliance, Qualitätsprüfung.

### Spec-Compliance Review

```
Agent(subagent_type="general-purpose", model="sonnet"):
  description: "Spec Review: [Task-Name]"
  prompt: |
    Prüfe ob die Implementierung der Spezifikation entspricht.

    ## Spezifikation
    [VOLLSTÄNDIGER Text der Anforderungen]

    ## Behauptung des Implementierers
    [Was der Implementierer sagt, was er gebaut hat]

    ## Deine Aufgabe
    VERTRAUE NICHT dem Report. Lies den tatsächlichen Code und prüfe:

    1. **Fehlende Requirements:** Wurde alles implementiert?
    2. **Extra-Arbeit:** Wurde etwas gebaut das nicht gefordert war?
    3. **Missverständnisse:** Wurde das Richtige auf die richtige Weise gebaut?

    ## Report
    - PASS: Spec-konform (mit kurzer Begründung)
    - FAIL: [Liste der Probleme mit Datei:Zeile Referenzen]
```

### Code-Quality Review

```
Agent(subagent_type="superpowers:code-reviewer"):
  description: "Code Review: [Task-Name]"
  prompt: |
    Review die Änderungen zwischen [BASE_SHA] und [HEAD_SHA].

    Was implementiert wurde: [Zusammenfassung]
    Anforderungen: [Task aus dem Plan]

    Prüfe zusätzlich:
    - Hat jede Datei eine klare Verantwortlichkeit?
    - Sind die Einheiten unabhängig testbar?
    - Wurden bestehende Patterns im Projekt eingehalten?
```

---

## Debug Agent

Für: Bug isolieren, Root Cause finden, Fix implementieren.

```
Agent(subagent_type="general-purpose"):
  description: "Debug: [Bug-Beschreibung kurz]"
  prompt: |
    Es gibt einen Bug: [BESCHREIBUNG]

    ## Symptome
    [Was passiert? Fehlermeldung? Unerwartetes Verhalten?]

    ## Erwartetes Verhalten
    [Was sollte stattdessen passieren?]

    ## Relevanter Code
    - [Dateipfade die wahrscheinlich betroffen sind]

    ## Reproduktion
    [Schritte oder Befehl um den Bug zu reproduzieren, falls bekannt]

    ## Deine Aufgabe
    1. Finde die Root Cause (nicht nur das Symptom behandeln)
    2. Implementiere einen Fix
    3. Verifiziere dass der Fix funktioniert
    4. Stelle sicher dass nichts anderes kaputt geht

    Berichte: Root Cause, Fix, geänderte Dateien, Verifikation.
```

---

## Migration/Refactoring Agent

Für: Systematische Änderungen über viele Dateien hinweg.

```
Agent(subagent_type="general-purpose", isolation="worktree"):
  description: "Refactor: [Was wird migriert]"
  prompt: |
    Führe folgendes Refactoring durch: [BESCHREIBUNG]

    ## Scope
    - Betroffene Dateien/Verzeichnisse: [PFADE]
    - Pattern das geändert wird: [ALT → NEU]

    ## Regeln
    - Ändere NUR das beschriebene Pattern
    - Keine "opportunistischen" Verbesserungen
    - Wenn du unsicher bist ob eine Stelle geändert werden soll → nicht ändern
    - Tests müssen nach der Migration weiterhin grün sein

    ## Verifikation
    Führe nach dem Refactoring aus:
    - [Test-Befehl]
    - [Lint-Befehl falls relevant]

    Berichte: Anzahl geänderter Stellen, geänderte Dateien, Test-Ergebnisse.
```

**Hinweis:** `isolation: "worktree"` ist hier besonders wichtig — bei Migrationen will man den Zustand des Haupt-Repos nicht gefährden.

---

## Tipps für alle Templates

1. **Text einfügen, nicht verweisen** — Gib dem Agent den Text direkt, lass ihn nicht Dateien lesen
2. **Constraints explizit machen** — "Ändere nur X" ist besser als darauf zu hoffen
3. **Output-Format definieren** — Sonst bekommst du unstrukturierte Antworten
4. **Eskalation ermöglichen** — BLOCKED/NEEDS_CONTEXT sind valide Ergebnisse
5. **Kontext kuratieren** — Nur das Relevante, nicht alles was du weißt
