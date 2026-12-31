# Changelog

## Unreleased

### English
- Changed (fsf wave + program file; AI-assisted by Claude Sonnet 5.5): the program file is `program.toml` (format fsp/1, hand-written: the program, the module ranges, the frontend); the frontend file takes the header fsf/1 (format, name, extends, title, style; the engine default applies). Removed, nothing reads them any more: `scaffold.toml`, `packaging/layout/`, `packaging/help.toml` (if present), the empty `catalog/settings.toml` (if present), `.github/workflows/windows.yml` (it ran the retired blueprint check) and `release.yml` (built from the removed scaffold; a new release workflow comes with `fs-ci package`, no tag before it). `check.yml` runs with the blueprint check off.
- The trash view binds `files.delete` (delete for good) as a menu entry and an action on the chosen entry, like restore; the question and the human-only rule come from the module (catalog 0.2.0: `question files.ask.delete`, `human_only`). Written with AI help (Claude Sonnet 5.5).

## 0.0.13

### English

Working version, only lightly tested, may change.

- Raises the module floor of the module files from 0.1.0 to 0.2.0 (`fs-module-files` v0.2.0: `files.list` on a living folder row lists that folder; a file is refused with its own sentence). The description of the window is not changed, so entering a folder still does not work in the released window: it needs a starter and a frontend that send the row (open card in `CHECKLIST.md`).
- The tooling pin of the callers and the generated files moves to fs-tool-release `7c8d7706`; the generated files are regenerated with it. Nothing else changes in the package: still one noarch RPM and a Windows MSI, no deb, AppImage, Arch or tar package (a data package gets no deb yet; this is a card at fs-tool-release).
- Not tried by hand: the new floor was only checked by `fs-blueprint check --drift`, not in a running window.
- Written with AI help (Claude Sonnet 5.5).

### Deutsch

Arbeitsfassung, nur leicht getestet, kann sich ändern.

- Hebt die Untergrenze des Moduls files von 0.1.0 auf 0.2.0 (`fs-module-files` v0.2.0: `files.list` auf einer lebenden Ordnerzeile listet diesen Ordner; eine Datei wird mit einem eigenen Satz abgelehnt). Die Beschreibung des Fensters ist unverändert, Ordner öffnen funktioniert im veröffentlichten Fenster also weiterhin nicht: dafür braucht es einen Starter und ein Frontend, die die Zeile senden (offene Karte in `CHECKLIST.md`).
- Die Werkzeug-Festlegung der Aufrufer und der erzeugten Dateien wechselt auf fs-tool-release `7c8d7706`; die erzeugten Dateien sind damit neu erzeugt. Sonst ändert sich nichts: weiterhin ein noarch-RPM und ein Windows-MSI, kein deb-, AppImage-, Arch- oder tar-Paket (ein Datenpaket bekommt noch kein deb; das ist eine Karte bei fs-tool-release).
- Nicht von Hand probiert: die neue Untergrenze wurde nur mit `fs-blueprint check --drift` geprüft, nicht in einem laufenden Fenster.
- Mit KI-Hilfe geschrieben (Claude Sonnet 5.5).

## 0.0.12

### English

Working version, only lightly tested, may change.

