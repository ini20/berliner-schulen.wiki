Bei der Entwicklung von _Berliner Schulen_ folgen wir im groben Maß dem bekannten [_git-flow_](http://nvie.com/posts/a-successful-git-branching-model/) Ansatz. Diese Seite soll einen Überblick geben, wie der Workflow aussieht, damit es in Zukunft keine Probleme beim Mergen von Branches und neuen Releases gibt.

### Feature Entwicklung

Jedes Feature sollte immer einem Issue zugeordnet sein. Das erleichtert die Übersichtlichkeit im Repo. Wenn ein neues Feature entwickelt werden soll wird vom `develop` branch ein neuer branch mit folgendem Namensschema erstellt: `feature/#{Issue Number}-{Keyword`}`. Mit `{Issue Number}` ist die Nummer des Issues gemeint, die dem Feature zugrunde liegt und mit `{Keyword`}` ist ein oder zwei Keywords gemeint, damit man den Branch schnell identifizieren und zuordnen kann ohne das Issue zu suchen.

### Bug Fixes

Wie bei Features sind auch Bugs immer einen Issue zugeordnet. Der einzige unterschied liegt beim benennen des Branches: `bug/#{Issue Number}-{Keywords}`.

### Neue Version (Release)

1. Stable Version in `develop` branche erstellen
2. Bump Commit: Neuer Commit in dem die neue Versionsnummer eingetragen wird in:
  - [`bower.json`](https://github.com/ini20/berliner-schulen/blob/master/webapp/bower.json#L3)
  - [`package.json`](https://github.com/ini20/berliner-schulen/blob/master/webapp/package.json#L3)
3. Merge `develop` -> `master`
4. tag `master` commit als neuen Release. Tag Name: Major.Minor.Fix (z.B. 2.1.3)
5. `grunt build` ausführen und `dist/` in temporäres Verzeichnis außerhalb des Repos zwischenspeichern
6. Wechseln in `gh-pages` branch
7. Inhalt von `dist/` in diesen neuen Branch kopieren und geänderte Dateien committen (aufpassen, dass nicht aus Versehen Dateien gelöscht werden.)
8. Bier :beer: auf machen und die neue Version feiern.

### gh-pages

Der branche `gh-pages` ist ein komplett entkoppelter Branch (aka _orphan branch_). In diesen Branch befinden sich immer die letzt stabile Version als statische Dateien (erzeugt durch `grunt build`). Der Inhalt des Branches ist direkt über https://ini20.github.io/berliner-schulen erreichbar.

#### CNAME

Im Branch befindet sich eine Datei namens [`CNAME`](https://github.com/ini20/berliner-schulen/blob/gh-pages/CNAME) die erlaubt es uns die URL auf http://berlinerschulen.ini20.de zu ändern. Diese Datei darf _NICHT_ gelöscht werden. Der DNS Eintrag für die Subdomain ist von einem Techniker der ini20 eingerichtet worden, der auch die Domain verwaltet für den Blog.