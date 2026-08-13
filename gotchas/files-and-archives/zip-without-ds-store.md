# Symptom: my ZIP contains `__MACOSX` and `.DS_Store` junk when opened on Windows

You zip a folder on a Mac and send it to someone on Windows or Linux. They see a `__MACOSX` folder, `.DS_Store` files scattered through every directory, and dozens of files starting with `._`. None of this is visible on your Mac.

## Myth

- **"Use `zip -X`."** No. `-X` only strips extra file attributes (uid/gid, timestamps) from ZIP headers. The reason `zip -rX archive.zip *` *appears* to work is that the shell's `*` glob doesn't match dotfiles — the junk isn't excluded, it's accidentally not selected.
- **"Use `ditto -c -k --norsrc`."** Half-right. It stops macOS from *generating* AppleDouble (`._*`) metadata entries, but it still packs every physically existing `.DS_Store` and `._*` file into the archive. `ditto` has no exclude patterns at all. (Tested — see below.)
- **"Disable Gatekeeper / install a cleaner app."** Unrelated and unnecessary.

## Why it happens

- `.DS_Store` are real files Finder writes into every folder it displays (view settings, icon positions).
- `._*` files are AppleDouble containers holding extended attributes for filesystems that can't store them natively.
- The `__MACOSX` folder is created **only by Finder's "Compress" command** — the `zip` CLI never creates it. If it shows up in a CLI-built archive, the junk was already sitting in your source tree (e.g. extracted from someone else's Finder-made ZIP).

## Fix

One alias in `~/.zshrc`:

```sh
alias xzip='rm -f "../$(basename "$PWD").zip" && zip -r "../$(basename "$PWD").zip" . -x "*.DS_Store" -x "__MACOSX*" -x "._*" -x "*/._*" && echo "ZIP ready (clean)"'
```

`cd` into the folder, run `xzip`, and a clean archive named after the folder appears next to it. Hidden files you actually want (`.env`, `.htaccess`) stay in.

Two details that most snippets on the internet get wrong:

1. `-x "*/._*"` — without it, nested AppleDouble files (`subfolder/._image.psd`) sail right in; the bare `._*` pattern only matches at the archive root.
2. `rm -f` first — `zip -r` *appends* to an existing archive. Without a fresh build, a file you deleted from the folder silently stays in the ZIP. That is how you re-ship something you thought you removed.

## Verify

```sh
unzip -l ../yourfolder.zip | grep -E "__MACOSX|\.DS_Store|/\._|^\s+\S+\s+\S+\s+\S+\s+\._" || echo "clean"
```

## Undo

The source folder is never touched. To undo, delete the archive:

```sh
rm ../yourfolder.zip
```

## Tested

- 2026-08-13 · macOS 26 (Tahoe) 26.6.1 · Apple Silicon · zsh 5.9 · zip 3.0
- Verified empirically: junk exclusion incl. nested `._*`, fresh-build behavior, `ditto --norsrc` counter-test (it still packed `.DS_Store`).

## Caveats

- The alias builds the archive *next to* the folder (in the parent directory), overwriting a same-named ZIP there.
- `zip` follows the current directory: run it from the folder you want packed.
- For distribution to systems that reject `Icon\r` or `Thumbs.db`, add further `-x` patterns as needed.

## Sources

- [StackOverflow: "Mac zip compress without __MACOSX folder?" (234k views)](https://stackoverflow.com/questions/10924236/mac-zip-compress-without-macosx-folder)
- [Ask Different: "How to compress a zip archive without .DS_Store and __MACOSX" (158k views)](https://apple.stackexchange.com/questions/239578/how-to-compress-a-zip-archive-without-ds-store-and-macosx-files-folders-in-ma)
- [CPython issue #117829 — zipapp packs .DS_Store](https://github.com/python/cpython/issues/117829)
- Backstory: [Everyone Has Written This Script. Nobody Has Shipped It.](https://medium.com/@kwaczynski.pawel/everyone-has-written-this-script-nobody-has-shipped-it-9b15393aa41a)
