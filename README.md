<p align="center">
  <img src="assets/ghost.png" alt="macOS Gotchas mascot - a ghost holding a .DS_Store file" width="180">
</p>

# macOS Gotchas

**Problem-first fixes for surprising macOS behavior — with myths, undo steps, and tested versions.**

Every entry starts from the *symptom* you'd type into Google, busts the myth you'll find in decade-old forum answers, gives a verified fix, tells you **how to undo it**, and states exactly **which macOS version it was tested on and when**.

## Find your symptom

### Files & archives

- [My ZIP file contains `__MACOSX` and `.DS_Store` junk on Windows](gotchas/files-and-archives/zip-without-ds-store.md)

*More entries are on the way — clusters planned: apps & quarantine ("App is damaged"), storage ("System Data is huge"), Finder, networking (DNS cache), keyboard input, terminal & shell. Suggest a symptom via issues.*

## Why this repo exists

The top StackOverflow question about ZIP junk alone has 234,000 views. Threads date back to 2006. Yet most advice online is missing three things:

1. **Myth** — what popular fix *doesn't* work and why (e.g. `zip -X` and `ditto --norsrc` do not solve the ZIP problem — tested).
2. **Undo** — how to get back to the previous state. Most `defaults write` guides never tell you.
3. **Tested** — an exact macOS version and date. macOS changes: for example, the classic `lsregister -kill` recipe was *removed* from macOS 26 Tahoe.

## Entry format

```
Symptom → Myth → Why it happens → Fix → Verify → Undo → Tested → Caveats → Sources
```

See the [entry template](templates/gotcha-template.md).

## How this is made

AI agents help with research, drafting and regression checks. **Every command in every entry is verified by a human on a physical Mac** before it lands here, and each entry carries the exact version and date of that test. Mistakes happen anyway — corrections are tracked openly in issues.

## Licenses

- Code and scripts: [MIT](LICENSE-CODE)
- Text and documentation: [CC BY 4.0](LICENSE-CONTENT) — reuse freely, attribution with a link required.

Not affiliated with Apple.
