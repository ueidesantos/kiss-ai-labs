# Validation — Lab 11: Commit Message Generator

Link each run to a REQ/AC in the SPEC. Record the date, relevant environment, and evidence; do not mark anything as passed unless it was actually run.

| ID | Requirement/scenario | Type | Command or procedure | Result | Evidence/notes |
|---|---|---|---|---|---|
| AC-1 / REQ-1 | Accept diff via --diff-file, stdin, and --demo; no diff as CLI argument | Manual | `dotnet run --project 11-commit-generator/src -- --help`; `echo "" | dotnet run ...`; `dotnet run ... -- --invalid-arg` | Passed | Help prints; invalid argument rejected with exit code 2; empty diff rejected before reaching Ollama. |
| AC-2 / REQ-2 | Grounded commit message in Brazilian Portuguese | Manual/model | Requires Ollama running with `ollama pull llama3.2`; run `--demo` or supply a diff and inspect the draft | Pending | Ollama not available in this environment; cannot run model-backed validation. |
| AC-3 / REQ-3 | Conventional-commit structure (type, scope, subject) | Manual/model | Same as AC-2; inspect that draft starts with a recognized type | Pending | Depends on Ollama. |
| AC-4 / REQ-4 | Human in control; no Git command; nothing persisted | Code/manual | Code inspection: no `git` invocation, no file/log/telemetry writes | Passed | Program.cs contains no `git` command execution and no persistence. |
| AC-5 / REQ-5 | Validate local Ollama model; handle missing model, unreachable endpoint, redirects | Manual | Stop Ollama; configure a cloud model name; confirm clear errors | Pending | Depends on Ollama. Code paths for redirect/proxy disabling and `/api/tags` verification are implemented and built. |
| AC-6 / REQ-6 | Handle oversized diffs (> MAX_DIFF_BYTES) | Manual | Supply a diff above 64 KB; confirm warning and truncation | Pending | Depends on Ollama for full flow; truncation logic is implemented and built. |
| AC-7 / REQ-7 | Synthetic walkthrough with --demo | Manual | `dotnet run --project 11-commit-generator/src -- --demo` with Ollama running | Pending | Depends on Ollama. |

## Build validation

| Step | Command | Result |
|---|---|---|
| Build | `dotnet build 11-commit-generator/CommitGenerator.csproj` | Passed — 0 warnings, 0 errors (.NET 11 SDK preview) |

## Defects and exceptions

| ID | Requirement | Description | Severity | Status/acceptance |
|---|---|---|---|---|
| — | — | — | — | — |

## Summary

- Passed criteria: build succeeds; argument parsing (--help, unknown argument); empty-diff rejection; no Git commands; no persistence of input/output.
- Pending criteria: all model-backed scenarios (AC-2, AC-3, AC-5, AC-6, AC-7) require Ollama installed and running with a local model; not available in this environment.
- Known limitations: no end-to-end `git commit` validation (by design, the developer commits manually); model may hallucinate issue numbers/paths (mitigated by prompt and developer review).
