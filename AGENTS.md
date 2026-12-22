# PSToolkit AGENTS.md

When a rule and existing code disagree, fix the code. Record any deliberate
exception in README.md rather than quietly violating the rule.

## Documentation

**Lint Markdown files with markdownlint-cli2** (npm package). The rules live in
`.markdownlint.json` at the repository root, so run the linter with no extra
flags:

```powershell
markdownlint-cli2 "**/*.md"
```

The config, not this section, is the contract. The settings that are easy to
trip over:

- Unordered lists use a dash, never an asterisk.
- Code blocks are fenced and tagged with a language, never indented.
- Lines wrap at 120 characters, except inside code blocks and tables.
- The first line of a file is its top-level heading.
- A heading may repeat under a different parent, but not twice under one parent.

Two reasons the config is a file rather than a set of command-line flags: every
contributor and every CI job then lints against the same rules, and a rule that
lives only in one person's shell history is not a rule.

### The pre-commit hook

`.githooks/pre-commit` runs the linter over the staged Markdown, so a rule is
checked before it can be committed rather than discovered later. It is
POSIX `sh`, not PowerShell, because that is what git executes on every platform
including Windows.

Enable it once per clone:

```powershell
git config core.hooksPath .githooks
```

`core.hooksPath` is local configuration and is not committed, so a fresh clone
does not get the hook until someone runs that. Say so when you hand the
repository to someone; an enabled-by-default assumption that is actually
off by default is worse than no hook.

**A missing linter fails the commit.** The hook does not fall through to a
warning, because per `POWERSHELL.md` 1.8 a check that is skipped silently is not
a check. If
markdownlint-cli2 is absent the hook says so, names the install command and
points at `git commit --no-verify` as the deliberate bypass.

**`.githooks/*` is pinned to LF in `.gitattributes`.** The shebang is the
first line, and a CR before its LF makes it a path `sh` cannot resolve. The
repository-wide `eol=crlf` rule would otherwise break the hook on Windows, so
the exception is required rather than cosmetic.

## 1. General guidelines

PowerShell development guidelines (sections 1.1-1.9) are shared across
repositories in `POWERSHELL.md` in the public `MisterSeajay/MisterSeajay` repo
(`https://raw.githubusercontent.com/MisterSeajay/MisterSeajay/refs/heads/main/agents/POWERSHELL.md`).
This repository loads that file through the `instructions` array in
`.opencode/opencode.jsonc`; do not copy its contents into this file.

### Personal details stay out of git

**Never commit personal or machine-specific details.** This includes real
usernames, profile paths such as `C:\Users\<name>`, machine names, email
addresses, and tokens. Anything committed is hard to remove because it stays in
the git history (and on any remote such as GitHub). A follow-up commit does not
erase it.

- In committed files, derive paths from environment variables
  (`$env:USERPROFILE`, `$env:OneDrive`, `Join-Path`) or use a placeholder such
  as `<user>`.
- The GitHub username and public repository URLs (such as the raw URLs used for
  shared agent instructions) are an allowed exception; keep other personal
  information out of them.
- Keep the concrete values out of the repository entirely. Put personal paths
  and definitions such as "my OneDrive Scripts" in a personal file outside any
  git checkout, and load that file through the user's global OpenCode config
  (`instructions` in `~/.config/opencode/opencode.jsonc`) or a global
  `~/.config/opencode/AGENTS.md`.
- Check `git diff --cached` before committing. If a personal detail reaches
  history, rewriting the history is required, not just deleting it in a new
  commit.

## 2. This repository

Section 1 holds general rules that are not PowerShell-specific, and the shared
PowerShell guidelines in `POWERSHELL.md` cover PowerShell practice. Section 2 is
specific to PSToolkit: the layout, and the traps that only apply here. The README
covers the project for a reader; `Get-Help` covers the commands. Neither repeats
what is below.

### 2.1 Layout

