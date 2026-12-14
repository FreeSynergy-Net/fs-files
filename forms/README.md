# fs-files: forms description of the frontend

| File | Frontend id | What |
|---|---|---|
| `files.toml` | `files-manager` | the entries of one folder in a grid (name, type, size, date), a breadcrumb, a toolbar; menus File and View; views files and trash |

Layout format 4. Words of commands come from the module `files`; the texts of the frontend are `[[message]]` rows (en, de) with names local to this program (`files-*`): no shared common text set exists yet. Icon names are not set here (the host takes them from the icon set by the freedesktop name of the command). Nothing of an entry is kept in this package.

| Command (module files) | Where in the frontend |
|---|---|
| `files.list` | opening a folder (activate on a row or a breadcrumb step); the pages read scopes `root` and `trash` |
| `files.folder.create` | File menu, toolbar, first-folder button of the empty page |
| `files.rename` | File menu (F2), toolbar, row menu |
| `files.trash` | File menu (Delete), toolbar, row menu |
| `files.restore` | File menu and toolbar of the trash view |
| `files.get`, `files.move`, `files.delete` | not bound in slice 1 (see `CHECKLIST.md`) |
