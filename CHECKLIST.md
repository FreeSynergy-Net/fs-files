# Open work – fs-files

What is left to complete THIS repo (English; public). Slice 1 is a window over the real folder; the module is `fs-module-files`.

- [ ] 14.12. `fs-module-files` is not in the blueprint catalog yet (`fs-tool-release` `crates/fs-blueprint/catalog/fs.toml`, module `files`, tags), so `fs-blueprint check` says `module-unknown{name=files}` until that row exists; a step of the owner of fs-tool-release. The module needs a tag first (its release waits for the storage contract, see its CHECKLIST).
- [x] 14.12. `[contract] id` in `scaffold.toml` is the placeholder `0x0000000000000000`: the program contract id of `files` is not assigned yet (fs-groups has a real one); take it from the owner of the contract ids. Done 14.12.2026: name-derived placeholder (sha256 of `net.freesynergy.Files`, first 8 bytes, top bit set), like fs-recipes.
- [ ] 14.12. The block `breadcrumb` has no form and no slot in the block contract (`accepts = []`): the host must draw it from the scope of the page; until then the place `block:files/path` shows `host-error-block-not-built`. Find the owner (fs-kernel-forms / fs-components) and decide. Update 16.12.: the host view of the block exists on `unreviewed/breadcrumb-view-r1` / `-r2` of fs-kernel-components (inside `unreviewed/table-kinds-r7`), not in main yet; the starter 0.8.0 still shows the notice, so this stays open until a starter pins that components state.
- [ ] 14.12. Entering a folder is described as an `activate` action on `files.list`; check that the host opens the scope the answer names (`folder?id=...`) instead of showing a result line.
- [ ] 14.12. Texts: the `[[message]]` rows use program-local names (`files-*`); no shared common text set (`common.new` ...) exists (see fs-tasks CHECKLIST, text objects). Fold them when it exists.
- [ ] 14.12. Icon names: the program sets none (the host takes them from the command); add the freedesktop names (`folder`, `folder-new`, `edit-delete`, `document-open`, `edit-undo` for restore) once the forms schema has a place for an icon name.
- [ ] 14.12. Move to another folder (`files.move`) is served by the module but not bound: it needs a folder picker (the parameter is a folder id).
- [ ] 14.12. Delete for good (`files.delete`, only for what is in the trash) is served but not bound; bind it in the trash view with a confirm once wanted.
- [ ] 14.12. Not in slice 1, to be built in the module and lib first: upload and resumable uploads, search, sorting by type, S3 storage, rescan as a command, sensitive-file marks, sharing, previews, sidebar of pinned folders, grid face.
- [ ] 14.12. Windows: the package job of the generated `windows.yml` runs in CI only; not tried by hand.

- [ ] 16.12. INTERIM: the toolbar [[message]] copies (files-folder-create, files-rename, files-trash, files-restore, as in this repo) exist only because the host asks the dashed key first; when the host asks the module's own text key `files.cmd.<name>` (or modules ship the dashed key) these [[message]] copies are deleted in the same go. Owner: forms host (C2, fs-kernel-forms crates/fs-forms-run/src/word_key.rs) + module owners.
- [ ] 16.12. Table kind: switch the file list from block `grid` to block `row-table` (sortable head, column choice) once `unreviewed/table-kinds-r7` of fs-kernel-components is in main and a starter draws it; the description change is one word in `forms/files.toml` (both pages).
- [ ] 16.12. Start proof: with the starter 0.8.0 and the module files service next to it the window lists the real folder (`fs-starter <path of this repo>`; the installed command `fs-files` is made by the RPM, `fs-blueprint package rpm`). Open there: the module has no packed texts (`module-texts-broken`, the column heads show the field names `kind size modified type` and the first column head `Person`), and a module `person` >= 0.6.3 must be installed (`module-requires-too-old`).

Prepared with the help of an AI assistant (Claude).
