# EVIDENCE — digitalfrontier.qoder

Source of record for the manifest decisions in `plugin.json`. Two kinds of evidence are kept strictly separate in this file and in `fixtures/launch-v1.json`:

- **Daintree projection** — what Daintree does with the manifest, from the pinned Daintree plugin docs (read before editing; copied locally to PA scratch).
- **Qoder CLI support** — what the CLI actually accepts, from the pinned public Qoder CLI docs.

Nothing below is an observed run: the `qoder` binary was never installed, executed or version-checked in this work, no smoke test was run, and no package was fetched, built or invoked. Where the Qoder docs do not prove a behavior, the manifest omits it and this file records the hold.

## 1. Pinned Daintree docs (projection)

Read from the local PA-scratch copy, in this order: `agent-brief.md`, `getting-started.md`, `contribution-excerpt.txt`, `schema-excerpt.txt`.

| Decision | Projection evidence |
| --- | --- |
| `scope` omitted | This is a standalone user-scope plugin, not committed to a project's `.daintree/plugins/`. The agent brief is explicit: a project plugin **requires** `scope: "project"` (refused as `project_scope_required` without it), and the same manifest installed to user scope is refused the other way. So for a user-scope plugin the field is omitted. |
| `contributes.agents` only exists in user scope | The agent brief lists `agents` among the six contribution types **refused** under `scope: "project"`. A project plugin may not register an agent at all; this plugin cannot carry the scope, so user scope (no field) is the only shape in which the one agent entry is legal. |
| Exactly one capability: `agent:register` | The contribution excerpt: the agents contribution "Requires the `agent:register` capability, which is surfaced to the user at install time." No other capability is declared. |
| Exactly one agent entry | Schema: `contributes.agents` is an array of strict `AgentContributionSchema` objects. This manifest carries one entry; a second would be additive for new IDs only and is out of scope for this plugin. |
| `$schema` pin at `65dbea3a71e9cf6dc4f312cea5387f400000689e` | The manifest's `$schema` is immutable for this plugin, pinned to the full commit `65dbea3a71e9cf6dc4f312cea5387f400000689e` of the Daintree plugin schema URL rather than a moving ref, so validation is stable across host releases. |
| `engines.daintree >=0.54.0` | Open-ended lower bound, per the agent-brief rule that the range is advisory but a caret is never. The floor `>=0.54.0` is the minimum release this manifest is written against; it is declared, not proven against a running host. |
| `command: "qoder"` | Contribution excerpt: a bare binary name resolved on `PATH`, safe-id pattern. `qoder` is the supported canonical launcher named in the Qoder installation docs (below). |
| `packages.npm: "@qoder-ai/qodercli"` | Contribution excerpt: `packages` names the packages the CLI ships as (`npm` a bare or scoped package name, ≤214 chars). This is a name for Daintree's off-`PATH` install lookup; it is not an install instruction and no fetch happens. The China package `@qodercn-ai/qoderclicn` is a different product and is excluded (hold, §3). |
| `initialPromptForm` both modes, `["-p", "{prompt}"]`, `exits-after-reply` | Schema: `initialPromptForm` is a strict object with **both** `interactive` and `headless`, each a strict prompt form; `args` is 1–20 entries and must contain `{prompt}` exactly once, as a whole arg (schema refinement), so `--task={prompt}`-style embedding is rejected. Contribution excerpt: the form's `caveat` is one of `may-be-ignored` / `exits-after-reply`, "as you observed it" — `exits-after-reply` is what the Qoder one-shot docs say (below), held as a declared observation. |
| No `detection` | Contribution excerpt: "Without a `detection` block it runs as a plain named terminal whose working/waiting state Daintree doesn't track." No detection behavior of the Qoder CLI was read, so none is declared. |
| No `launchMcp` | Contribution excerpt: the documented formats are `claude-mcp-config`, `codex-config-overrides`, `gemini-system-defaults`, `qwen-mcp-config`, `opencode-config-content`, `copilot-additional-mcp-config`, `amp-mcp-config`, `vibe-mcp-servers-env`, and "Declare the one your CLI actually merges." No Qoder doc was read that proves it merges any of these; the manifest therefore declares none, and the agent is never handed MCP servers at launch (contribution excerpt: "a plugin agent [without `launchMcp`] is never handed Daintree's own MCP servers or any plugin's agent MCP credentials at launch"). |
| No `permissionBypassArgs` | Contribution excerpt: declaring them turns nothing on — they are added only to a launch whose resolved Skip-permission-prompts setting is on, and the agent becomes eligible for the global switch. Nothing was read proving which option Qoder takes to skip prompts, so none is declared and no prompt-skip is possible from this manifest. |
| No `executableNames` | Contribution excerpt: omitted, a bare lowercase `command` claims its own name. Declared only the command's own name; no extra names were read as identifying the CLI. |
| No `resume` | The official CLI reference/FAQ documents resume flags, but capture, cwd/identity and exact-version restore lack proof, and Daintree's own resume contract (a flag that refuses an unseen id fails on untouched panes per the contribution excerpt) cannot be satisfied from the docs alone; none is declared. |
| No `nativePaths` | Contribution excerpt: each path must end in the command and start at a documented root. The Qoder installation docs were read only for the bare npm install path; no native install location was read, so none is declared. |
| `color` / `iconId` | Schema: `color` is required, 6-digit hex; `iconId` is 1–64 chars and accepts a plugin-local custom SVG (`"./icons/qoder.svg"`). The SVG is original and abstract; no upstream logo or artwork is copied. |

