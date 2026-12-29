# Changelog

Changes to this template that users can see. Adopters consult this when deciding
whether to re-sync vendored files. The rationale lives in `docs/adr/`.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and
[Semantic Versioning](https://semver.org/). The template is versioned as of
**v0.1.0** (beta). See
[ADR-006](docs/adr/ADR-006-versioning-and-release-management.md) for what
MAJOR, MINOR and PATCH mean for a vendored template and why we start in beta.
History before 0.1.0 is kept below in the original dated sections.

## [Unreleased]

## [0.3.1] - 2026-12-29

A patch from the first re-syncs to v0.3.0: docs fixes and one fix to `/session-start`.
Nothing to do when you re-sync if your `CLAUDE.md` imports `AI_CONTEXT.md`. If it
doesn't, read the `/session-start` entry under Fixed. The changed files update or merge
as usual. A PATCH under
[ADR-006](docs/adr/ADR-006-versioning-and-release-management.md).

### Changed
- **Acknowledgements.** The README's Agent Baseline credit links *The Secure Software
  Factory* and names the three points from it that shaped the v0.3.0 defaults.
- **Plugins whose MCP server starts `@latest`.** `docs/skill-security.md` covers the
  official `playwright` plugin's case. Accept it and record that once, or pin it with
  your own `.mcp.json` entry and turn the plugin off on that machine. Pinning renames
  the server's tools on that machine only, so a hook or permission rule has to match
  both names or it misses one without any error. Re-sync (`docs/ADOPTING.md` step 5)
  doesn't ask again about a server recorded as accepted or pinned unless its launch
  command changes.
- **Re-sync without switching the template clone.** `docs/ADOPTING.md` step 1 can
  extract the target into a folder outside both repos with `git archive` instead, so
  several sessions can share one clone.

### Fixed
- **`/session-start` attached `AI_CONTEXT.md` a second time.** Its `@AI_CONTEXT.md` line
  repeated what `CLAUDE.md` already imports, about 11k extra tokens for a 40 KB log.
  Past about 70 KB the attachment hits Claude Code's 25k token limit for reading a file,
  and Claude gets a "not attached, too large" note that contradicts the full copy it
  already has. The 1000 line archive cap
  ([ADR-007](docs/adr/ADR-007-ai-context-archive-threshold-1000.md)) lets a dense log
  get there. The import itself has no such limit: a 140 KB file loaded in full in a
  test. The command now confirms the imported log is loaded by naming the date of its
  newest block. It reads the newest block from the file only if the log isn't there.
  If your `CLAUDE.md` doesn't import `AI_CONTEXT.md`, `/session-start` now reads its
  newest block instead of the whole file. Add the import, or keep the `@AI_CONTEXT.md`
  line in your adapted copy, if you want the whole log.
- **Vendored files still named docs only the template has, as if they were local.**
  v0.3.0 fixed some of these and missed the rest. Comments now say "the template's
  `docs/…`" in `session-context.sh`, `block-dangerous.sh`, `clock.sh`, `audit-config.sh`,
  `check.yml`, `CODEOWNERS`, `.gitignore`, `.mcp.json.example` and
  `settings.lockdown.json.example`. ADR-001 says it too. Re-sync updates them as usual.
  `CODEOWNERS` and `.gitignore` are Adapt files, so it merges those.

## [0.3.0] - 2026-11-22

A security release. Vetting a third party plugin showed that `audit-config.sh` missed
whole classes of config that runs without a prompt. A review against
[Agent Baseline](https://agentbaseline.org) and dry run adoptions on throwaway clones of
adopter repos then found gaps in the default protections and in the re-sync procedure.
It's a MINOR release under
[ADR-006](docs/adr/ADR-006-versioning-and-release-management.md). `settings.json`
becomes an Adapt file and new `ask` rules change what prompts, so read **Migration**
before re-syncing.

### Highlights
- **Vet a whole plugin before you install it.** `audit-config.sh` reports everything
  that runs without a prompt (hooks in settings, plugin manifests and skill or agent
  frontmatter, MCP and LSP servers, monitors, `env` vars that load code, permission
  grants) and lists every skill, command and agent with whether Claude can start it on
  its own. `docs/skill-security.md` adds partial vendoring and deny rules for what a
  plugin's docs tell Claude to run.
- **Safer defaults.** The dangerous command guard keeps working without `python3` and
  catches more forms. Reads of credential stores in your home directory (`~/.ssh`,
  `~/.aws`, …) are denied. Claude asks before editing `CLAUDE.md`, CI config and the
  template's own checks. A new `CLAUDE.md` convention tells it to ask before sending your
  email or other personal info to an outside service.
- **Compaction you can see.** Claude Code now compacts long sessions left idle.
  `docs/token-awareness.md` explains when and how to opt out.
  `scripts/compaction-report.sh` shows which of your sessions were compacted and why.
- **Re-sync that keeps your changes.** Re-sync detects local edits to vendored files and
  merges them instead of overwriting, applies migration notes, and the file map says
  which files only work together.
- **A larger `AI_CONTEXT.md` cap.** Archiving starts at 1000 lines instead of 750
  ([ADR-007](docs/adr/ADR-007-ai-context-archive-threshold-1000.md)), chosen from a
  replay of real archive history. The replay showed about 30 to 50% fewer archives for
  roughly 2k more tokens per session.
- **Tested.** Regression suites for the auditor, the self-check, the guard hook and the
  compaction report run on Linux and macOS in CI.
- **One feature removed.** The PreCompact snapshot hook is gone. It was rarely read,
  Claude Code already points each compacted session at its full transcript, and its file
  handling could be turned against you (see Removed).

Worked examples: an audit of a sample plugin in
[`docs/skill-security.md`](docs/skill-security.md#example-what-the-auditor-shows), a
compaction report in [`docs/token-awareness.md`](docs/token-awareness.md#compaction), and
what Claude sees when it's refused in
[`docs/claude-code-setup.md`](docs/claude-code-setup.md#permissions).

### Migration
1. If `VENDORED.md` records `.claude/settings.json` as vendor-as-is but you've changed
   it, update that row before re-syncing. It's an Adapt file now, so re-sync merges it.
2. Re-sync deletes `.claude/hooks/precompact-snapshot.sh`. Remove its `PreCompact` entry
   from your `settings.json` if you merged it there. Your `.claude/snapshots/` folder holds
   old raw conversation. Delete it when you no longer need it and keep its `.gitignore`
   line until you do. `audit-config.sh` still reports the folder's files but doesn't print
   their lines. Under `--strict` they can fail the check until you delete it.
3. Add `-I` to the system `python3 -c`, `python3 -` and `python3 <script>` calls in your
   own hooks and shell scripts. Leave alone any run that needs `PYTHONPATH` or a venv's
   setup (`PYTHONPATH=src venv/bin/python …`). `-I` also ignores `PYTHONPATH` and the
   other `PYTHON*` variables, so it would break them. If anything runs a script directly
   through its `#!/usr/bin/env python3` line, change that line to
   `#!/usr/bin/env -S python3 -I`. Without `-I`, a script's own folder and your working
   folder come first on its import path. If a script imports modules from its own folder,
   add that folder to `sys.path` in the script instead (or leave `-I` off for it), then
   run the hook once to confirm it still works. A hook that crashes doesn't block
   anything. Feed it a sample event from a file
   (`{"tool_name":"Bash","tool_input":{"command":"…"}}`). Typed inline, a test command
   that contains a blocked string is stopped by the live guard first.
4. Headless runs (`claude -p`) that edit `CLAUDE.md`, `.github/`, the check scripts or
   the template's settings, hooks or status line are now denied, because an `ask` rule
   has no one to ask. `/adr` prompts for its `CLAUDE.md` edit.
5. If you vendored `docs/skill-security.md`, `docs/token-awareness.md` or
   `docs/claude-code-setup.md`, find their links to files that exist only in the
   template (`docs/ADOPTING.md`, `CONTRIBUTING.md`, ADR-003/005/006,
   `scripts/compaction-report.sh`) and repoint them to upstream URLs at your pinned tag.
   Record the file as adapted in `VENDORED.md` (file map → Reference only). Mentions of
   those files in code spans count too. Reword them as "the template's <file>" or link
   them. If you're pinned to an untagged commit, record the rows as adapted now with a
   note to repoint at the tag. Leave the links until you repin, since there's no tag URL
   to point at yet. A commit that isn't on GitHub has none either. ADR-005 is now
   Reference only. Keep a vendored copy while your vendored docs link it. Otherwise
   remove it and its row.
6. If your `CLAUDE.md` doesn't take changes to its "keep verbatim" sections (it diverged
   on purpose), add the "Personal info stays local" bullet from the template's
   `## Conventions` by hand. Put it with your file's privacy or convention rules. If a
   rule there names a single way data may leave (say, web search only), reconcile the
   two. If you must shorten it, keep four things: (1) Personal info is open ended (the
   examples aren't a closed list). (2) Request headers count, the User-Agent included.
   (3) It covers MCP tool inputs and code Claude writes that sends the data later, as
   well as requests Claude makes itself. (4) The user is asked before anything is sent,
   including what to send when an API wants contact info, since even a project name can
   identify them. Or keep one line that `@`-imports a doc holding the full text (a plain
   link isn't loaded into context). That form also suits a `CLAUDE.md` already at its
   line cap.
7. `/handoff` and the SessionStart hook now point at ADR-007 and archive above 1000
   lines. Vendor `docs/adr/ADR-007-ai-context-archive-threshold-1000.md` next to ADR-004
   (move it to a namespaced subfolder or renumber it if your own ADR series has a 007).
   Repoint its path the way you did for ADR-004: `handoff.md`'s two `@` refs and the
   path in your copy of `AI_SESSION_START.md`, wherever you keep it, plus, if you
   renumbered it, ADR-004's status link. The SessionStart hook names the template's
   ADR-007 without a path, so it needs no repoint. If you moved the template's ADRs into
   a namespaced subfolder instead, check every number you vendored (ADR-001, 002, 004
   and 007) against your own series. Where they collide, say "upstream ADR-NNN" in prose
   that names the template's, as the subfolder note in `docs/ADOPTING.md` describes. In
   your `CLAUDE.md` `## Architecture Decisions`, mark the ADR-004 entry superseded and
   add the ADR-007 highlight from the template, with your path. Your own `AI_CONTEXT.md`
   header likely still says ~750 and links ADR-004. Update it too. If you keep a
   different cap on purpose, record it in `VENDORED.md`.
8. Vet the allow rules you keep in `settings.json` again, as the template did when it
   emptied its own list. A broad rule also approves destructive forms. `Bash(find:*)`
   allows `find -delete` and `-exec rm`. `Bash(rg:*)` allows `rg --pre <cmd>`. Narrow
   such a rule or move it to `ask`.
9. Every doc was reworded with no change in meaning (see Changed). Some headings
   changed, which moves their anchors, so if your own docs link to an anchor in a
   vendored doc, check those links by hand after you re-sync (`check-template.sh` checks
   only `@` references). If your `CLAUDE.md` keeps the template's sections word for
   word, take the new wording.

### Added
- **Privacy convention in `CLAUDE.md`.** "Personal info stays local" tells Claude to ask
  before sending the user's email or other personal info to an outside service, whether in
  a request header (a User-Agent counts), a URL, a request body, an MCP tool input or code
  that sends it later. It also tells Claude to ask what to send when an API wants contact
  info or a custom User-Agent, since even a project name can identify the user. Coding
  agents in dogfooding projects put the user's email in User-Agent headers sent to public
  APIs, although Claude Code's own instructions already say not to. A convention lowers
  the odds but enforces nothing. It's in the keep verbatim Conventions block, so re-sync
  brings it in.
- **Idle compaction docs and `scripts/compaction-report.sh`.** Claude Code compacts a
  conversation of 200K+ tokens left idle for about 54 minutes, just before its prompt
  cache expires. Claude Code turned this on server side. `docs/token-awareness.md` gains a
  Compaction section: the three kinds, the tradeoff, opting out in user settings
  (`"idleCompaction": false`, Claude Code 2.1.290+) or raising the threshold, and why
  the template leaves the default alone. The report lists recent compactions from your
  local transcripts with size, idle time and an idle flag. It prints metadata only.
- **Regression tests.** `tests/<suite>/run.sh` for `audit-config.sh`,
  `check-template.sh`, `block-dangerous.sh` and the compaction report, run on Linux and
  macOS by `.github/workflows/template-tests.yml`. Template internal (file map → Skip).
- **`docs/skill-security.md`.** Partial vendoring (take the skill, leave the plugin),
  checksums from the same source aren't provenance, egress in compiled code and ambient
  `*_API_KEY` use, dormant hooks, frontmatter hooks, `env` vars that load code, symlinks,
  `disable-model-invocation` for broad or persona skills, deny rules for commands a
  plugin's docs tell Claude to run (bare, versioned and auto confirm forms, checked
  live), and dev server and CSP changes as security changes.
- **`VENDORED.md` format.** An optional `## Third-party skills` section records the pin,
  license and local patches to reapply on every bump. An optional `## Considered plugins`
  section records declined discovery candidates. "Installed plugins" gains a Notes column
  for audit decisions.

### Changed
- **`.claude/settings.json` is an Adapt file.** Nearly every adopter adds allow rules,
  denies or hooks to it, so re-sync merges it instead of copying it (Migration 1).
- **Adoption and re-sync procedure.** Re-sync checks every vendored file for local
  changes against the pin and routes it to Update or Merge by its `VENDORED.md` Notes.
  It merges `settings.json` without dropping local hooks, applies the Migration section,
  fetches tags and logs `<pin>..<target>` over the Upstream path column, stages before
  verifying, reconciles installed plugins, and runs the code-reviewer. New repo adoption
  captures the tag, asks its questions in one batch, copies with `cp -p`, applies the
  `CLAUDE.md` bucket rules, and describes a clean audit. The file map lists which files
  only work together and adds `docs/adr/.gitkeep`. A repo that already has a
  `VENDORED.md` is sent to re-sync instead of being adopted again. There's guidance for
  GitLab and other hosts, for repointing links in a reference doc you vendor anyway, and
  for repinning a prerelease SHA to its release tag. A dry run of the release candidate
  added more:
  - Adoption and re-sync start from a clean repo, so staging takes only their changes.
  - Plugin discovery lists candidates with `claude plugin list --available --json`
    (which includes the built-in plugin directory) instead of a catalog cache that can
    go stale. It finds licenses where partner plugins keep them.
  - Third party plugins are audited again when the installed version changes, reading
    the auditor's report on the copy Claude Code loads. The decision is recorded.
  - Discovery runs when the stack changed. Declined plugins are recorded, at adoption
    too.
  - `VENDORED.md` Notes win over the keep verbatim rule when merging, but Migration
    items still apply.
  - Deletes are followed by a search for prose that still names the file. A new
    session afterwards loads the merged settings.
  - Discovery inspects the commit a plugin pins rather than its branch tip. It adds
    `claude plugin details` for its components and token cost, while the auditor's
    report stays what you vet.
  - Re-sync checks each row's recorded class against the file map, vets kept allow
    rules again, merges `settings.json` last, and can run in a git worktree.
  - Step 7 shows its batch as its own message before asking for approval. Step 9
    asks about removing merged worktrees before the audit.
- **The allow list is empty.** On current Claude Code `git status`, `diff`, `log`,
  `show`, `branch` and `ls` run without a rule. The old rules also approved
  `git branch -D` and `git diff --output=<file>`.
- **CODEOWNERS covers what Claude Code loads or runs.** All of `.claude/`, `CLAUDE.md`
  and the `AI_CONTEXT.md` it imports, `.mcp.json.example` and `.github/`, matching
  `docs/skill-security.md`. It enforces only with "Require review from Code Owners",
  which a solo maintainer can't satisfy.
- **Acknowledgements.** The README credits Agent Baseline, Trail of Bits'
  `claude-code-config` and zizmor for ideas used here (nothing copied). It also credits
  the Claude Code docs the new defaults follow.
- **The `AI_CONTEXT.md` archive cap is 1000 lines**
  ([ADR-007](docs/adr/ADR-007-ai-context-archive-threshold-1000.md), superseding
  ADR-004). ADR-004's reason for 750, a 10k token envelope from 2023 research, no longer
  fits 1M token models. Real files also run 15 to 26 tokens a line instead of 12. A
  replay of archive history in projects using the template showed 1000 cuts archiving
  by about 30 to 50% for roughly 2k more tokens per session. The SessionStart reminder
  and `/handoff` use the new number. The state sufficiency rule is unchanged
  (Migration 7).
- **CI pins `actions/checkout` v7.0.1** (`3d3c42e…`) instead of v4.3.1, which runs on
  Node 20, now deprecated by GitHub. v5 moved to Node 24, v6 keeps persisted credentials
  in a separate file, and v7 refuses to check out fork pull requests under
  `pull_request_target` or `workflow_run`. `persist-credentials: false` stays. Adopters
  get it with the vendored `check.yml`.
- **Plain wording across every doc.** All Markdown docs, commands and skill bodies were
  rewritten without em dashes, semicolons, hyphenated compounds and other AI tells, with
  no change in meaning. Names, defined terms (`vendor-as-is`, re-sync), code, links and
  quoted text are unchanged. Some headings changed, which moves their anchors (links
  inside the repo were updated). The `CLAUDE.md` sections adopters keep word for word
  changed too, so take them on your next re-sync.

### Removed
- **`.claude/hooks/precompact-snapshot.sh`.** The template's own PreCompact hook, which
  saved the last 16 messages and a transcript pointer to `.claude/snapshots/` before
  each compaction. Across 262 sessions in dogfooding projects its 25 snapshots were read
  4 times. During long agent work its 16 messages were often all Claude's progress
  notes, none of the user's. Claude Code's own compaction summary already tells the
  session where the full transcript is. The hook's file handling could also be pointed
  elsewhere by a committed symlink (writing conversation outside the project, changing
  permissions on files it didn't own). Claude Code's compaction, `PreCompact` event and
  transcripts are unchanged (Migration 2).

### Fixed
- **`audit-config.sh` missed whole classes of config.** §5 read only `settings*.json`,
  so plugin hooks (`hooks/hooks.json`, `plugin.json`), MCP and LSP servers, monitors,
  `statusLine` and helper keys, `env` vars that load code, and permission grants went
  unreported. It now finds commands by key instead of by schema. §4 decided by path,
  flagging reference files and missing a copied `SKILL.md`. It now lists every skill,
  command and agent, tagged model-invocable or opted out as Claude Code reads the
  frontmatter, with agents' `tools:` and any frontmatter hooks or MCP servers. §6 missed
  package runners (`npx`, `bunx`, `uvx`, `pipx run`, `npm exec`, `pnpm dlx`, …), `nc`
  and `*_API_KEY` reads. It also matched tool names inside words ("truncate").
- **`audit-config.sh` reported "none" for what it never read.** A grep error, a
  symlinked target (zero files reviewed on macOS), a NUL past the first 8KB, or a file
  Python couldn't parse could all read as clean. Each now prints ERROR, LINK, BINARY or
  UNREAD and counts as HIGH.
- **`audit-config.sh` printed old conversation.** A `.claude/snapshots/` folder left by
  the removed PreCompact hook was audited like config, so §6 printed lines from saved
  conversation. Its files are still listed, checked and counted, because loaded config
  can point into the folder. Sections 2, 3 and 6 now name the matching files instead of
  printing their lines. §1 says so. Only a real `.claude/snapshots/` folder is held back
  this way.
- **`audit-config.sh` could audit the wrong folder.** It read a relative path only after
  switching to its own repo, so running a template clone's copy from an adopter's repo
  with `.claude/`, or with no path, silently audited the template's files. A relative
  path and the default `.claude` now mean the folder where you ran it.
- **`audit-config.sh` read Claude Code's worktrees as config.** `.claude/worktrees/`
  holds full copies of the repo. In one adopter 15 of them (703 MB) turned the report
  into tens of thousands of lines that buried the real config. It now audits each
  worktree's own `.claude/` (the config its sessions load) and says in §1 what it left
  out. A footer also explains exit 0 when there are HIGH signal findings and `--strict`
  wasn't given.
- **`check-template.sh` passed with protections broken.** §5 only looked for the
  guard's name, so a deleted `block-dangerous.sh` passed (and a hook that can't start
  silently turns off). It now checks that every wired script exists and is executable
  (in both quoting styles) and fails on `disableAllHooks`. §6's checks of the secret
  scan read their own text and always passed. A missing `.gitignore` crashed §6.
  `tests/check-template/` breaks each protection in a copy of the repo and requires the
  check to fail. `@`-imports of gitignored files that only exist locally no longer fail
  §3 on every clone.
- **`check-template.sh` §4 misread file modes on Linux.** It tried BSD `stat -f`
  first, which GNU `stat` reads as filesystem info, so a `.env` with owner only
  permissions failed.
- **`docs/ADOPTING.md` gaps.** Re-sync could silently drop an adopter's own hooks by
  copying over a locally changed `settings.json`. No step applied migration notes. The
  repoint scans missed `handoff.md`'s `@docs/adr/ADR-004-…` refs. The bucket 1 callout
  missed reference-only pointers. Comments in vendored files pointed at paths that exist
  only in the template as if they were local. See Changed for the new procedure.
- **Docs that had gone stale.** `docs/claude-code-setup.md` said CI runs no repo code
  on a fork PR (whatever code the PR changes runs, with a read only token and no
  secrets). `docs/skill-security.md` said the lockdown overlay covers MCP calls (an MCP
  server is its own process, outside those denies and outside `sandbox.enabled`). Also
  updated: the ask list and `session-context.sh` descriptions, the README layout, the
  setup table (lockdown example, `cc-task-bench`), the `CLAUDE.md` Context System line
  for `token-awareness.md` (now mentions compaction), the routing table's model names,
  and a `cc-task-bench` status note (V1 has no runner). The **Current state** heading
  `/handoff` requires is now in `templates/AI_SESSION_START.md`, the `AI_CONTEXT.md`
  sample and `/session-start`'s first step.

### Security
- **`block-dangerous.sh` failed open and missed common forms.** Without a working
  `python3` (a Mac without the Xcode tools has a stub that fails) every command passed,
  as did a dangerous command followed by more than ~64KB of text (`grep -q` under
  `pipefail`). It also missed force pushes written as `+ref`, `--mirror`, `--prune`,
  `-uf` or `git -C dir push`, deleting `main` or `master` on the remote, quoted `rm`
  targets, commands split with a trailing backslash or closed by `)`, and an `rm`
  target after another path. It blocked a harmless `git push … && rm -f tmp.txt` too.
  It now falls back to reading the raw event. `tests/block-dangerous/` covers each case
  with and without `python3` and under bash 3.2. Deleting other remote branches still
  only prompts (`ask: git push`).
- **Credential stores in the home directory are denied. Agent and CI config ask
  first.** `settings.json` denies reads of `~/.ssh`, `~/.aws`, `~/.azure`,
  `~/.config/gcloud`, `~/.config/gh`, `~/.gnupg`, `~/.kube`, `~/.docker/config.json`,
  `~/.git-credentials`, `~/.netrc`, `~/.npmrc`, `~/.pypirc` and
  `~/.claude/.credentials.json`. The old rules covered files inside the project only.
  It asks before edits to `CLAUDE.md`, `.github/**`, the two check scripts and the
  template's own settings, hooks and status line, which `acceptEdits` would otherwise
  apply silently or leave to Claude Code's defaults. `check-template.sh` §6 asserts the
  home denies. The docs no longer say `cat .env` prompts, because a Read deny now
  refuses it. (Checked live on Claude Code 2.1.303 with dummy files.)
- **Template python ran with the project folder on its import path.** A `json.py` in
  a project would have run on every Bash call and every status line redraw. Every
  python call in the hooks and scripts now uses `-I` (Migration 3).
- **`audit-config.sh`'s report could be rewritten by the files it audits.** Carriage
  returns, escape codes, C1 controls, bidi overrides and zero width marks in an audited
  file reached the terminal. The report is filtered now.
- **`check.yml` pins the gitleaks hash in the repo.** The tarball was checked against a
  `checksums.txt` from the same release, which catches corruption but not a replaced
  release. The hash now changes only by PR. `sha256sum --strict` rejects a malformed
  one.
- **Plugin discovery took partner plugins for Anthropic's.** Any string `source`
  counted as Anthropic authored, but the plugins under `./external_plugins/` in
  `claude-plugins-official` (14 on 2026-11-18, including `context7` and `playwright`)
  are third party, so adoption and re-sync skipped vetting them. Now only a `./plugins/`
  path in `claude-plugins-official` counts as Anthropic authored. The same path in any
  other marketplace doesn't.
- **CI checkouts don't keep credentials on disk.** `persist-credentials: false` is set
  on every checkout. Neither workflow pushes.

## [0.2.2] - 2026-06-27

### Changed
- **README.** The Quick start clone now pins the release tag. Plain language pass
  on the intro. Linked the three bucket `CLAUDE.md` merge scheme. (#40, #41)
- **`docs/ADOPTING.md`.** Genericized the version examples. (#40)
- **README.** Added a footer linking the project page on
  [ventureforward.ai](https://ventureforward.ai/projects/claude-code-template/).

## [0.2.1] - 2026-06-23

### Fixed
- **Fresh adoption now passes `check-template.sh`.** `docs/summaries/.gitkeep`
  was missing from the `docs/ADOPTING.md` file map, so a new repo adoption done
  by the book failed §5 (`missing directory: docs/summaries`) on the very
  verification step the procedure says to run. Added it to the **Vendor as-is**
  list. (Surfaced by an end to end clone→adopt→uninstall dry run.)
- **`check-template.sh` no longer silently checks too little before staging.**
  `list_files()` now unions tracked with untracked but unignored files, so the integrity
  checks (§1 JSON validity, §3 `@`-reference resolution) cover files you just vendored
  even before `git add`. Previously a fresh, unstaged adoption made `git ls-files`
  return nothing and §1 and §3 passed without checking anything. The ADOPTING procedures
  and **Verification** section now say to **stage first** so the §4 secret content scan
  (which scans only tracked files, by design) also covers the adoption.
- **CODEOWNERS adopter guidance.** The file ships with the maintainer handle
  (`@mjvacas`) instead of a `@<owner>` placeholder. `docs/ADOPTING.md` and a
  comment in the file now tell adopters to replace it, so they don't silently
  leave the maintainer as code owner of their own security critical files.
- **CLAUDE.md three bucket merge.** The "keep verbatim" sections carry prose
  pointers to reference-only docs (`docs/skill-security.md`,
  `docs/token-awareness.md`, `docs/claude-code-setup.md`). The merge guidance
  now says to repoint them upstream or drop them so they don't dangle.
- **Uninstall and back out.** Notes that a full removal deletes
  `check-template.sh` itself (run it *before* the final delete) and that a
  delete driven by the manifest leaves empty parent dirs and an orphaned
  `docs/summaries/` to sweep.

## [0.2.0] - 2026-06-17

### Added
- **Uninstall and back out procedure.** `docs/ADOPTING.md` gains an
  **Uninstalling / backing out** section. It says to `git revert` the atomic
  adoption commit (which undoes vendored files **and** the `CLAUDE.md`,
  `.gitignore` and `settings.json` merges in one move), then clean up the
  pieces outside the repo (`claude plugin uninstall` per `VENDORED.md` →
  `## Installed plugins`, plus `.mcp.json` entries). It calls out the three
  traps that leave a removal half done. Closes the completeness gap across
  adopt, re-sync and **undo**.

### Changed
- **Statusline: session context vs. budget.** `.claude/statusline.sh` now renders
  session context as **absolute tokens against the window** (`ctx 152k/1M`) with a `⚠`
  nudge at the fixed **~200k** mark, whatever the window size. So a 1M context model
  warns where a raw fill % would not trip 80% until 800k. Adds the **weekly
  (`seven_day`) rate limit window** (`7d`) beside the existing 5 hour one
  (`rate_limits.seven_day.used_percentage`, subscription plans). Either window may be
  absent on its own. Each is shown with its **reset clock** (`5h 24% (16:30)` and
  `7d 41% (Tue 16:30)`, from `rate_limits.*.resets_at`). Falls back to a context **%**
  when `context_window_size` is absent, preserving prior behavior on older Claude Code
  versions. `docs/token-awareness.md` gains a **Session context vs. budget** section.
  Context is resettable (`/clear` · `/handoff`) and budget is cumulative, so clearing
  context cuts *future* burn. It can't undo *past* spend.
- **Re-sync procedure hardening.** `docs/ADOPTING.md` consolidates the re-sync
  guidance from the sweep of 5 adopters: a `VENDORED.md` deviation ledger,
  reapplying path repoints on each re-sync (don't blind copy over adaptations),
  handling ADR number collisions, and detecting co-required adds. That makes
  large re-syncs across several PRs safer.

### Security
- **CI: pin `actions/checkout` to a commit SHA.** `.github/workflows/check.yml`
  now pins `actions/checkout` to `34e1148…` (`v4.3.1`) instead of the mutable
  `@v4` tag, matching the SHA pinning posture `docs/skill-security.md` teaches
  adopters. Closes the gap where the template violated its own supply chain
  rule.

## [0.1.0] - 2026-06-13

_First versioned release, **beta** (`v0.1.0`). SemVer per
[ADR-006](docs/adr/ADR-006-versioning-and-release-management.md). The commit
for going public is tagged `v0.1.0`. Entries below were previously under
`[Unreleased]`._

### Added
- **Versioning and release management.** The template is now versioned with
  SemVer, starting at **v0.1.0 (beta)**, replacing the date stamped
  "unversioned" convention. MAJOR, MINOR and PATCH are defined against the
  *adoption contract*. Adopters pin `VENDORED.md` to a release tag (the SHA
  stays the exact anchor) so re-sync can answer "am I behind / is it
  breaking?". The rationale and the path to v1.0.0 are in
  [ADR-006](docs/adr/ADR-006-versioning-and-release-management.md).
- **Token awareness (legibility layer).** A new `docs/token-awareness.md`
  hub makes token costs that are already known legible at the decision point
  (adopting a plugin, wiring a feature, choosing a model), motivated by
  higher consumption models like Fable. It has three parts. A **cost class
  taxonomy** (`free-local`, `on-use`, `session`, `per-prompt`) is defined
  once and mapped onto the plugin catalog's two cost axes
  (`tokens.*.always_on` and `on_invoke`) so both speak one vocabulary. A
  **per session cost ledger** itemizes the always on context tax but defers
  the *numbers* to Claude Code's native `/context` and `/usage` (which can
  break cost down per component depending on plan) instead of freezing
  figures that rot. A tier based **model routing heuristic**, explicitly
  provisional, is to be superseded by `cc-task-bench` V2 measured data. Thin
  pointers, no duplication: a **`Cost` column** on the `.claude/` table in
  `docs/claude-code-setup.md`, a vetting checklist line in
  `docs/skill-security.md`, cross links from `CONTRIBUTING.md`'s opt-in
  principle and `docs/ADOPTING.md` (plugin discovery and a "Reference only"
  file map row), a `CLAUDE.md` Context System pointer, and a `README.md`
  layout row. The guiding rule, *a stale cost number is worse than none*,
  keeps the design on cost *classes* and live native tools. The one anchored
  figure (~9k tokens for a maxed `AI_CONTEXT.md`) stays owned by ADR-004 and
  is linked instead of restated. Empirical **measurement** (the
  `cc-task-bench` V2 runner) stays in the backlog.
- **Statusline live cost and context signals.** `.claude/statusline.sh` now
  renders, when the status event carries them, the live **context window
  fill %** (`context_window.used_percentage`), **5 hour rate limit usage**
  (`rate_limits.five_hour.used_percentage`, subscription plans), and an
  **estimated session cost** (`cost.total_cost_usd`, shown as `~$`), each with
  a ⚠ marker at ≥80%. The cost is **plan aware**. On subscription plans the
  dollar figure is notional (a flat subscription with no per token billing), so
  it reads as a charge and is **hidden**. The 5h limit is the real constraint
  there. `~$` shows only on pay as you go events (no `rate_limits`), where it's
  a real cost. The context % replaces the old binary `>200k` warning as the
  primary signal (falling back to it only when the % is absent), which fixes
  warnings that came too early on 1M context models, where
  `exceeds_200k_tokens` fires at ~20%. All fields are read defensively and
  omitted when missing. This is a `free-local` signal. The status line never
  enters the model's context, so it costs zero tokens and ships wired (unlike
  the per prompt clock heartbeat).
- **`docs/adr/ADR-005-token-awareness-legibility.md`.** Records the
  decision to ship token awareness as a *legibility* layer now (cost
  classes and native `/context` and `/usage`) while *measurement* stays
  deferred to `cc-task-bench` V2. Reconciles the apparent tension with
  ADR-003's measurement first stance (a labeled heuristic is not a measured
  claim and carries a clean supersession target) and cites ADR-004 for the
  `AI_CONTEXT.md` token figure it inventories.
- **`CONTRIBUTING.md`.** The sibling of `docs/ADOPTING.md` for contributors
  (fixes flowing *in* vs the template flowing *out*), previously referenced
  there as "(future)". Covers workflow (one concern per PR, conventional
  commits, review before commit, no amend after push, the stacked branch
  rebase rule, the secretless CI constraint) and **repo specific working
  agreements** (new) that were previously encoded nowhere in the repo: no
  `/handoff` here (`AI_CONTEXT.md` stays blank for adopters), no named
  adopters in public docs, verify the premises of adopter feedback before
  shipping, and features with a recurring token cost default to opt-in.
  Closes with a "promote practices out of auto memory" routine. It's the
  structural fix for practices accumulating in machine local memory that
  doesn't travel (how an adopter ended up with the review plugin installed
  but no reviews running). README layout and ADOPTING.md reference-only file
  map row added.
- **Session clock.** Sessions have no inherent sense of time. The date
  injected at session start goes stale across midnight or compaction. The
  model can't notice elapsed time on its own. Three pieces, two of them
  always on and free. The `SessionStart` hook now prints a "Session started:"
  timestamp line (and outside git it now prints the clock line instead of
  nothing). `/handoff` and `/adr` inject today's date at
  invocation instead of trusting context (new `Bash(date:*)` in their
  allowed-tools). The third piece is opt-in. `.claude/hooks/clock.sh` is a
  `UserPromptSubmit` heartbeat that injects the current time on every prompt
  (subtract the session start line to get elapsed session time). It ships
  **unwired** because it costs a few tokens per prompt. Enable it with the
  snippet in `docs/claude-code-setup.md` § Optional: session clock heartbeat.
- **`docs/adr/ADR-004-ai-context-archive-threshold-bump.md`.** Supersedes
  ADR-002 (which stays in the repo as the original historical record,
  anchored in research). Records the 500 → 750 line `AI_CONTEXT.md` archive
  threshold bump and the new `/handoff` state sufficiency requirement that
  makes the higher cap safe.
- **Plugin activation caveat** in `docs/ADOPTING.md` § Plugins:
  documents the silent failure trap where newly installed plugins don't
  bind to the active session until `/reload-plugins` (slash command) or
  session restart. The new repo, existing repo and re-sync procedures now
  explicitly prompt for `/reload-plugins` after install steps, so the
  plugins just installed actually review the adoption or re-sync commit.
  Without this, adopters following the procedures literally would ship
  unreviewed commits while believing the plugins ran.
- **MCP server discovery** as a sibling to plugin discovery in
  `docs/ADOPTING.md` § Plugins: covers standalone MCP servers from the
  broader ecosystem (e.g. `modelcontextprotocol/servers`) that the
  Claude Code marketplaces don't index. Selected MCP servers install
  into `.mcp.json`, separate from `VENDORED.md`'s plugin section
  (different distribution model). Renamed `### Discovery` →
  `### Plugin discovery` with new sibling `### MCP server discovery`.
  The vetting rubric heading is updated to cover both.
- **Plan mode recommendation** at the top of `docs/ADOPTING.md`
  § First-time adoption: both procedures (new repo and existing repo)
  have a natural read and decide phase before any writes (plugin
  enumeration, secret file mode checks, merge planning). Plan mode
  lets the session surface all of that as a reviewable plan before
  touching files, avoiding surprises in the middle of the work.
  Especially valuable for the existing repo procedure. Links to
  Anthropic's canonical plan mode documentation.
- **Three new file map rows in `docs/ADOPTING.md` § File map (Vendor
  as-is)**: `.github/workflows/check.yml` (the CI workflow running
  `check-template.sh` and gitleaks on every PR or push, without which the
  template's security posture isn't enforceable on the adopter's PRs),
  `docs/adr/ADR-001-vendor-with-source-pin.md`, and
  `docs/adr/ADR-002-ai-context-archive-threshold.md`. All three were
  referenced in procedure prose but missing from the file map table
  that adopters and sessions actually consult. ADRs carry the
  namespaced subfolder caveat from the existing § First-time adoption
  callout (adopters with their own `docs/adr/` series should
  use a namespaced subfolder to avoid numbering collision).
- **`## Merging the template's CLAUDE.md`.** A new top level section
  in `docs/ADOPTING.md` between § First-time adoption and § Source-pin
  manifest. `CLAUDE.md` is structurally a hybrid. Some sections are
  shared template engineering principles plus load bearing framework
  prose. Others are pure project scaffold. The previous file map
  classification ("skeleton, fill placeholders") didn't distinguish them.
  Adopters following the procedure literally dropped the shared template
  content (Conventions block, Context System, the behavioral guidelines with
  four principles), silently breaking the contract the rest of the template
  assumes. The new section sorts it into three buckets: keep verbatim, keep
  the framing and replace the content, and replace the pure scaffold.
  Existing repo procedure step 3 now points at this section instead of
  asking for a generic "specific merge."
- **Inline rationale comment above `secrets/` in `.gitignore`**:
  a one line comment noting the convention of a catchall folder for
  credentials (Helm sealed-secrets, Terraform or K8s vault, Ansible vault). Its
  origin was previously implicit (added in the 2026-05-23 "secrets
  hardening" commit `4c8c5ca` alongside `.env*`, keys and so on, with no
  explanation in the codebase). Future readers looking at the line again
  now have the rationale inline.
- **ADR subfolder callout** in `docs/ADOPTING.md`
  § First-time adoption: adopters with their own `docs/adr/` series
  collide with the template's `ADR-001` and `ADR-002` if they vendor
  naïvely. A new callout points at `docs/claude-code-template/` and
  `docs/adr/_upstream/` as common namespaced subfolders, with a reminder
  to repoint inline references between docs.
- **Per file `@templates/...` inventory table** in both first time
  procedures' Repoint step: lists the four surviving refs across
  three `.claude/commands/` files (down from seven after the skills
  cleanup below). Also adds a callout for `docs/skill-security.md` and
  `docs/adr/ADR-NNN-*.md` references in the prose of vendored skeleton
  templates (not `@`-imports, so `scripts/check-template.sh` doesn't
  catch them).

### Changed
- **Re-sync now treats `VENDORED.md` as the adopter's deviation ledger**
  (`docs/ADOPTING.md`), from a read only sweep of five downstream adopters. Each had
  relocated, repointed or skipped differently. The procedure copied blindly over those
  choices. Now the schema gains a **`## Deliberately not vendored`** section and the add
  check skips anything recorded there (so reference-only and template internal files
  aren't proposed again every sync). **Update and Merge reapply a file's recorded
  `@templates/` repoint** instead of copying blindly (e.g. `adr.md`), with a
  `grep '@templates/'` gate before commit. The add check treats a file a *changed*
  command now references (e.g. `handoff.md` → ADR-004) as a **co-required add** and
  **moves an incoming ADR whose number collides with the adopter's own series into a
  namespaced subfolder**. The file map classifies the template internal
  **ADR-003/005/006** (Reference only) and flags that `adr.md` carries an `@templates/`
  ref.
- **`scripts/check-template.sh` § 3b removed as redundant with § 3.** § 3
  already resolves *every* `@`-ref in tracked `.md` files (source and adopter
  alike), so it catches a dangling `@templates/` ref (relocated or stripped
  without repointing) on its own. § 3b only reimplemented a subset and
  carried a footgun. Its source repo skip keyed on whether `docs/ADOPTING.md`
  was present, so an adopter who vendored that file would silently disable
  the check. Removing § 3b deletes the redundancy and the footgun. § 3b
  references in `docs/ADOPTING.md` and the CI workflow comment repoint to § 3.
- **Re-sync procedure hardened for large jumps across several PRs**
  (`docs/ADOPTING.md` § Re-syncing), from a downstream dogfooding pilot. The
  steady state procedure only *updated* files already vendored. It now also
  **adds** newly vendored files an adopter never picked up (e.g.
  `.github/workflows/check.yml`), **deletes** files removed upstream and
  surfaces their replacements (e.g. an agent superseded by a baseline plugin),
  routes a changed `CLAUDE.md` through the bucket 1 merge guide instead of a
  blind diff, backfills `VENDORED.md` sections missing from older pins, and
  reads the date stamped history from before `v0.1.0` for deletions or
  additions that don't show as a SemVer bump. Tag based pins degrade
  gracefully to SHA before the first tag is cut.
- **Public readiness doc cleanups.** `SECURITY.md` drops the unfilled email
  placeholder in favor of GitHub private vulnerability reporting. The
  `docs/ADOPTING.md` file map adds the `cc-task-bench` skill (reference-only)
  and `bench/` (skip) and drops the removed `old/` directory.
- **Two workflow practices promoted from machine local auto memory into
  the template** (`CLAUDE.md` `## Conventions` and `/commit` step 3), after
  an adopter repo was observed not running PR review despite having the
  plugin installed. (1) *Review before commit*: run the review plugin's
  `code-reviewer` agent on nontrivial diffs before committing. Agents are
  invoked by the model and never fire on their own, so installing
  `pr-review-toolkit` without this convention silently yields zero
  reviews. (2) *No amend after push*: add a fixup commit instead. The
  PreToolUse hook already blocks force pushes outright, but stating the
  practice saves sessions from learning it when the hook blocks them. Both
  are bucket 1 (keep verbatim) content, so they reach adopters on merge.
  The bucket table enumeration in `docs/ADOPTING.md` is updated to name them.
- **`CLAUDE.md` skeleton made less opinionated** to match
  `docs/ADOPTING.md`'s "language-agnostic — no framework lock-in" claim. The
  scaffold sections (`## Tech Stack`, `## Project Structure`, `## Key Files`,
  `## Commands`) previously defaulted to a React Native, TypeScript and npm
  stack. They now use placeholders named by role, with examples from several
  ecosystems (JS, Python, Go). The `## Conventions` block is kept verbatim on
  merge per the three bucket scheme, so its old React phrasing ("keep screens
  thin — push logic into hooks") traveled into every adopter's repo. That
  block now drops the React flavor. "Entry points thin" replaces "screens
  thin", "types first" drops the `types/` directory assumption, and
  "defensive defaults" shows JS and Python fallback idioms. Principle names
  ("don't duplicate", "types first", "defensive defaults at boundaries", …)
  are unchanged, so the bucket enumeration in `docs/ADOPTING.md` and the cross
  references in `templates/ARCHITECTURE.md` still resolve. Section headings
  are unchanged, so the three bucket merge tables need no edits. Also drops
  the flavor from one AI Integration Patterns bullet ("across screens" →
  "across call sites").
- **`AI_CONTEXT.md` archive threshold: 500 → 750 lines.** Origin: 500 was
  being hit after a single long session, generating archival friction
  (SessionStart nag, a `/handoff` interruption in the middle of work) that
  outweighed the "lost in the middle" retrieval cost it was guarding against.
  750 keeps most of ADR-002's retrieval headroom intact (~9k tokens vs the
  10k attention safe envelope). 1000 was considered and rejected as
  sacrificing too much.
- **`/handoff` state sufficiency requirement** (new in step 1): each session
  block must carry enough Current State, Decisions, Open Questions and Next
  Steps for a cold start `/session-start` to resume from the latest block
  alone, without reading archived summaries. Archival is safe at the higher
  cap because of this discipline (step 3 cites step 1 as the safety basis).
- **Threshold value cascade** propagated to `.claude/hooks/session-context.sh`,
  `.claude/commands/handoff.md`, `AI_CONTEXT.md` header,
  `templates/AI_SESSION_START.md`, and the CLAUDE.md ADR highlight (now lists
  both ADRs with ADR-002 flagged superseded). `docs/ADOPTING.md` § First-time
  adoption callout and § File map updated to mention ADR-004 and flag ADR-002
  superseded so adopters vendor the right files with the right framing.
- New repo procedure step 7 now mirrors existing repo step 6's
  `claude plugin list` precheck pattern: check first, install by default
  only what's missing, confirm what's already there is enabled. Avoids
  prompting power user adopters again about baseline plugins
  they already have at user scope from prior adoptions.
- New repo step 8, existing repo step 7 and re-sync step 5 renamed
  from "plugin discovery" to "plugin + MCP discovery" to reflect the
  expanded scope.
- Genericized adopter credits in `README.md` Acknowledgements and the
  `CHANGELOG.md` PR #9 entry. Replaced the specific downstream project
  bullet with "Personal projects dogfooding the template." Keeps
  the claim of real use without naming specific adopters in
  public facing docs.
- **`/reload-plugins` prompts consolidated** in both first time
  procedures. They were prompted in two adjacent steps (baseline
  install, then plugin and MCP discovery) and are now prompted once after
  both install phases complete. Execution is cleaner and the activation
  guarantee is the same.
- **`scripts/check-template.sh` § 1 skips JSONC files**
  (`tsconfig.json`, `tsconfig.*.json`, `.vscode/*.json`), which legally
  carry `/* */` and `//` comments. Strict `json.load` was failing
  these and blocking adoption for any project that ships them (e.g.
  Vite frontends written in TS).

### Removed
- **`templates/LLM_APP_DEVELOPMENT_BEST_PRACTICES.md`** (826 lines):
  duplicated content from `CLAUDE.md` § Context System and
  `templates/AI_SESSION_START.md`, plus carried stale `50KB` and
  `docs/archive/*.gz` references already removed elsewhere in the
  2026-05-27 hybrid memory rewrite (commit `50bbd6c`). The Testing
  & Validation patterns the three skills (`llm-eval`,
  `tune-parameters`, `verify-refactor`) used to `@`-ref now live
  inline in each `SKILL.md`, closer to the mechanics they
  describe, with no risk of drift between doc and code. Cleanup also
  touched `README.md` Layout, `docs/ADOPTING.md` file map, and
  `docs/claude-code-setup.md` § "Where the long-form guidance lives".
- Historical `old/` directory and its two files (`AI_SESSION_START.md`,
  `LLM_APP_DEVELOPMENT_BEST_PRACTICES.md`), the project specific
  predecessors that were abstracted into `templates/` during the
  initial template extraction. No longer relevant for adopters.
  Anyone tracing the abstraction lineage can retrieve them from
  `git log`. Also drops the matching `except old/` callout in
  `README.md` Quick start step 1 and the `old/` line in the Layout block.

### Fixed
- **`scripts/check-template.sh` § 3b is now a resolution check instead of a
  substring grep** (from a downstream dogfooding pilot). It previously failed
  on *any* `@templates/...` occurrence in `.claude/commands` or
  `.claude/skills`, which contradicted `docs/ADOPTING.md`'s "repoint *if* you
  relocated or stripped `templates/`" framing. An adopter who vendored
  `templates/` verbatim (refs still resolve) passed § 3 but failed § 3b,
  making relocation effectively mandatory. § 3b now fails only on refs whose
  **target file is missing**, so a `templates/` vendored verbatim passes. Also
  fixed the "do this step even if `templates/` was kept" wording in both first
  time procedures, which this change made stale. Changed the relocation
  example (here and in `templates/AI_SESSION_START.md`) to recommend a
  **namespaced subdir** (`docs/claude-code-template/`) instead of a flat
  `docs/`, which collided with the
  `docs/{PROJECT_SPEC,ARCHITECTURE,BUILD_PLAN}.md` triad that CLAUDE.md
  reserves.
- **`scripts/check-template.sh` § 3b source repo detection** rewritten
  from env var gating (`CHECK_TEMPLATE_SOURCE`) to automatic detection of
  whether `docs/ADOPTING.md` is present (template internal, since adopters
  read it from the template clone and never vendor it). The env var design
  failed in both directions. The documented local run
  (`bash scripts/check-template.sh`) failed in the source repo on its
  own correct `@templates/` refs. The vendor-as-is
  `.github/workflows/check.yml` hardcoded the variable, so adopter CI
  never ran the adopter side check it was built for. The variable is
  removed from both the script and the workflow.
- **Plugin vetting reframed from marketplace based to authorship based**
  in `docs/ADOPTING.md`. The previous wording assumed
  "Anthropic-official marketplace ⇒ Anthropic-authored ⇒ trusted, skip
  vetting." That's wrong. `claude-plugins-official` is a *curation*
  surface. Of the 222 plugins listed there at the time of writing,
  only 50 are Anthropic authored. The other 172 are maintained by vendors
  (RevenueCat, Sentry, Supabase, Semgrep, AWS, etc.) and were silently
  being skipped from the vetting rubric. The discriminator is now
  the schema of `marketplace_entry.source`. A **string** path
  (`"./plugins/<name>"`) means Anthropic authored and trusted by
  default. An **object** with a `url` or `repo` means third party
  authored and runs the full license, maintainer and recency rubric,
  regardless of which marketplace lists it. The
  `### Vetting rubric` heading is renamed from "community plugins and
  MCP servers" to "third-party-authored plugins and MCP servers" to
  match the corrected scope. The existing anchor link from
  `### Plugin discovery` is updated accordingly. The baseline plugins
  paragraph is also tightened (`Anthropic-official` ⇒ `Anthropic-authored`).

## [2026-06-06]

### Added
- **Baseline plugins** concept: two Anthropic official plugins
  (`security-guidance@claude-plugins-official`,
  `pr-review-toolkit@claude-plugins-official`) installed by default during
  adoption, with an opt-out per plugin. Documented in
  `docs/ADOPTING.md` § Plugins. (#10)
- **Plugin discovery** step in the new repo, existing repo and re-sync
  procedures: the AI session searches `claude-plugins-official` and
  `claude-community` (if added) for plugins relevant to the project and
  surfaces candidates with vetting info. The user picks. (#10)
- **Vetting rubric** for community plugins (explicit license, named
  maintainer, a commit within ~6 months, and explicit user approval). (#10)
- `Installed plugins` subsection in the `VENDORED.md` schema. (#10)
- `README.md`: Acknowledgements section (Anthropic Claude Code,
  multica-ai/andrej-karpathy-skills, Keep a Changelog, ADR concept by
  Michael Nygard, real world feedback from personal projects
  dogfooding the template). (#9)
- `README.md`: Related templates section noting
  `scotthavird/claude-code-template` and `davila7/claude-code-templates`
  as prior art reviewed for comparison. (#9)

### Removed
- `.claude/agents/code-reviewer.md`: superseded by
  `pr-review-toolkit@claude-plugins-official` (now a baseline plugin
  installed during adoption). Existing adopters: see ADOPTING.md
  re-sync section for the swap. (#10)
- References to the dropped agent in `README.md`, `CLAUDE.md`, and
  `docs/claude-code-setup.md` updated accordingly. (#10)

### Security
- The template's own security relevant code was verified against
  `security-guidance@claude-plugins-official` v2.0.3 during PR #10.
  Layer 1 regex patterns target web vuln classes in Python, JS, TS, Go
  and YAML and don't natively apply to our bash, JSON and markdown
  security code (already hardened in PRs #3 to #6). The one file in scope,
  `.github/workflows/check.yml`, was manually audited against the
  plugin's GHA workflow rule, with no findings (no untrusted input
  interpolation, least privilege `permissions: contents: read`, no
  `pull_request_target`, sha256 verified binary download). Layers 2 and 3
  (LLM diff review and agentic commit review) bound to PR #10's commit on
  `/reload-plugins`. No findings surfaced (per the agentic reviewer, a
  docs only diff has no reviewable source files). (#10)

## [2026-05-31]

### Added
- `docs/ADOPTING.md`: adoption guide covering file classification, first
  run checks, vendoring with a source pin sidecar (`VENDORED.md`), and new
  repo, existing repo and re-sync procedures driven by the adopter's CC
  session. (#8)
- `docs/adr/ADR-001-vendor-with-source-pin.md`: sidecar manifest
  decision and alternatives considered. (#8)
- `CHANGELOG.md`: this file. (#8)

### Changed
- `templates/AI_SESSION_START.md` footer: portable `sed -i.bak` one line
  command for the `@templates/` → `@docs/` relocation example. Works on BSD
  (macOS) and GNU sed. (#7)

## [2026-05-29]

### Security
- `scripts/check-template.sh` section 6: assert posture invariants
  (deny list patterns, `.gitignore` lines, regex coverage, `-e` flag, `cut`
  redaction) to defend against silent regressions. (#6)
- `scripts/check-template.sh` section 4: assert mode 600 on 13 local
  secret bearing file patterns (`.env`, `.env.*`, `.mcp.json`,
  `.claude/settings.local.json`, `*.pem`, `*.key`, `*.p12`, `*.pfx`,
  `*.keystore`, `*_key`, `*_secret`, `id_rsa`, `id_ed25519`). Portable
  `stat` fallback for BSD and GNU. (#6)
- `.github/CODEOWNERS` for security critical paths. Documentary until
  GitHub repo setting "Require review from Code Owners" is enabled. (#6)
- `scripts/check-template.sh`: `shopt -p nullglob` save and restore. (#6)
- `SECURITY.md`: `*.key` fail closed caveat. (#6)

### Changed
- `templates/AI_SESSION_START.md` rewritten (388 → 105 lines) for the
  hybrid memory workflow. (#5)

## [2026-05-27]

### Security
- `scripts/check-template.sh`: `-e` flag restored to the section 4 secret
  content scan, which had silently exited 129 and passed as "ok" (the
  `-----BEGIN…` literal was being parsed as a `git grep` option). (#4)
- `scripts/check-template.sh`: `cut -d: -f1,2` redaction so a matched
  secret can't leak to CI logs. (#4)
- `scripts/check-template.sh`: `list_files` helper (git ls-files in a
  repo, pruned find fallback) so scans don't walk `node_modules`, plus an
  extensionless basename guard for refs like `@anthropic-ai/sdk`. (#4)
- Deny list reconciliation across `.claude/settings.json`, `.gitignore`,
  and the `check-template.sh` regex (`*_key`, `*_secret`, `*.pfx`,
  `*.keystore`). (#4)
- `scripts/audit-config.sh` hardened against patterns that evade
  detection. (#3)

### Changed
- `SECURITY.md` `Scope` section: placeholder for adopters to customize. (#4)

[unreleased]: https://github.com/mjvacas/claude_code_template/compare/v0.3.1...HEAD
[0.3.1]: https://github.com/mjvacas/claude_code_template/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/mjvacas/claude_code_template/compare/v0.2.2...v0.3.0
[0.2.2]: https://github.com/mjvacas/claude_code_template/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/mjvacas/claude_code_template/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/mjvacas/claude_code_template/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/mjvacas/claude_code_template/releases/tag/v0.1.0
