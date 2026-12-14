# Release v1.9.1

## Summary
A security patch that updates dependencies past published advisories. Tool behavior is unchanged. Update if you run the extension on Windows: the `cross-spawn` fixes close command and argument injection there.

## Security
- **`cross-spawn` 7.1.2** — command injection when the command is not a plain program name, and argument injection via backslashes before a double quote, both on Windows (CVE-2026-137197, CVE-2026-137198; high).
- **`hono` 4.13.18, `@hono/node-server` 2.1.6** — fixes CSRF hyperlink auditing, `mount()` middleware bypass, RegExpRouter wildcard skipping, `validator('form')` multipart bypass and `css` helper HTML injection (CVE-2026-126355 to CVE-2026-126359).
- **`fast-uri` 3.1.9** — four advisories.
- **`glob` 15.0.3, `minimatch` 11.0.12** — `ignore` patterns now get the brace expansion limit; `minimatch.escape()` output matches the literal input (CVE-2026-137196, CVE-2026-140006).
- **`vitest` 4.1.12** — `@vitest/mocker` advisories; test tooling only.

## Notes
- `@hono/node-server` moves to a new major version (2.x), which `@modelcontextprotocol/sdk` 1.32.0 supports. `glob` moves from 13 to 15. Type-check, all 114 tests and the build pass.

---

# Release v1.9.0

## Summary
Adds a read-only harvester that pulls the day's Gemini CLI sessions from every workspace into one report, plus a `/obsidian:recap` command that maps it into your daily note template. Also rolls up pending dependency updates.

## Features
- **`obsidian_harvest_cli_sessions`** — scans `~/.gemini/tmp/*/chats/session-<date>*.jsonl` for a `YYYY-MM-DD` date (defaults to today), resolves workspace paths via `projects.json`, and returns per-project user prompts, topics, and milestones (git commits/pushes, test runs, builds). Internal context blocks and tool preambles are stripped. Also available as a CLI one-shot command. Thanks to @sunniwellgl.
- **Template discovery** — returns the template from `template_path` (confined to the vault) or the `template` set in `.obsidian/daily-notes.json`, if any.
- **`/obsidian:recap`** — harvests sessions and appends a summary to today's daily note via `obsidian_append_daily_log`, following your template's headings when one is configured.

## Notes
- The tool is read-only; writes go through `obsidian_append_daily_log`.
- It puts every user prompt from that day's sessions into the model's context, including anything pasted into them.
- Legacy single-file `.json` sessions from older Gemini CLI versions are not scanned.

## Build & Maintenance
- `@modelcontextprotocol/sdk` bumped 1.29.0 → 1.32.0.
- Transitive lockfile bumps: `@hono/node-server` 1.19.17, `proxy-addr` 2.0.8, `js-yaml` 3.15.2.

---

# Release v1.8.0

## Summary
Adds an `obsidian_create_vault` tool for creating new vaults, with opt-in registration in the Obsidian desktop app, and rolls up pending dependency updates.

## Features
- **`obsidian_create_vault`** — creates a new vault directory at an absolute path and, by default, makes it the session's vault (`set_as_current: false` to skip). Also available as a CLI one-shot command. Thanks to @sunniwellgl.
- **Desktop app registration (opt-in)** — with `register: true`, the vault is added to Obsidian's `obsidian.json` (Linux XDG, macOS, Windows). Writes are atomic with a `.bak` backup, existing entries are never duplicated, and an unreadable or malformed config aborts the write instead of overwriting it. If Obsidian is running, restart it to see the new vault; it may overwrite the file on exit.

## Build & Maintenance
- `sharp` bumped 0.34.5 → 0.35.5. Requires Node.js >= 20.9.
- `esbuild` (dev) → 0.28.2, `vitest` (dev) 3 → 4.1.11, which pulls `vite` 8.
- Transitive lockfile bumps: ip-address, express-rate-limit, @protobufjs/utf8, qs, brace-expansion, hono, fast-uri, postcss.

---

# Release v1.7.1

## Summary
Fixes hook execution on Windows by replacing the three bash hook wrappers with Node.js equivalents, hardens those wrappers against OS-level spawn failures, and bumps a dev dependency.

## Bug Fixes
- **Windows hook execution** — `bash` is not guaranteed on Windows. The `session-init`, `validate-frontmatter`, and `reindex-note` hooks now run via `node`, matching the cross-platform contract already used by the MCP server entrypoint.
- **Hook spawn hardening** — added `'error'` event handlers to the spawned child process in `reindex-note.js` and `validate-frontmatter.js`. Without these, an OS-level spawn failure (e.g. EMFILE) would emit an unhandled event and crash the hook instead of degrading gracefully.

## Removed
- Old `scripts/*.sh` wrappers — superseded by the `.js` versions wired into `hooks/hooks.json`.

## Build & Maintenance
- `hono` (dev) bumped from 4.12.12 → 4.12.14.

---

# Release v1.7.0

## Summary
Adds 10 skills and 2 agents ported from obsidian-rag, fixes a LanceDB stale fragment bug that broke incremental reindexing, and updates all dependencies.