## 2. Pinned public Qoder CLI docs (support)

All four reads are of the public **international** docs at docs.qoder.com.

| Doc | What it documents | What the manifest does with it |
| --- | --- | --- |
| `docs.qoder.com/cli/installation` | Bare install of the TUI, sign-in, and update. Gives the package name `@qoder-ai/qodercli` and the canonical launcher name `qoder` (supported canonical launcher). The version pin `1.1.111` comes from the npm registry listing of that package, not from the installation docs. | `command: "qoder"`, `packages.npm: "@qoder-ai/qodercli"`. The sign-in and update flows are user-side CLI behavior; nothing in the manifest configures credentials or versions. No vendor CLI or version is shipped, checked or asserted. |
| `docs.qoder.com/cli/cli-reference` | A positional prompt switches the CLI to noninteractive. The official CLI reference/FAQ does document resume flags; the plugin omits them because capture, cwd/identity and exact-version restore lack proof — documenting a flag is not proof of Daintree's resume semantics for it. | The manifest uses the explicit `[-p, {prompt}]` form in **both** Daintree modes with `exits-after-reply`, so it does not depend on the positional behavior. No-prompt launches open the bare TUI per the installation docs; that is the documented default, not a claimed Daintree-pane behavior. |
| `docs.qoder.com/cli/run-in-scripts` | `qoder -p VALUE` is a one-shot plain-text mode; confirmation-required actions are denied according to the effective configured permissions. | Both `initialPromptForm` modes are `["-p", "{prompt}"]`. The `exits-after-reply` caveat is held as a declared observation of this doc's one-shot behavior, not an observed run. The doc's permission statement is why the manifest declares **no** `permissionBypassArgs`: confirmation-required actions stay under the CLI's effective configured permissions. |
| `docs.qoder.com/cli/custom-models` | A plan/account catalog-guided BYOK wizard. | **Held.** This is not proof of an arbitrary custom model URL, and not proof of any Flynn route, effort level or launch control. No `route`, effort or control field exists in the plugin schema to declare from, and none is invented. |

### Not read as evidence: the China docs

`docs.qoder.cn/en/cli/installation` identifies a **different** CLI, `qodercn`, shipped as `@qodercn-ai/qoderclicn`. It is a different product: it is excluded from the manifest, from `packages`, from `executableNames`, from every fixture projection and from every proof here. There is no fallback to it, and the manifest asserts none.

