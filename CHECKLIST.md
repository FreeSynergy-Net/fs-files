# Open work – fs-files

What is left to complete THIS repo (English; public). Slice 1 is a window over the real folder; the module is `fs-module-files`.

- [ ] 14.12. The block `breadcrumb` has no form and no slot in the block contract (`accepts = []`): the host must draw it from the scope of the page; until then the place `block:files/path` shows `host-error-block-not-built`. Find the owner (fs-kernel-forms / fs-components) and decide. Update 16.12.: the host view of the block exists on `unreviewed/breadcrumb-view-r1` / `-r2` of fs-kernel-components (inside `unreviewed/table-kinds-r7`), not in main yet; the starter 0.8.0 still shows the notice, so this stays open until a starter pins that components state.
- [ ] 14.12. Entering a folder is described as an `activate` action on `files.list`; check that the host opens the scope the answer names (`folder?id=...`) instead of showing a result line. Tried 16.12. (starter 0.9.0, module 0.1.0): it does not; a double click empties the list, no command is sent, Enter only selects, clicking the view entry does not bring the list back.
- [ ] 14.12. Texts: the `[[message]]` rows use program-local names (`files-*`); no shared common text set (`common.new` ...) exists (see fs-tasks CHECKLIST, text objects). Fold them when it exists.
- [ ] 14.12. Icon names: the program sets none (the host takes them from the command); add the freedesktop names (`folder`, `folder-new`, `edit-delete`, `document-open`, `edit-undo` for restore) once the forms schema has a place for an icon name.
- [ ] 14.12. Move to another folder (`files.move`) is served by the module but not bound: it needs a folder picker (the parameter is a folder id).
- [ ] 14.12. Not in slice 1, to be built in the module and lib first: upload and resumable uploads, search, sorting by type, S3 storage, rescan as a command, sensitive-file marks, sharing, previews, sidebar of pinned folders, grid face.
- [ ] 16.12. INTERIM: the toolbar [[message]] copies (files-folder-create, files-rename, files-trash, files-restore, as in this repo) exist only because the host asks the dashed key first; when the host asks the module's own text key `files.cmd.<name>` (or modules ship the dashed key) these [[message]] copies are deleted in the same go. Owner: forms host (C2, fs-kernel-forms crates/fs-forms-run/src/word_key.rs) + module owners.
- [ ] 16.12. Table kind: switch the file list from block `grid` to block `row-table` (sortable head, column choice) once `unreviewed/table-kinds-r7` of fs-kernel-components is in main and a starter draws it; the description change is one word in `forms/files.toml` (both pages).
- [ ] 16.12. Start proof: with the starter 0.8.0 and the module files service next to it the window lists the real folder (`fs-starter <path of this repo>`; the installed command `fs-files` comes with the package). Open there: the module has no packed texts (`module-texts-broken`, the column heads show the field names `kind size modified type` and the first column head `Person`), and a module `person` >= 0.6.3 must be installed (`module-requires-too-old`).
- [ ] 20.12. Entering a folder: module files 0.2.0 now offers `files.list` on a living folder row (floor raised in 0.0.13), but the released window still sends nothing on a double click; re-try with a starter and frontend that send the row, then fix the `activate` description or close the card above.
- [ ] 20.12. Not tried in a window: the module floor 0.2.0 was only checked by the retired blueprint tool; do the start proof (card above) once with module files 0.2.0 installed.
- [ ] 20.12. deb / zip / setup.exe: not built for this data package (they existed up to v0.0.11, the old code program). Owner: fs-tool-release (card there: noarch .deb for `kind: data`); this repo changes nothing.

## Belongs to the module, move to its CHECKLIST on its next head

- [ ] 21.12. Compare-and-swap replace command · The files module lacks `file.replace(expect)`, the compare-and-swap write (`StorageReplace`, step TV-M2); today `commit`, `publish` and `relocate` never replace
- [ ] 21.12. Export command for each module plus bulk export from the gallery · Each module offers an export in open formats, and the gallery can export many items as one job; the archive format is still undecided (open point F-N1)
- [ ] 21.12. Files online only for shared files with rights · Files can be online only with rights and only for shared files, similar to S3 (ADR 0070)
- [ ] 21.12. Files program reads the database and creates export files · Export is complete and in open formats
- [ ] 21.12. Files server opens the object file without key provider · The files server opens its object database without a key provider, which goes against the architecture decisions; fix with the vault stage 2
- [ ] 21.12. Files shows every module's objects as a gallery · Two-dimensional first, three-dimensional later
- [ ] 21.12. Files: no pretend protection; the operator (root) can read; real hiding only encrypted with keys held by a person (fs-vault later); admin rule in FILES-N/0070/Conformance to change · User decision 23.11. (question 16); the document change is open
- [ ] 21.12. Folder for every group and every person · Groups and persons each get a folder; admins can see the files structure
- [ ] 21.12. Forgetting: encrypted blobs and versions · Files blobs and versions encrypted with a section key
- [ ] 21.12. Local rename and delete in files · Files may rename and delete locally without a trash bin before alpha; the safety is working rights; delete always asks yes or no
- [ ] 21.12. Own address scheme for files · Should files use their own address scheme instead of file:/// and https:// (decision needed)
- [ ] 21.12. Read a file as text · The files module lacks `file.read-text`, a bounded read of a text file as a text value; `Transfer.open` returns a blob, so reading works in pages but no command answers a file as text
- [ ] 21.12. Real file system or restricted view · Files shows the whole real file system or a restricted view for strangers; each connected module appears as a gallery (pictures from the database, people from people, fonts) with import into the database and export to files; everything selectable
- [ ] 21.12. S3 backend lost on restart · The S3 access is not stored, so the backend is gone after a restart (no own program configuration exists); solved by the S3 secret id step
- [ ] 21.12. Saving writes to the database; only export writes files · No program offers "save as file"; the files program reads module data through the module contract (gallery), and exports from there
- [ ] 21.12. Secrets kept outside the vault stay a card · the S3 config holds keys as plain text and is cloneable; whether they are stored is not traced
- [ ] 21.12. Standard handler declaration for embedded objects · Files uses the handler declaration to fetch a missing module through the store and catalog
- [ ] TS-5c: Put the fs-files S3 config on Secret<T> with an fs-identity token, so the S3 access survives restarts (TS-5c).
- [ ] Fix the fs-files S3 backend losing its access on restart; the access is not stored today, so fix it through TS-5c.
- [ ] Stop fs-files-server opening objects.db without a KeyProvider (program.rs:86); do it together with vault stage 2.
- [ ] VG-6: VG-6: Encrypt files blobs and their versions with the section key.
- [ ] Switch fs-files `file.tag` (`file_later.rs:35`) to the module tag with no own list, once the module tag exists.

Prepared with the help of an AI assistant (Claude).
- [ ] 01.01. Packaging/release: no release workflow and no windows gate now (the generated ones read the removed scaffold or ran the retired blueprint check): a release workflow comes with `fs-ci package` (the spec check wants program.toml as a plain file with the package's name and version); no tag before it exists. The legal-path gate for Windows comes with the data mode of the shared check.