- This release replaces and removes the old fs-files 0.0.11 program: upgrading the RPM from 0.0.11 to 0.0.12 removes its files (tried with the released x86_64 RPM). No deb, AppImage, Arch or tar package is made any more; a Windows MSI is built by CI but was not tried, nor was replacing an old Windows installation.
- Needs `fs-starter >= 0.9.0`, the module files `>= 0.1.0` and, through it, the module person `>= 0.6.3`.
- Tried in a real window (Linux container, installed RPMs, fs-starter 0.9.0, module files 0.1.0, person 0.7.2): list, new folder, rename, move to the trash, restore: worked. Entering a folder: tried, does not work.
- Known limits: entering a folder does not work (a double click empties the list; close and reopen the window); the breadcrumb is not drawn (the window says one part cannot be shown); the name column is headed `Person`; the other column heads may show field names; dates are shown as raw time stamps.
- fs-files holds no code any more; it is a data package (like fs-groups). Removed from the working tree: `crates/` (fs-files-core, fs-files-server, fs-files-app, fs-files-types, fs-files; 243 Rust files), `Cargo.toml`, `Cargo.lock`, `clippy.toml`, `.cargo/`, the typing-test workflow and its scripts, the empty placeholder folders and `DESIGN.md` (it described the removed crates). The state before is commit `3750f2f` (the head of `main`; it stays in the Git history, tag `v0.0.11` is the last release of the code).
- Where the old function lives now: the local folder backend with real names, ids and the trash moved into the lib storage-local (`fs-lib-storage-local`); listing, folders, rename, move, trash, restore and delete are the commands of the module files (`fs-module-files`: `files.list`, `files.get`, `files.folder.create`, `files.rename`, `files.move`, `files.trash`, `files.restore`, `files.delete`). Not moved yet (open cards in `CHECKLIST.md`): upload and resumable uploads, search, S3, rescan as a command, sensitive-file marks, the sidebar and the grid face.
- Frontend `files-manager` (`forms/files.toml`): the entries of the folder (name, type, size, date), a breadcrumb (described, not drawn yet), a toolbar, the menus File and View, the view Trash. Bound: enter a folder (does not work yet, see above), new folder, rename, move to trash, restore. No upload, search, S3 or preview in this slice.
- Not available from this package any more: the old window, the local socket server and the library crates. No data migration: the files lie in an ordinary folder (`~/FreeSynergy/Files`).
- Written with AI help (Claude Sonnet 5.5).

### Deutsch

Arbeitsfassung, nur leicht getestet, kann sich ändern.

- Diese Fassung ersetzt und entfernt das alte Programm fs-files 0.0.11: das RPM-Upgrade von 0.0.11 auf 0.0.12 löscht dessen Dateien (mit dem veröffentlichten x86_64-RPM geprobt). Es gibt kein deb-, AppImage-, Arch- oder tar-Paket mehr; ein Windows-MSI baut die CI, es ist nicht geprobt, auch nicht das Ersetzen einer alten Windows-Installation.
- Braucht `fs-starter >= 0.9.0`, das module files `>= 0.1.0` und darüber das module person `>= 0.6.3`.
- In einem echten Fenster probiert (Linux-Container, installierte RPMs, fs-starter 0.9.0, module files 0.1.0, person 0.7.2): Liste, neuer Ordner, umbenennen, in den Papierkorb legen, zurückholen: hat funktioniert. Ordner öffnen: probiert, funktioniert nicht.
- Bekannte Grenzen: Ordner öffnen funktioniert nicht (ein Doppelklick leert die Liste; Fenster schließen und neu öffnen); die Pfadleiste wird nicht gezeichnet (das Fenster sagt, ein Teil könne nicht gezeigt werden); die Namensspalte heißt `Person`; die anderen Spaltenköpfe können Feldnamen zeigen; Daten erscheinen als rohe Zeitstempel.
- fs-files enthält keinen Code mehr; es ist ein Datenpaket (wie fs-groups). Aus dem Arbeitsbaum entfernt: `crates/` (fs-files-core, fs-files-server, fs-files-app, fs-files-types, fs-files; 243 Rust-Dateien), `Cargo.toml`, `Cargo.lock`, `clippy.toml`, `.cargo/`, der Typing-Test-Workflow samt Skripten, die leeren Platzhalterordner und `DESIGN.md` (sie beschrieb die entfernten Crates). Der Stand davor ist der Commit `3750f2f` (Kopf von `main`; er bleibt in der Git-Historie, Tag `v0.0.11` ist die letzte Fassung des Codes).
- Wo die alte Funktion jetzt liegt: der lokale Ordner-Speicher mit echten Namen, Ids und Papierkorb ist in die Lib storage-local (`fs-lib-storage-local`) gezogen; Auflisten, Ordner, Umbenennen, Verschieben, Papierkorb, Zurückholen und Löschen sind die Befehle des Moduls files (`fs-module-files`). Noch nicht umgezogen (offene Karten in `CHECKLIST.md`): Hochladen und fortsetzbare Uploads, Suche, S3, Rescan als Befehl, Markierung sensibler Dateien, Seitenleiste und Rasteransicht.
- Frontend `files-manager` (`forms/files.toml`): die Einträge des Ordners (Name, Art, Größe, Datum), eine Pfadleiste (beschrieben, noch nicht gezeichnet), eine Werkzeugleiste, die Menüs Datei und Ansicht, die Ansicht Papierkorb. Angebunden: Ordner öffnen (funktioniert noch nicht, siehe oben), neuer Ordner, umbenennen, in den Papierkorb legen, zurückholen. Kein Hochladen, keine Suche, kein S3, keine Vorschau in dieser Stufe.
- Aus diesem Paket nicht mehr verfügbar: das alte Fenster, der lokale Socket-Server und die Bibliotheks-Crates. Keine Datenmigration: die Dateien liegen in einem gewöhnlichen Ordner (`~/FreeSynergy/Files`).
- Mit KI-Hilfe geschrieben (Claude Sonnet 5.5).

