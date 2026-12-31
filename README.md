# FreeSynergy Files – data package

**Your files stay where you put them, under the names you gave them.**

fs-files is a **data package**: it holds no program code. The files and folders are served by the module `files` (repo `fs-module-files`), which
works on a real local folder through the lib `fs-lib-storage-local`; the program is the description of how to show them.

- `program.toml` – the program file (format fsp/1, hand-written): the program, the module ranges it needs and its frontend; the frontend file under `forms/` carries the header fsf/1.
- `forms/files.toml` – the ONE frontend `files-manager`: the entries of a folder (name, type, size, date) in a grid, a breadcrumb (described, not drawn yet), a toolbar, the menus File and View, the view Trash. See `forms/README.md`.
- `packaging/` (the desktop entry and the frontend metainfo) and `.github/` (the check caller) are kept by hand; the generator is retired.

CI builds the packages on a tag (Linux: noarch RPMs `fs-files` and `fs-frontend-files-files-manager`; Windows: an MSI, not tried by hand). It needs a host that draws the frames `split` and the block `toolbar` (`fs-starter >= 0.9.0`, the version really tried).

## What it can do (slice 1)

- Show the real folder `~/FreeSynergy/Files`: name, type, size, date.
- New folder, rename, move to the trash; the Trash view; restore.
- Files put into the folder from outside appear (the folder is the truth, nothing is copied).

## What is not there yet

Entering a folder does not work yet (a double click empties the list; close and reopen the window). The breadcrumb is not drawn (the window says one part cannot be shown). The name column is headed `Person` and the other column heads may show field names.

No upload, no search, no S3 storage, no sharing, no previews, no move to another folder from the window. See `CHECKLIST.md`.

**State:** working version, only lightly tested, may change.

## What moved

Version 0.0.12 removed the old Rust code (core, server, window, types; 243 files). Nothing is lost: the state before is commit
`3750f2f` (the head of `main` before this change; it stays in the Git history; `v0.0.11` is the last release of the code). The old window, the local socket server and the library crates are not available from this package any more. The function lives on in the lib `fs-lib-storage-local` and the module `fs-module-files`.

## Licence and rules

Dual licensed `MIT OR Apache-2.0` (`LICENSE-MIT`, `LICENSE-APACHE`). `.fs-rules.toml` sets the coding rules the CI gate reads.

Written with the help of Claude (Anthropic).