## 3. Fixture projections vs offline refusal vs actual CLI support

`fixtures/launch-v1.json` is inert JSON (`schemaVersion: 1`), excluded from the package by `.dntrignore`, and not read by Daintree. Its three axes are kept separate:

1. **Daintree projection** — what Daintree projects from the committed manifest (args + `initialPromptForm` for prompt-bearing launches; nothing added for no-prompt launches; a bare `command` looked up on `PATH`).
2. **Offline refusal** — with no `qoder` on `PATH`, Daintree refuses to spawn. That is Daintree-side lookup behavior on the plugin side, independent of what the CLI supports. The npm `packages` name tells Daintree where the install ships; it does not fetch anything.
3. **Actual CLI support** — never observed in this work. No install, no binary, no version check, no smoke test. Every entry the CLI "does" in the fixture is a projection from the pinned docs above, marked as such, and none is asserted as an observed run.

Fixture contents: both launch modes (`interactive`, `headless`), the empty/no-prompt launch (bare TUI per the installation docs), plain and quoted prompt values (one argument, whole-arg `{prompt}` per the schema refinement), option-like and subcommand-like prompts (the prompt stays one argument behind `-p`; the expected outcome is **held**, never denied by the CLI), and the negatives `launcherMissing` (no discovery fixture means both the `PATH` lookup and the npm lookup are absent; no child process is ever an offline expectation), `detectionUnsupported` (no `detection` block → plain named terminal), `mcpUnsupported` (no `launchMcp` block → never handed MCP servers at launch), `approvalNotDeclared` (checks that the manifest omits bypass flags; the effective configured policy is left unverified), `flagsAfterForm` (a caller suffix is appended after the `-p` value with no terminator; the parser's role is unknown, not inherently positional, so any refusal is offline-gate only), `compatAliasExcluded` (the unproven `qodercli` alias is recorded as outside the plugin's mapping — not native refusal, not fallback evidence) and `chinaPackageExcluded` (the different `qodercn` / `@qodercn-ai/qoderclicn` product is recorded as outside the plugin's mapping — not native refusal, not fallback evidence).

## 4. Explicit holds

| Hold | Statement |
| --- | --- |
| **Route / effort / controls** | The custom-models doc is a catalog-guided BYOK wizard, not proof of an arbitrary custom URL, and not proof of any Flynn route or launch control. Route, effort and controls are held; nothing is declared for them. |
| **Separate input / cancellation** | Genuine interactive follow-up and interactive cancellation are separate from the one-shot form and are **held for proof**. They are fixture-only projections with no separate child: the `no-prompt` projection is a single launch, and no child process, follow-up turn or cancellation is modeled, exercised or expected anywhere, offline or otherwise. |
| **Parser behavior** | The manifest and fixture do not assert option-like or subcommand-like parser behavior, and do not assert or invent a `--` separator. Whether the CLI reads a `-p` value that starts with `-` as an option, and what it does with subcommand-like text, is the CLI's parser's business and is unproven. |
| **Native identity / policies** | No native identity, native install path or CLI-side policy is asserted. `packages` is a name for off-`PATH` lookup; `nativePaths` is not declared because no native install path was read. |
| **Vendor** | Digital Frontier is the maintainer; the vendor is named only as CLI provenance in the manifest description. No upstream code, logos, personal names or paths are copied, and no ownership of the Qoder CLI is implied. |

## 5. What was not done

No copied upstream code, logos, personal names/paths or implied ownership. No unsupported detection or resume. No native path guesses. No context injection (`supportsContextInjection` is omitted and defaults to `false`). No MCP. No bypass flag. No provider configuration. No code in the package, no `dist/`, no `package.json`. No install, build or package invocation. No interpreter or Bash use against the vendor CLI. No vendor CLI, version or smoke check. No settings or prompts written. No secret reads. No network calls, no MCP calls, no delegates. No commit, push or publication. Only the files listed in the README were written.