## 0.0.11 (legacy code line, tagged v0.0.11 with the old Rust code)

### English

- **Lift to fs-components v0.0.23** (from v0.0.13): contract 0.2, dialogs / toast / states, Craft font rules, craft-labels, style tokens. No code of this program changed: it builds unchanged against the new API. Visible in the file window: the file-type icons have a darker edge (fs-components 0.0.17, `icon_kind::sheet_edge`, at least 3:1 contrast); nothing else changes in the pictures. The Craft font rule (system mono when JetBrains Mono is not installed) does not show in fs-files, which shows the standard style. New in the lock: `fs-components-editor`, `-mf2`, `-words` and the `mf2` crates (crates.io); Blinc stays `fs-blinc-3.1`.
- The workflows are pinned to fs-release v0.0.9 (commit `6ebd3f8`), no longer `@main`.

### Deutsch

- **Lift auf fs-components v0.0.23** (von v0.0.13): Vertrag 0.2, Dialoge / Toast / Zustände, Craft-Schriftregeln, craft-labels, Stil-Tokens. Am Code dieses Programms ändert sich nichts: es baut unverändert gegen die neue API. Sichtbar im Dateifenster: die Dateityp-Symbole haben einen dunkleren Rand (fs-components 0.0.17, `icon_kind::sheet_edge`, Mindestkontrast 3:1); sonst ändert sich in den Bildern nichts. Die Craft-Schriftregel (System-Mono, wenn JetBrains Mono nicht installiert ist) zeigt sich in fs-files nicht, das Programm zeigt den Standard-Stil. Neu im Lock: `fs-components-editor`, `-mf2`, `-words` und die `mf2`-Crates (crates.io); Blinc bleibt `fs-blinc-3.1`.
- Die Workflows sind auf fs-release v0.0.9 (Commit `6ebd3f8`) gepinnt, nicht mehr `@main`.

## 0.0.10

### English

