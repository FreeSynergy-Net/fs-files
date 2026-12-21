# Open work – fs-files

What is left to complete THIS repo (English; public). Slice 1 is a window over the real folder; the module is `fs-module-files`.

- [x] 14.12. `fs-module-files` is not in the blueprint catalog yet (`fs-tool-release` `crates/fs-blueprint/catalog/fs.toml`, module `files`, tags), so `fs-blueprint check` says `module-unknown{name=files}` until that row exists; a step of the owner of fs-tool-release. The module needs a tag first (its release waits for the storage contract, see its CHECKLIST). Done 16.12.2026: module 0.1.0 released; `[ci] release` raised to fs-tool-release `d987828f`, which has the row.
- [x] 14.12. `[contract] id` in `scaffold.toml` is the placeholder `0x0000000000000000`: the program contract id of `files` is not assigned yet (fs-groups has a real one); take it from the owner of the contract ids. Done 14.12.2026: name-derived placeholder (sha256 of `net.freesynergy.Files`, first 8 bytes, top bit set), like fs-recipes.
- [ ] 14.12. The block `breadcrumb` has no form and no slot in the block contract (`accepts = []`): the host must draw it from the scope of the page; until then the place `block:files/path` shows `host-error-block-not-built`. Find the owner (fs-kernel-forms / fs-components) and decide. Update 16.12.: the host view of the block exists on `unreviewed/breadcrumb-view-r1` / `-r2` of fs-kernel-components (inside `unreviewed/table-kinds-r7`), not in main yet; the starter 0.8.0 still shows the notice, so this stays open until a starter pins that components state.
- [ ] 14.12. Entering a folder is described as an `activate` action on `files.list`; check that the host opens the scope the answer names (`folder?id=...`) instead of showing a result line. Tried 16.12. (starter 0.9.0, module 0.1.0): it does not; a double click empties the list, no command is sent, Enter only selects, clicking the view entry does not bring the list back.
- [ ] 14.12. Texts: the `[[message]]` rows use program-local names (`files-*`); no shared common text set (`common.new` ...) exists (see fs-tasks CHECKLIST, text objects). Fold them when it exists.
- [ ] 14.12. Icon names: the program sets none (the host takes them from the command); add the freedesktop names (`folder`, `folder-new`, `edit-delete`, `document-open`, `edit-undo` for restore) once the forms schema has a place for an icon name.
- [ ] 14.12. Move to another folder (`files.move`) is served by the module but not bound: it needs a folder picker (the parameter is a folder id).
- [ ] 14.12. Delete for good (`files.delete`, only for what is in the trash) is served but not bound; bind it in the trash view with a confirm once wanted.
- [ ] 14.12. Not in slice 1, to be built in the module and lib first: upload and resumable uploads, search, sorting by type, S3 storage, rescan as a command, sensitive-file marks, sharing, previews, sidebar of pinned folders, grid face.
- [ ] 14.12. Windows: the package job of the generated `windows.yml` runs in CI only; not tried by hand.

- [ ] 16.12. INTERIM: the toolbar [[message]] copies (files-folder-create, files-rename, files-trash, files-restore, as in this repo) exist only because the host asks the dashed key first; when the host asks the module's own text key `files.cmd.<name>` (or modules ship the dashed key) these [[message]] copies are deleted in the same go. Owner: forms host (C2, fs-kernel-forms crates/fs-forms-run/src/word_key.rs) + module owners.
- [ ] 16.12. Table kind: switch the file list from block `grid` to block `row-table` (sortable head, column choice) once `unreviewed/table-kinds-r7` of fs-kernel-components is in main and a starter draws it; the description change is one word in `forms/files.toml` (both pages).
- [ ] 16.12. Start proof: with the starter 0.8.0 and the module files service next to it the window lists the real folder (`fs-starter <path of this repo>`; the installed command `fs-files` is made by the RPM, `fs-blueprint package rpm`). Open there: the module has no packed texts (`module-texts-broken`, the column heads show the field names `kind size modified type` and the first column head `Person`), and a module `person` >= 0.6.3 must be installed (`module-requires-too-old`).
- [ ] 20.12. Entering a folder: module files 0.2.0 now offers `files.list` on a living folder row (floor raised in 0.0.13), but the released window still sends nothing on a double click; re-try with a starter and frontend that send the row, then fix the `activate` description or close the card above.
- [ ] 20.12. Not tried in a window: the module floor 0.2.0 was only checked with `fs-blueprint check --drift`; do the start proof (card above) once with module files 0.2.0 installed.
- [ ] 20.12. deb / zip / setup.exe: not built for this data package (they existed up to v0.0.11, the old code program). Owner: fs-tool-release (card there: noarch .deb for `kind: data`); this repo changes nothing.

