# TodoApp - Aufgabenplaner

Einfache Aufgabenverwaltung für Übung 4 aus Software Engineering (WS 2026/27).
Entwickelt im Team für Übung 4.
Status: In Bearbeitung

---

## Beantwortung der Theoriefragen (Szenario 1–10)

### Szenario 1: Ein neues Projekt erstellen

1. **Was ist der Unterschied zwischen Working Directory, Staging Area und Repository?**
   * **Working Directory (Arbeitsverzeichnis):** Der normale Projektordner auf der Festplatte, in dem Dateien erstellt, bearbeitet und gelöscht werden.
   * **Staging Area (Index):** Ein Zwischenspeicher, in dem Änderungen gezielt für den nächsten Commit vorgemerkt werden.
   * **Repository (`.git`-Ordner):** Die eigentliche Versionsdatenbank, in der alle erstellten Commits samt vollständiger Historie und Branches dauerhaft gespeichert sind.

2. **Warum müssen Dateien vor einem Commit mit `git add` vorgemerkt werden?**
   * Damit man genau steuern kann, welche Änderungen in den nächsten Commit einfließen. So lassen sich größere Änderungen am Arbeitsverzeichnis sauber in mehrere thematisch getrennte Commits aufteilen, statt unfertige Dateien mitzucommitten.

3. **Welche Informationen werden in einem Commit gespeichert?**
   * Der exakte Zustand (Snapshot) aller vorgemerkten Dateien zum Zeitpunkt des Commits, eine eindeutige Commit-ID (SHA-1-Hash), Name und E-Mail-Adresse des Autors, Datum und Uhrzeit, die Commit-Nachricht sowie der Verweis auf den/die Vorgänger-Commit(s) (Parent-Commit).

---

### Szenario 2: Änderungen nachvollziehen

1. **Was zeigt `git diff` an?**
   * `git diff` zeigt zeilenweise die genauen Unterschiede (hinzugefügte Zeilen mit `+`, entfernte Zeilen mit `-`) zwischen dem aktuellen Working Directory und der Staging Area (bzw. dem letzten Commit, falls nichts gestaged ist).

2. **Worin unterscheiden sich `git diff` und `git diff --staged`?**
   * `git diff` zeigt nur Änderungen an, die noch **nicht** mit `git add` in die Staging Area übernommen wurden. `git diff --staged` (alternativ `--cached`) zeigt hingegen die Änderungen an, die bereits in der Staging Area liegen und mit dem nächsten `git commit` gespeichert würden.

3. **Warum sind aussagekräftige Commit-Nachrichten wichtig?**
   * Sie machen für Teammitglieder und für einen selbst auch Monate später schnell nachvollziehbar, *was* geändert wurde und *warum* diese Änderung notwendig war, ohne den gesamten Code durchsuchen zu müssen.

---

### Szenario 3: Einen Fehler rückgängig machen

1. **Was ist der Unterschied zwischen `git restore` und `git restore --staged`?**
   * `git restore <datei>` verwirft ungespeicherte Änderungen im Working Directory und setzt die Datei auf den Stand des letzten Commits (bzw. der Staging Area) zurück.
   * `git restore --staged <datei>` entfernt eine Datei lediglich wieder aus der Staging Area, behält die durchgeführten Änderungen im Working Directory aber bei.

2. **Welche Änderungen gehen beim Wiederherstellen einer Datei verloren?**
   * Beim Ausführen von `git restore <datei>` gehen alle lokalen, noch nicht committeten Änderungen an dieser Datei im Working Directory unwiderruflich verloren.

---

### Szenario 4: Ein neues Feature entwickeln (Branching)

1. **Warum verwendet man Branches?**
   * Branches ermöglichen es, neue Funktionen, Experimente oder Fehlerbehebungen isoliert vom stabilen Hauptentwicklungszweig (`main`) zu entwickeln, ohne laufende oder fertige Versionen zu beeinträchtigen.

2. **Was passiert mit den Dateien beim Wechsel zwischen Branches?**
   * Git passt die Dateien im Working Directory automatisch so an, dass sie exakt dem Stand des letzten Commits auf dem neu ausgewählten Branch entsprechen (Dateien werden entsprechend aktualisiert, hinzugefügt oder ausgeblendet).

3. **Welche Vorteile bietet die Entwicklung neuer Funktionen in eigenen Branches?**
   * Der Hauptbranch bleibt jederzeit lauffähig und stabil, mehrere Personen können parallel und ungestört an unterschiedlichen Features arbeiten, und Änderungen lassen sich vor der Übernahme gezielt prüfen (z. B. per Pull Request).

---

### Szenario 5: Das neue Feature integrieren (Merge)

1. **Was passiert bei einem Merge?**
   * Git führt die Entwicklungsstände und Commit-Historien zweier Branches zusammen, sodass die Änderungen aus dem Feature-Branch in den Ziel-Branch (z. B. `main`) übernommen werden.

2. **Was versteht man unter einem Fast-Forward-Merge?**
   * Wenn sich der Ziel-Branch (`main`) seit dem Abzweigen des Feature-Branches nicht weiterentwickelt hat, muss Git keinen eigenen Merge-Commit erstellen, sondern schiebt den Zeiger von `main` einfach direkt auf den neuesten Commit des Feature-Branches vor.

3. **Warum kann ein Branch nach einem erfolgreichen Merge gelöscht werden?**
   * Weil alle seine Commits nun vollständig in der Historie des Ziel-Branches (`main`) enthalten sind. Das Löschen des Branch-Zeigers hält das Repository übersichtlich, ohne dass Commits verloren gehen.

---