## New Features
- **Skills**: compound, cross-linker, index, journal, links, research, search, vault, vault-lint, wiki-ingest
- **Agents**: researcher (deep vault research with semantic search chaining), librarian (vault organization and maintenance)

## Bug Fixes
- **LanceDB stale fragment error** — incremental reindex failed after full reindex due to uncompacted data fragments. Now calls `table.optimize()` after indexing.

## Infrastructure
- Updated dependencies: @lancedb/lancedb 0.27, sharp 0.34, esbuild 0.28, TypeScript 6.0, @modelcontextprotocol/sdk 1.29
- Added SECURITY.md, CODE_OF_CONDUCT.md, PR template
- Added repository metadata to package.json

---

# Release v1.6.1

## Summary
Routine maintenance release. Bumps the `picomatch` dev-dependency from 4.0.3 to 4.0.4 (security/patch update via Dependabot). No functional changes.

## Build & Maintenance
- **picomatch** upgraded from 4.0.3 → 4.0.4 (dev dependency)

---

# Release v1.6.0

## Summary
This release introduces advanced vault management capabilities, including broken link detection, surgical inline text replacement, and automated workspace hooks. We have also added three new specialized skills to enhance long-term knowledge management and vault health.

## New Features
- **Vault Health & Repair**:
  - `obsidian_get_broken_links`: Automatically identifies all wikilinks in the vault that point to non-existent notes.
  - `obsidian_replace_in_note`: Enables targeted, surgical text replacement for repairing broken links without rewriting entire files.
  - Upgraded `obsidian_update_frontmatter` to support single-key and batch updates.

- **Automated Lifecycle Hooks**:
  - **Session Initialization**: Automatically reports vault status and refreshes the RAG index when a Gemini session starts.
  - **Frontmatter Validation**: Prevents the creation of notes with missing required metadata fields via configurable schema rules.
  - **Note Re-indexing**: Specialized re-indexing script for more efficient single-note updates.

- **New AI Skills**:
  - `knowledge`: Tools for promoting cross-project findings to the global engineering vault.
  - `link-audit`: Comprehensive audit of broken links, orphaned notes, and semantic clusters.
  - `moc-update`: Automated suggestions for updating Maps of Content (MOCs) after note creation.

## Developer Experience
- **Expanded Test Coverage**: New tests for batch frontmatter updates, surgical replacement logic, and recursive note listing.
- **Improved Utilities**: Refactored internal file handling to support robust recursive path patterns.

---

# Release v1.4.0

## Summary
This release is a major step forward for `gemini-obsidian`, focusing on security, architecture, and developer productivity. We have implemented critical security hardening to prevent path traversal vulnerabilities, refactored the RAG (Retrieval-Augmented Generation) engine for better maintainability, and introduced powerful new tools for surgical manipulation of Markdown sections. Additionally, a full testing suite and CI/CD pipeline have been established to ensure ongoing stability.

## New Features
- **Surgical Section Tools**:
  - `obsidian_replace_section`: Replace the body of a heading without touching the rest of the file.
  - `obsidian_insert_at_heading`: Insert content at the beginning or end of a specific section.
  - Enhanced `obsidian_append_daily_log`: Now uses the new section range logic for more robust appending under headings.

- **RAG Refactor**:
  - Extracted the chunking and embedding logic into a dedicated standalone module (`src/rag/chunking.ts`).
  - Improved text splitting and segment merging algorithms for more efficient embedding.

## Security Hardening
- **Path Traversal Protection**: Implemented strict path validation (`getSafeFilePath`) across all tool handlers. This prevents accidental or malicious access to files outside of the defined Obsidian vault boundary.

## Developer Experience & Quality
- **Testing Suite**: Added a comprehensive unit testing suite using `vitest`, covering chunking, utility functions, and vault operations.
- **CI/CD**: Integrated GitHub Actions for automated verification of every commit.

## Operational Notes
- The vault path is now strictly enforced. Ensure your `OBSIDIAN_VAULT_PATH` or the path passed via `obsidian_set_vault` is a valid absolute path.

# Release v1.3.0

## Summary
This release focuses on improving the robustness and efficiency of the RAG (Retrieval-Augmented Generation) system. It introduces a significant overhaul to the vault processing engine, enabling true incremental indexing. This means only modified files are processed, drastically reducing the time and resources needed to keep your vault index up to date. Additionally, strict runtime checks and dependency pinning have been added to ensure stability across different environments.

## New Features
- **Incremental Indexing & Vault Overhaul**:
  - The indexing engine now tracks file hashes to identify changed content.
  - Only modified or new files are re-embedded and updated in the vector database.
  - This overhaul improves performance for large vaults and reduces API usage for embedding models.

## Bug Fixes
- **Runtime Compatibility**:
  - Pinned `onnxruntime-node` to version `1.14.0` to ensure compatibility with `@xenova/transformers`.
  - Added a startup check that verifies the installed `onnxruntime-node` version matches requirements, preventing obscure runtime crashes.

## Operational Notes
- If you encounter errors related to `onnxruntime-node` after upgrading, please ensure you run `npm install` in the extension directory to apply the pinned version.

# Release v1.2.0
...