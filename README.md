[README.md](https://github.com/user-attachments/files/35934035/README.md)
Code Auditor Pro
Lokaler Python-Code-Auditor mit Streamlit-Oberfläche. Das Projekt kombiniert deterministische Prüfungen, Ruff/AST-Regeln und optional Ollama für Analyse und Reparaturvorschläge. Automatische Änderungen werden durch ein Accept-Gate geprüft und bleiben bis zur Freigabe im Arbeitsstand.
„Offlinefähig“ bedeutet hier: Die Anwendung kann ohne Cloud-Dienst laufen, wenn Python-Abhängigkeiten, Ollama und das gewünschte Modell bereits installiert sind und Ollama lokal erreichbar ist. Der Standardhost ist `http://localhost:11434`. Wird ein anderer Ollama-Host eingetragen, werden Prompts und Quelltext dorthin gesendet. Die Anwendung enthält keine eingebaute Websuche.
Was die Anwendung macht
Prüft einzelne Python-Dateien oder Python-Dateien aus einem ZIP-Archiv.
Verbindet Ruff-Befunde mit eigenen AST- und Regelprüfungen.
Kann ausgewählte Befunde deterministisch beheben oder Ollama um einen Vorschlag bitten.
Zeigt Änderungen als Diff; ausgewählte Änderungen werden erst nach Nutzerfreigabe übernommen.
Prüft Kandidaten vor der Übernahme unter anderem auf Syntax, Scope und strukturelle Veränderungen.
Bietet optional Repair-Schleifen, Auto-Repair, pytest-Ausführung und Import-Graph.
Exportiert den Arbeitsstand als ZIP.
Die KI ist ein Vorschlagsgeber. Das Gate reduziert bekannte Risiken, beweist aber nicht, dass eine Änderung fachlich korrekt oder frei von Fehlern ist.
Ablauf einer Reparatur
Deterministische Fixer bearbeiten unterstützte Fälle zuerst.
Für verbleibende Aufgaben kann Ollama einen Unified Diff oder – falls passend – eine Datei- bzw. Scope-Ausgabe liefern.
Diffs müssen zur Zieldatei passen. Änderungen außerhalb des ermittelten Ziel-Scopes werden vom Scope-Guard abgelehnt.
Bei großen Dateien schätzt die Anwendung das Prompt-Budget. Der Schätzer verwendet eine Zeichen-pro-Token-Faustregel mit Sicherheitsaufschlag; er ist kein Modell-Tokenizer.
Passt ein Chunk-Prompt, wird zunächst mit dem Ausschnitt gearbeitet. Bei einem nicht anwendbaren Chunk-Diff kann ein erneuter Diff-Versuch folgen. Danach wird ein vollständiger Datei-Fallback nur gestartet, wenn der gesamte Prompt einschließlich Antwortreserve ins konfigurierte Kontextbudget passt und ein Ziel-Scope erkannt wurde.
Der Full-File-Fallback muss den Scope-Guard und anschließend das Accept-Gate passieren. Passt die Datei nicht ins Budget, versucht die Anwendung begrenzt feinere Ausschnitte (höchstens zwei Verfeinerungsschritte per Default). Danach bleibt der Fall zur manuellen Prüfung offen.
Der Nutzer entscheidet, ob ein akzeptierter Vorschlag übernommen wird.
Die tatsächlichen Grenzen hängen auch vom Ollama-Modell, dessen Kontextfenster und der Qualität seiner Ausgabe ab.
Accept-Gate
Das Gate vergleicht den Kandidaten mit dem bisherigen Dateiinhalt. Es prüft abhängig vom Fall:
Python-Syntax und auffällige Whitespace-Zunahme
erlaubten Änderungs-Scope sowie Struktur wie Funktionen, Klassen und Dekoratoren
erkannte semantische und verhaltensbezogene Risikomuster
Ruff-Befunde und deren Veränderung
Pyright-Fehler und deren Veränderung
Ruff und Pyright werden als externe Programme gestartet. Sind sie nicht installiert oder nicht ausführbar, können entsprechende Prüfschritte übersprungen werden. Ein „PASS“ des Gates ist daher kein Ersatz für fachliche Prüfung und echte Anwendungstests.
Auto-Repair
Auto-Repair verarbeitet Befunde dateiweise mit konfigurierbaren Grenzen für Dateien, Ollama-Aufrufe und Runden. Der Fortschritt kann über einen Checkpoint fortgesetzt werden. Riskante Aufgaben können durch die Richtlinie zurückgestellt werden; pytest-Zuordnung und Freigabe richten sich nach der gewählten Policy.
Testdateien werden über einen exakten Modulnamen-Stem zugeordnet: `mod.py` passt zu `test_mod.py` oder `mod_test.py`. Ein Teilstring-Treffer wie `api.py` zu `test_capital.py` zählt nicht als passende Testdatei.
pytest und Sandbox
pytest ist optional und muss in der Oberfläche angestoßen werden. Die Anwendung unterstützt je nach System Prozess-Ausführung, bubblewrap sowie Docker/Podman. Diese Modi bieten unterschiedliche Isolation:
Standardmäßig ist Docker nicht aktiviert. Im Modus `auto` kann die Anwendung daher auf Prozess-Ausführung zurückfallen.
`SANDBOX_REQUIRE_ISOLATED=True` verhindert pytest-Ausführung, wenn kein isolierteres Backend verfügbar ist.
Docker/Podman ist mit `--network none`, Ressourcenlimits, schreibgeschütztem Container-Dateisystem, reduziertem Capability-Satz und separatem temporärem Verzeichnis konfiguriert. Das Arbeitsverzeichnis wird in den Container eingebunden.
Fremden oder nicht vertrauenswürdigen Code nur mit einer bewusst gewählten Sandbox-Policy ausführen. Prozess-Ausführung auf dem Host ist keine starke Sicherheitsgrenze.
Der Docker-Build benötigt beim erstmaligen Erstellen Zugriff auf das Container-Image und Paketquellen. Der pytest-Lauf im vorbereiteten Container verwendet standardmäßig kein Netzwerk.
Docker-Image vorbereiten (optional)
Windows:
```bat
scripts\build_sandbox_image.bat
```
Linux/macOS:
```bash
chmod +x scripts/build_sandbox_image.sh
./scripts/build_sandbox_image.sh
```
Das Image heißt standardmäßig `codeauditor-pytest:3.12`. Docker/Podman muss installiert und gestartet sein; anschließend muss Docker in der Konfiguration aktiviert oder in der Oberfläche ausgewählt werden.
Installation und Start
Voraussetzung laut Projektkonfiguration: Python 3.10 oder neuer. Die hier dokumentierte Testverifikation wurde mit Python 3.12 durchgeführt; daraus folgt kein eigener Kompatibilitätsnachweis für jede Python-Version.
```bash
python -m pip install -r requirements.txt
```
Ollama ist ein separater Dienst und nicht Teil von `requirements.txt`. Für KI-Funktionen muss Ollama laufen und ein Modell verfügbar sein. Ohne Ollama bleiben deterministische Prüfungen und Fixes nutzbar, soweit die jeweilige Funktion keine Modellantwort benötigt.
Windows-Start:
```bat
start_Code-Agent.bat
```
Alternativ:
```bash
streamlit run app.py
```
Standardwerte in `config.py` sind unter anderem Ollama unter `http://localhost:11434`, Modell `llama3`, `num_ctx=32768` und `num_predict=8192`. Sie können in der Konfiguration bzw. in der Oberfläche abweichen. Das Kontextbudget ist modellabhängig; die Werte garantieren nicht, dass jedes Modell jede Datei bearbeiten kann.
Konfiguration
Wichtige Einstellungen in `config.py`:
Einstellung	Zweck
`DEFAULT_OLLAMA_HOST`, `DEFAULT_MODEL`	Ollama-Endpunkt und Standardmodell
`DEFAULT_OLLAMA_OPTIONS`	Kontext-, Ausgabe- und Sampling-Optionen
`MAX_CHARS_PER_CHUNK`, `APPLY_CHUNK_BUDGET`	Obergrenzen für Analyse- und Apply-Ausschnitte
`MAX_REFINE_STEPS`	Maximale Zahl feinerer Chunk-Versuche (Default: 2)
`AUTO_REPAIR_MAX_FILES`, `AUTO_REPAIR_MAX_LLM_CALLS`, `AUTO_REPAIR_MAX_ROUNDS`	Default-Grenzen der Auto-Repair-Runde
`SANDBOX_MODE`, `SANDBOX_USE_DOCKER`	pytest-Backend und Docker-Opt-in
`SANDBOX_REQUIRE_ISOLATED`	Verlangt ein isolierteres pytest-Backend
`SANDBOX_DOCKER_NETWORK`	Docker-Netzwerk; Default: `none`
Projektstruktur
```text
app.py                    Streamlit-Oberfläche
config.py                 Standardwerte und Limits
core/
  accept_gate.py          Annahme- und Ablehnungsprüfungen
  auto_repair.py          Queue, Budgets, Checkpoint und Resume
  ollama_client.py        HTTP-Aufrufe an den konfigurierten Ollama-Host
  processor.py            Analyse, deterministische Fixes, Chunking und Apply
  sandbox.py              Erkennung und Konfiguration der Sandbox-Backends
  scope_guard.py          Prüfung und Zusammenführen erlaubter AST-Scope-Änderungen
  test_runner.py          pytest-Aufruf und Sandbox-Anbindung
  token_budget.py         konservative Kontextbudget-Schätzung
  validator.py            Syntax-, Ruff-, Pyright- und weitere Prüfungen
  zip_handler.py          ZIP-Import und -Export
tests/                    automatisierte Regressionstests
static/                   lokale Graph-Komponente
scripts/                  Hilfsskripte, darunter Docker-Image-Build
Dockerfile.sandbox        Definition des optionalen pytest-Images
requirements.txt          Python-Abhängigkeiten
DOKUMENTATION.md          ausführlichere Projektdokumentation
revision.txt              Versionshistorie
```
Verifikationsstand
Stand: 19.10.2026. Der dokumentierte Testlauf mit Python 3.12 endete mit 191 bestandenen Tests. Das ist eine Momentaufnahme des damaligen Teststands und keine Garantie für andere Umgebungen oder spätere Änderungen.
Zusätzlich wurden zwei Ollama-Reparaturen separat am PBV4-Fixture mit `qwen3-coder:latest` live geprüft:
`PIE810`: im jeweiligen Lauf akzeptiert; Ruff-Befunde im eingeschränkten Prüfumfang von 37 auf 36 reduziert.
`PLW1510`: im separaten Lauf ebenfalls akzeptiert; 37 auf 36 reduziert.
Beide Läufe starteten jeweils mit dem ursprünglichen Fixture im Arbeitsspeicher. Sie waren nicht kumulativ; die Fixture-Datei wurde dabei nicht überschrieben. Diese zwei Fälle belegen genau diese erfolgreichen Läufe, nicht die allgemeine Zuverlässigkeit von KI-Reparaturen.
Bekannte Grenzen
Ollama-Ausgaben können unvollständig, falsch oder nicht anwendbar sein; Modellverhalten ist nicht deterministisch.
Die Token-Schätzung ist eine konservative Näherung, kein exaktes Tokenzählen.
Das Accept-Gate erkennt definierte Risikomuster, kann aber keine vollständige semantische Korrektheit beweisen.
Ruff/Pyright-Ergebnisse hängen von installierten Werkzeugen und verfügbaren Projekt-Abhängigkeiten ab.
`auto`-Sandbox bedeutet nicht automatisch starke Isolation; dafür muss ein isoliertes Backend verfügbar und passend konfiguriert sein.
Das Einlesen eines ZIP-Archivs und das Ausführen von darin enthaltenem Code sind verschiedene Risiken. pytest führt Projektcode aus.
Offlinebetrieb setzt voraus, dass Abhängigkeiten, Modell und gegebenenfalls Sandbox-Image bereits vorhanden sind. Installation und erstmalige Downloads können Netzwerkzugriff benötigen.
Weitere Dokumentation
DOKUMENTATION.md
Versionshistorie