Prepared with the help of an AI assistant (Claude).
- [ ] 21.12. Add a checklist file · No CHECKLIST.md on origin, so open work of this program is not visible anywhere
- [ ] 21.12. Breadcrumb and "Person" column heading in the files program · the card for the breadcrumb and the column header was next after 0.0.12
- [ ] 21.12. Breadcrumb block has no form and no slot in the block contract · The host must draw it from the scope of the page; the host view exists on unreviewed branches of fs-kernel-components and is not in main; the starter still shows a notice. (started)
- [ ] 21.12. Build deb, zip and setup.exe for the data package · Not built since the old code program (up to v0.0.11); the owner is fs-tool-release, which needs a noarch deb for kind data.
- [ ] 21.12. Compare-and-swap replace command · The files module lacks `file.replace(expect)`, the compare-and-swap write (`StorageReplace`, step TV-M2); today `commit`, `publish` and `relocate` never replace
- [ ] 21.12. Delete for good (files.delete, only for items in the trash) is served but not bound · Bind it in the trash view with a confirm once wanted.
- [ ] 21.12. Export command for each module plus bulk export from the gallery · Each module offers an export in open formats, and the gallery can export many items as one job; the archive format is still undecided (open point F-N1)
- [ ] 21.12. Files conversion: blueprint, forms description, zero handcode, release
- [ ] 21.12. Files online only for shared files with rights · Files can be online only with rights and only for shared files, similar to S3 (ADR 0070)
- [ ] 21.12. Files program reads the database and creates export files · Export is complete and in open formats
- [ ] 21.12. Files program slice 1 scope · slice 1 has no upload, S3, search or preview; those come later
- [ ] 21.12. Files server opens the object file without key provider · The files server opens its object database without a key provider, which goes against the architecture decisions; fix with the vault stage 2
- [ ] 21.12. Files shows every module's objects as a gallery · Two-dimensional first, three-dimensional later
- [ ] 21.12. Files: no pretend protection; the operator (root) can read; real hiding only encrypted with keys held by a person (fs-vault later); admin rule in FILES-N/0070/Conformance to change · User decision 23.11. (question 16); the document change is open
- [ ] 21.12. Folder for every group and every person · Groups and persons each get a folder; admins can see the files structure
- [ ] 21.12. Forgetting: encrypted blobs and versions · Files blobs and versions encrypted with a section key
- [ ] 21.12. Harden file name checks and test path escapes for read-only storage · Make the file name check reject tricky names (zero-width and bidi characters, Windows reserved names such as CON, trailing dots or spaces) and test path escapes and symlinks also on read-only storage (local, S3, WebDAV), as the storage review of 23.11. asked before step 5e-3
- [ ] 21.12. Icon names by freedesktop name (folder, folder-new, edit-delete, document-open, edit-undo) · Once the forms schema has a place for an icon name.
- [ ] 21.12. Local rename and delete in files · Files may rename and delete locally without a trash bin before alpha; the safety is working rights; delete always asks yes or no
- [ ] 21.12. Move file write.rs into the module when moving to the module · R-4: fs-files write.rs duplication to remove, only during the move into the module
- [ ] 21.12. Move to another folder (files.move) is served but not bound · Needs a folder picker, since the parameter is a folder id.
- [ ] 21.12. Old files program nearly finished · The old files program is almost finished and should be carried over when it is little work
- [ ] 21.12. Own address scheme for files · Should files use their own address scheme instead of file:/// and https:// (decision needed)
- [ ] 21.12. Read a file as text · The files module lacks `file.read-text`, a bounded read of a text file as a text value; `Transfer.open` returns a blob, so reading works in pages but no command answers a file as text
- [ ] 21.12. Real file system or restricted view · Files shows the whole real file system or a restricted view for strangers; each connected module appears as a gallery (pictures from the database, people from people, fonts) with import into the database and export to files; everything selectable
- [ ] 21.12. Reconcile version numbers · Cargo workspace says 0.0.11, README says 0.0.10 in progress with latest tag v0.0.9; they are not reconciled on origin
- [ ] 21.12. Reduce random test run count in confined_restart · fs-files confined_restart.rs (10,001 iterations) to reduce, same as the planning follow-up
- [ ] 21.12. Refused index reason is swallowed · the reason for a refused index is dropped (build.rs:42, errors.rs:65); a test with a damaged index is asked for
- [ ] 21.12. replaced_by empty for files and groups in the old-stock list (release gate "programs have no code"); files is the only program with a Windows asset, so its successor must keep Windows · open
- [ ] 21.12. Replacement for the Blinc fork crates without blinc-app-fix or blinc-layout-fix (later)
- [ ] 21.12. S3 backend lost on restart · The S3 access is not stored, so the backend is gone after a restart (no own program configuration exists); solved by the S3 secret id step
- [ ] 21.12. Saving writes to the database; only export writes files · No program offers "save as file"; the files program reads module data through the module contract (gallery), and exports from there
- [ ] 21.12. Secrets kept outside the vault stay a card · the S3 config holds keys as plain text and is cloneable; whether they are stored is not traced
- [ ] 21.12. Standard handler declaration for embedded objects · Files uses the handler declaration to fetch a missing module through the store and catalog
- [ ] 21.12. Start proof of module files 0.2.0 in a window · Only checked with fs-blueprint check --drift so far.
- [ ] 21.12. Switch the file list from block grid to block row-table (sortable head, column choice) · Waits for table-kinds-r7 in main and a starter that draws it; a one-word change in forms/files.toml.
- [ ] 21.12. Texts: the message rows use program-local names (files-*) · Fold them into the shared common text set when it exists.
- [ ] 21.12. Toolbar copies (files-folder-create, files-rename, files-trash, files-restore) exist only because the host asks the dashed key first · Delete them when the host asks the module text key files.cmd.<name>; owner: forms host.
- [ ] 21.12. Windows package job of the generated windows.yml is run in CI only, not tried by hand
- [ ] 21.12. CHANGELOG correction for picture mode · Land the CHANGELOG correction together with the folder-opening change.
- [ ] 21.12. Empty fs-files after the file manager workbench is removed · Empty fs-files when the big file manager workbench in fs-components (about 6900 lines) is removed, but only after a new picture exists.
- [ ] 21.12. Files module cards from review · Add a permit profile for read-only seats; FilesRules::new should fail closed (deny all) instead of panicking on embedded data; names dropped and sort by type refused, keep.
- [ ] 21.12. Files program first-slice acceptance · Acceptance of the files program slice (folder list, breadcrumb, new folder, rename, trash, restore) is pending.
- [ ] 21.12. Files program startable demo · The startable demo branch needs a picture in the demo folder. (started)
- [ ] 21.12. Folder cannot be entered in fs-files · Double-click empties the list and sends no command, Enter only selects; the open trigger is not wired in forms. Needed: a forms open-gesture branch, a starter open-scope writer, and the files.list record plus files.toml open trigger; files.list must take the call's record as folder (module-files 0.1.1); then forms 0.13.0 opens the scope. (started)
- [ ] 21.12. Program description for fs-files · Forms rows, breadcrumb, menu, texts, icon names, packaging.