- **The face of the file window is chosen in the window and kept.** The new menus are Program (Quit) and View; View has the entries `Face: List` and `Face: Grid`, the one that is shown says `(current)` and cannot be chosen again. The choice is shown at once and kept in `files-window.conf` (`view=list|grid`) in the data folder (`$XDG_DATA_HOME/freesynergy`, else `~/.local/share/freesynergy`, on Windows the local application data folder); written to a part file and renamed over the old one, so a crash leaves the old or the new file. A missing or damaged file is the standard (the list), never an error; a place that cannot be written is said on stderr and the face still changes for this run. `--view list|grid` stays the override for one start (it is not written).
- **Honest limit: there is one face.** The file window has one face with two ways to show a folder (list, grid; `FileView` of fs-components has no other). A second face (for example a compact or a tile face with big previews) does not exist; the menu offers only what exists. Not in this version: filled MIME and folder icons and preview pictures (planned for 0.0.11), dragging with the mouse, a switch for the side bar.
- The side bar of 0.0.9 holds: pinned folders by the names of the XDG user folders (coloured), Network says `Nothing connected yet` (nothing is built there), no empty strip under the status bar.
- Built on fs-components v0.0.13 (one source, `c97eca0`).

### Deutsch

- **Das Gesicht des Dateifensters wird im Fenster gewählt und gemerkt.** Neu sind die Menüs Program (Quit) und View; View hat die Einträge `Face: List` und `Face: Grid` (die Oberfläche spricht noch Englisch), der gezeigte sagt `(current)` und lässt sich nicht erneut wählen. Die Wahl wirkt sofort und wird in `files-window.conf` (`view=list|grid`) im Datenordner gemerkt (`$XDG_DATA_HOME/freesynergy`, sonst `~/.local/share/freesynergy`, unter Windows der lokale Anwendungsdatenordner); in eine Teildatei geschrieben und über die alte umbenannt, ein Absturz hinterlässt also die alte oder die neue Datei. Eine fehlende oder kaputte Datei ist der Standard (die Liste), nie ein Fehler; ein Ort, der sich nicht beschreiben lässt, wird auf stderr gesagt, und das Gesicht ändert sich für diesen Lauf trotzdem. `--view list|grid` bleibt die Überschreibung für einen Start (wird nicht geschrieben).
- **Ehrliche Grenze: es gibt ein Gesicht.** Das Dateifenster hat ein Gesicht mit zwei Arten, einen Ordner zu zeigen (Liste, Raster; `FileView` von fs-components kennt keine weitere). Ein zweites Gesicht (etwa ein kompaktes oder eine Kachelansicht mit großen Vorschauen) gibt es nicht; das Menü bietet nur, was es gibt. Nicht in dieser Version: gefüllte MIME- und Ordner-Symbole und Vorschaubilder (geplant für 0.0.11), Ziehen mit der Maus, ein Schalter für die Seitenleiste.
- Die Seitenleiste aus 0.0.9 gilt: angeheftete Ordner nach den Namen der XDG-Benutzerordner (farbig), Network sagt `Nothing connected yet` (dort ist nichts gebaut), kein leerer Streifen unter der Statusleiste.
- Gebaut auf fs-components v0.0.13 (eine Quelle, `c97eca0`).

## 0.0.9

### English

- **The long calls no longer freeze the file window.** Rescan, upload, download (and going on with an unfinished upload) run on a worker of the file workbench (fs-components v0.0.12, after `Session::submit`): the window answers while they run, shows "Running...", a transfer row says "running" until the server has answered, and a second start meanwhile is refused with a note (not queued, so nothing is written twice). What was typed is kept; a failed call gives the input back. There is no abort and no progress: the server's contract has neither.
- **Limit that remains:** lists, the folder tree, rename, move, copy, trash and the preview are still called on the interface thread, each with its time limit (30 s; move, copy, restore and purge 15 min). The server answers them while a transfer runs (the connection serves calls side by side), but a server that does not answer holds the window for that time.
- Built on fs-components v0.0.13 (lift; it keeps typed input when a call starts).

### Deutsch