### Szenario 6: Einen Merge-Konflikt lösen

1. **Wann entsteht ein Merge-Konflikt?**
   * Wenn in zwei Branches, die zusammengeführt werden sollen, dieselbe Stelle (Zeile) derselben Datei unterschiedlich geändert wurde oder eine Datei in einem Branch geändert und im anderen gelöscht wurde, sodass Git nicht automatisch entscheiden kann, welche Version gültig ist.

2. **Wie kennzeichnet Git widersprüchliche Änderungen?**
   * Git fügt Konfliktmarker direkt in die betroffene Datei ein: Zwischen `<<<<<<< HEAD` und `=======` steht der Stand des aktuellen Branches, und zwischen `=======` und `>>>>>>> <branchname>` steht der Stand des einzufügenden Branches.

3. **Wie kann ein Merge-Konflikt aufgelöst werden?**
   * Man öffnet die betroffene Datei, entscheidet sich für eine der beiden Versionen (oder kombiniert beide sinnvoll), entfernt alle Konfliktmarker (`<<<<<<<`, `=======`, `>>>>>>>`), speichert die Datei und schließt den Merge mit `git add` und `git commit` ab.

---

### Szenario 7: Einen Fehler in der Versionsgeschichte korrigieren

1. **Wie funktioniert `git revert`?**
   * `git revert <commit>` analysiert die Änderungen eines bestimmten früheren Commits, kehrt diese genau um (fügt gelöschte Zeilen wieder ein und entfernt hinzugefügte Zeilen) und speichert das Ergebnis als neuen Commit.

2. **Warum wird beim Revert ein neuer Commit erzeugt?**
   * Damit die bestehende Versionsgeschichte unverändert und nachvollziehbar erhalten bleibt. Das ist besonders bei bereits geteilten Remote-Repositories wichtig, damit die Historie anderer Teammitglieder nicht zerstört wird.

3. **Was ist der Unterschied zwischen `git revert` und `git reset`?**
   * `git revert` macht Änderungen sicher rückgängig, indem ein neuer Gegen-Commit hinzugefügt wird (die Historie bleibt intakt). `git reset` hingegen verschiebt den Branch-Zeiger zurück und löscht bzw. verwirft nachfolgende Commits aus der Historie, was bei geteilten Branches zu Problemen führt.

---

### Szenario 8: Änderungen vorübergehend sichern (Stashing)

1. **Wozu dient `git stash`?**
   * `git stash` legt unvollständige, noch nicht committete Änderungen aus dem Working Directory und der Staging Area vorübergehend auf einem separaten Zwischenspeicher-Stapel ab und stellt ein sauberes Arbeitsverzeichnis her.

2. **Wann ist Stashing sinnvoll?**
   * Wenn man mitten in einer unfertigen Aufgabe steckt, aber schnell auf einen anderen Branch wechseln muss (z. B. für einen dringenden Bugfix oder ein Code-Review), ohne einen unfertigen Zwischenstand committen zu wollen.

3. **Was ist der Unterschied zwischen `git stash apply` und `git stash pop`?**
   * `git stash apply` wendet die gesicherten Änderungen wieder auf das Working Directory an, behält den Eintrag aber weiterhin in der Stash-Liste. `git stash pop` wendet die Änderungen ebenfalls an und löscht den Eintrag gleichzeitig aus der Stash-Liste.

---

### Szenario 9: Mit einem Remote-Repository arbeiten

1. **Was ist der Unterschied zwischen einem lokalen und einem Remote-Repository?**
   * Das lokale Repository liegt auf dem eigenen Rechner und erlaubt Offline-Arbeit; das Remote-Repository liegt auf einem zentralen Server (z. B. GitHub oder GitLab) und dient als gemeinsame Austauschplattform und Sicherung für das Team.

2. **Worin unterscheiden sich `git fetch` und `git pull`?**
   * `git fetch` lädt neue Commits und Branches vom Remote-Repository nur herunter, ohne die eigenen lokalen Dateien oder Branches zu verändern. `git pull` führt zuerst ein `git fetch` aus und integriert die heruntergeladenen Änderungen anschließend direkt per `git merge` in den aktuellen lokalen Branch.

3. **Was passiert bei `git push`?**
   * `git push` überträgt alle neuen lokalen Commits des aktuellen Branches auf das verbundene Remote-Repository, sodass sie dort gesichert und für andere Teammitglieder verfügbar sind.

---

### Szenario 10: Zusammenarbeit im Team (Pull- bzw. Merge-Requests)

1. **Wie können mehrere Entwickler gleichzeitig an einem Projekt arbeiten?**
   * Jeder Entwickler klont das gemeinsame Remote-Repository, erstellt für seine Aufgabe einen eigenen Feature-Branch, entwickelt dort unabhängig, lädt seinen Branch per `git push` hoch und integriert die Änderungen über Pull Requests wieder in den gemeinsamen Hauptbranch.

2. **Welche Aufgabe haben Pull Requests bzw. Merge Requests?**
   * Sie dienen als strukturierte Anfrage zur Übernahme eines Feature-Branches in einen Ziel-Branch. Teammitglieder können die Änderungen vor dem Merge gemeinsam begutachten (Code-Review), kommentieren, Verbesserungen anfordern und automatisierte Tests abwarten.

3. **Warum sollte der Hauptbranch möglichst stabil bleiben?**
   * Weil der Hauptbranch (`main`) die zentrale, funktionierende Referenzversion für das gesamte Team (und oft auch für Releases oder Deployments) darstellt. Ein defekter `main`-Branch würde die Arbeit aller anderen Entwickler blockieren.