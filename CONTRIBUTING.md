# Contributing

Thanks for helping! Two ways to contribute:

1. **Suggest a symptom** — open an issue with the exact phrase you googled, your macOS version, and what you expected vs. what happened.
2. **Submit an entry** — copy [templates/gotcha-template.md](templates/gotcha-template.md) into the right cluster folder under `gotchas/`.

## Hard requirements for entries

Every entry must contain **all** sections of the template: Symptom, Myth, Why, Fix, Verify, Undo, Tested, Caveats, Sources. PRs missing any section will not be merged.

- **Tested** must state a date, an exact macOS version, and the architecture — "works on macOS" is not enough. You must have actually run the commands on that system; paste the output in the PR description.
- **Undo** must contain real commands, or an explicit warning that the change is irreversible.
- **Destructive commands** (`rm`, `tmutil delete*`, `mdutil -E`, anything with `sudo`) need a warning, a clearly stated scope, and an inspection command to run beforehand.
- **No security theatre**: entries must not recommend disabling SIP, Gatekeeper (`spctl --master-disable`), or TCC as a "fix".
- File name: the symptom in kebab-case, e.g. `zip-without-ds-store.md`.
- Neutral, non-opinionated language. English only.

## Style

- Symptom title = the phrase a user would actually search for.
- Explain *why* the myth fails, don't just dismiss it.
- One entry = one problem. Related problems get their own files and are cross-linked.