- **Die langen Aufrufe frieren das Dateifenster nicht mehr ein.** Rescan, Hochladen, Herunterladen (und das Fortsetzen eines unfertigen Hochladens) laufen auf einem Arbeiter der Dateiansicht (fs-components v0.0.12, nach `Session::submit`): das Fenster antwortet währenddessen, zeigt „Läuft...“, eine Übertragungszeile steht auf „läuft“, bis der Server geantwortet hat, und ein zweiter Start in der Zeit wird mit Hinweis abgelehnt (nicht eingereiht, damit nichts doppelt geschrieben wird). Getipptes bleibt; ein fehlgeschlagener Aufruf gibt die Eingabe zurück. Es gibt keinen Abbruch und keinen Fortschritt: der Vertrag des Servers hat keines von beiden.
- **Grenze, die bleibt:** Listen, der Ordnerbaum, Umbenennen, Verschieben, Kopieren, Papierkorb und die Vorschau werden weiter im Oberflächen-Thread aufgerufen, jeweils mit Zeitgrenze (30 s; Verschieben, Kopieren, Wiederherstellen und Endgültig löschen 15 min). Der Server beantwortet sie, während eine Übertragung läuft (die Verbindung bedient Aufrufe nebeneinander), aber ein Server, der nicht antwortet, hält das Fenster so lange fest.
- Gebaut auf fs-components v0.0.13 (Anhebung; sie behält Getipptes, wenn ein Aufruf startet).

## 0.0.8

### English

- **The file window is the standard window.** `fs-files` opens the file view; the generated Admin frontend is behind `--admin` or `--facet admin`. `--view list|grid` chooses how it starts, `--rescan` takes over what lies on the disk first.
- **Deliberate change of behaviour: folders first.** Every listing (`list` and `find`) now puts the folders before the files, each group in the order asked for. Before, folders and files were mixed by name. The server takes `Sort.foldersFirst` of the contract (fs-interfaces v0.0.19): the value of the client is respected, and a client that does not write it gets folders first. A client that wants the mixed order sends `false`.
- **Types of files.** The media type is read from the first bytes, then from the ending of the name, then by whether the content reads as text; `application/octet-stream` only when nothing fits. Files taken over by a rescan or uploaded without a type get it.
- The window pins the folders of the storage that have the names of the user folders of the person (`user-dirs.dirs`).
- Built on fs-components v0.0.11 and fs-interfaces v0.0.19 (Blinc fs-blinc-3.1).
- For the typing test only: the optional feature `test-access` (debug builds; fs-components refuses it in a release build) lets the test read what is typed into the fields.

### Deutsch

- **Das Dateifenster ist das Standardfenster.** `fs-files` öffnet die Dateiansicht; das erzeugte Admin-Frontend gibt es mit `--admin` oder `--facet admin`. `--view list|grid` wählt die Startansicht, `--rescan` übernimmt vorher, was auf der Platte liegt.
- **Bewusste Verhaltensänderung: Ordner zuerst.** Jede Auflistung (`list` und `find`) zeigt jetzt die Ordner vor den Dateien, jede Gruppe in der gewünschten Reihenfolge. Vorher waren Ordner und Dateien nach Namen gemischt. Der Server übernimmt `Sort.foldersFirst` des Vertrags (fs-interfaces v0.0.19): der Wert des Clients gilt, ein Client, der ihn nicht schreibt, bekommt Ordner zuerst. Wer die gemischte Reihenfolge will, sendet `false`.
- **Dateitypen.** Der Medientyp wird aus den ersten Bytes gelesen, dann aus der Endung des Namens, dann danach, ob der Inhalt als Text lesbar ist; `application/octet-stream` nur, wenn nichts passt. Das gilt für Dateien, die ein Rescan übernimmt oder die ohne Typ hochgeladen werden.
- Das Fenster heftet die Ordner der Ablage an, die so heißen wie die Benutzerordner der Person (`user-dirs.dirs`).
- Gebaut auf fs-components v0.0.11 und fs-interfaces v0.0.19 (Blinc fs-blinc-3.1).
- Nur für den Tipptest: das optionale Feature `test-access` (Debug-Builds; fs-components verweigert es in einem Release-Build) lässt den Test lesen, was in die Felder getippt wird.
