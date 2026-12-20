# Qoder — Daintree plugin

Standalone, user-scope Daintree plugin that registers the **Qoder** CLI as a named,
launchable Daintree agent. Maintained by Digital Frontier; the vendor is named only as
CLI provenance.

## What it registers

- **One agent entry**: `qoder` — the supported canonical launcher for the Qoder CLI,
  npm package `@qoder-ai/qodercli`. No `qodercli` compatibility alias is shipped (unproven),
  and the separate China product (`qodercn`, `@qodercn-ai/qoderclicn`) is out of scope.
- **One capability**: `agent:register`.
- **One prompt form**, both Daintree launch modes, `qoder -p <prompt>` with
  `exits-after-reply`: a no-prompt launch opens the CLI's bare TUI; a prompt-bearing launch
  is one-shot plain text.

The manifest omits `scope` on purpose: this is a user-scope plugin, and Daintree rejects
`contributes.agents` in project scope.

## Static readiness

This branch is **statically ready**: the manifest, icon and README are the committed
package, written against the pinned Daintree plugin schema and the pinned public Qoder CLI
docs. **Nothing has been executed**: the plugin was not installed, the `qoder` binary was
never fetched, run or version-checked, and no launch was observed. Daintree-side behavior
(lookup, refusal, prompt-form projection) and the CLI's actual support are separate
questions, and this plugin only commits to the former as a projection. Expected package
members:

- `plugin.json` — the manifest (pinned `$schema` at `65dbea3a`, `engines.daintree >=0.54.0`)
- `icons/qoder.svg` — original, abstract agent icon (no upstream artwork)
- `README.md` — this file

`EVIDENCE.md` and `fixtures/` are working evidence, not package members; the root
`.dntrignore` excludes them from the packaged plugin.

## Evidence

- `EVIDENCE.md` — citations to the pinned Daintree plugin docs and the pinned public Qoder
  CLI docs, the holds, and what was deliberately not done.
- `fixtures/launch-v1.json` — inert `schemaVersion: 1` projection fixture (not read by
  Daintree): both launch modes, no-prompt / plain / quoted prompts, and the negatives
  (option-like, subcommand-like, launcher missing, detection unsupported, MCP
  unsupported, no automatic approval, flags after the form, alias and China-package
  exclusions).

## Holds

Route / effort / launch controls (the custom-models doc is a catalog-guided BYOK wizard,
not proof of an arbitrary URL or Flynn route), genuine interactive follow-up and
cancellation (separate from the one-shot form; held for proof), option-like and
subcommand-like parser behavior, and native identity / CLI policies. See `EVIDENCE.md` §4.