```text
Public/         exported functions, one Verb-Noun function per file
Private/        internal helpers, camelCase, dot-sourced by the .psm1
Tests/          Pester tests, one file per public function plus infrastructure
Scripts/        developer utilities: build, test runner, one-off helpers
.githooks/      pre-commit hook; POSIX sh, enabled with core.hooksPath
PSToolkit.psd1  manifest, including the generated export lists
PSToolkit.psm1  loader; dot-sources Private/ then Public/
```

Only `Public/` is the module. `Scripts/` is not exported and is not covered by
the module's contract, so do not treat the two as interchangeable.

**The module separates data from presentation.** The `Get-`-style functions
return objects; `Format-Tree` is the only thing that writes a rendered tree to
the host. Decide which side of that line a new command belongs on before
writing it, because the halves have different testing needs: data can be
asserted directly, whereas host output has to be captured with `6>&1`.

### 2.2 Traps specific to this repository

- **The dynamic-scoping trap in `POWERSHELL.md` 1.9 has been fixed here; keep it fixed.**
  `Get-FolderStructure` used to delegate to a private helper that read
  `$Exclude`, `$File`, `$Directory` and `$MaxDepth` out of its caller's scope.
  Traversal now lives in `Private/getTreeNodes.ps1`, which takes all of them as
  explicit parameters. If you add a private helper, pass its inputs.
- **`Get-FolderStructure` returns objects; `Format-Tree` draws them.** The
  `tree` alias points at `Format-Tree`, not at `Get-FolderStructure`, so that
  `tree` and `tree <path>` keep printing a tree. Preserve that if you add a
  renderer. The split is recent, so any note or test still describing
  `Get-FolderStructure` output as unpipeable is stale.
- **Sibling "lastness" in `Format-Tree` is subtle and has been wrong twice.** Two
  plausible shortcuts fail. Comparing only the next node breaks for a node with
  children, because the next node is its own child. Comparing depths across the
  whole sequence breaks because two nodes at the same depth in different
  subtrees are not siblings. It needs the stack-based forward pass that is there
  now, and `Tests/Format-Tree.tests.ps1` pins both cases.
- **`Build-Module.ps1` rewrites the root `PSToolkit.psd1` in place,** via
  `Update-ModuleManifest`, which reserialises the whole file and drops the
  comments explaining why the export lists are explicit. It also copies
  `Public\*.ps1`, `Private\*.ps1` and `Scripts\*.ps1` but not `LICENSE` or
  `Tests\`, so a built module is not self-contained. `LicenseUri` is a GitHub
  URL, so it still resolves. Both are open items in `TODO.md`.
- **`Build-Module.ps1` warns and builds anyway when Pester is absent,** so a
  build can be unverified. Per `POWERSHELL.md` 1.8, treat that warning as an
  error in any automated pipeline. It is also open in `TODO.md`.
- **`PSToolkit.psd1` is UTF-8 *with* BOM.** Any script that rewrites the
  manifest must use `UTF8Encoding($true)`. A `Get-Content` / `Set-Content`
  round-trip strips the BOM. See `POWERSHELL.md` 1.1.
- **`Get-FolderStructure.LegacyArgs` is deliberately undocumented,** and the
  README records the exception for users. The contributor detail is that it is
  allowlisted in `Tests/PSToolkit.tests.ps1` and explained in a comment there,
  so a new undocumented parameter still fails the help test.
- **Exclusion semantics differ slightly between the two traversal commands:**
  `Get-FolderStructure` prunes, `Get-EmptyFolder` scans and omits. The README
  states the difference for users; which behaviour is wanted is still open in
  `TODO.md`. Both match names with wildcards per `POWERSHELL.md` 1.5.

### 2.3 Local paths

- **"my OneDrive Scripts" means the `Scripts` folder under the OneDrive root**,
  i.e. `Join-Path $env:OneDrive 'Scripts'`. It is the personal OneDrive-synced
  scripts folder, not this repository's `Scripts/` directory. Resolve it from
  `$env:OneDrive`; the concrete absolute path is a personal detail and belongs
  in the personal synced instructions file, not here (see Personal details stay
  out of git).
