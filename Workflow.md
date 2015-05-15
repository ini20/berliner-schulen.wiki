Bei der Entwicklung von _Berliner Schulen_ folgen wir im groben Maß dem bekannten [_git-flow_](http://nvie.com/posts/a-successful-git-branching-model/) Ansatz. Diese Seite soll einen Überblick geben, wie der Workflow aussieht, damit es in Zukunft keine Probleme beim Mergen von Branches und neuen Releases gibt.

### Feature Entwicklung

### Bug Fixes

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

### Forks

### gh-page