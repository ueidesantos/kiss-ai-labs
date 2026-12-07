# SPEC — Lab 11: Commit Message Generator

- **ID:** LAB-011
- **Status:** In progress (implementation complete; model-backed validation pending Ollama)
- **Product owner:** User
- **Coordinator:** Codex
- **Last updated:** 2026-12-06

## 1. Problem and context

Writing good commit messages is a repetitive task. Developers often skip details, write vague messages, or forget the conventional-commit format. KISS AI Labs lacks a small, local example of using an LLM to turn a Git diff into a draft commit message that the developer reviews before committing.

## 2. Goal and expected outcome

Deliver a minimal .NET console lab that reads a Git diff, asks a local Ollama model to draft a conventional-commit-style message in Brazilian Portuguese (or English), and displays it for the developer to review, edit, and copy — never running `git commit` itself. The example teaches grounded generation from unstructured input, local-only processing, and keeping the human in control.

## 3. Users and journeys

- **Users:** .NET developers and students learning to integrate LLMs into developer tooling.
- **Primary journey:** The developer produces a diff (`git diff` or `git diff --cached`), runs the lab with that diff, reviews the generated message draft, copies it, and runs `git commit -m` manually.
- **Relevant states:** setup guidance, missing diff, empty diff, ready for input, generated draft, unavailable local model, invalid model output, diff-too-large, and recovery guidance.

## 4. Scope

### In scope

- A small .NET 11 console app using a local Ollama model to draft a commit message.
- Input: a Git diff passed through a file path (`--diff-file`), standard input, or a `--demo` mode with a synthetic sample diff.
- Output: a draft commit message in conventional-commit style (type, scope optional, subject, optional body and footer) written to the console for the user to copy.
- The app must not run `git commit` or any Git command; it only reads the diff text supplied by the user.
- Local-only inference via Ollama `/api/tags` and `/api/generate`; redirects disabled, proxies disabled, loopback endpoint only.
- Input size guard: reject or truncate diffs above a configurable maximum and warn the user.
- Synthetic sample input; no real repository diffs are committed to the repository.
- SDD traceability: SPEC → implementation → validation evidence.

### Out of scope

- Running Git commands (`git commit`, `git add`, `git push`, etc.).
- Automatically committing or pushing changes.
- Interacting with GitHub, GitLab, Azure DevOps, or any remote repository.
- Reading repository history, branch names, or file contents beyond the supplied diff.
- Persisting diffs or generated messages to disk, logs, telemetry, or committed output.
- Multi-language commit-message selection beyond a simple language flag.
- Suggesting code changes, explaining the diff beyond the commit message, or reviewing code quality.

## 5. Functional requirements

| ID | Requirement | Priority | Acceptance criterion/criteria |
|---|---|---|---|
| REQ-1 | The app must accept a Git diff from a file (`--diff-file <path>`), standard input, or a synthetic `--demo` mode, and must not take the diff as a command-line argument value. | Must | AC-1 |
| REQ-2 | The app must use the configured local Ollama model to produce a conventional-commit-style draft message in Brazilian Portuguese based only on the supplied diff; it must not invent file paths, issue numbers, or change summaries not present in the diff. | Must | AC-2 |
| REQ-3 | The generated draft must follow the conventional-commit structure: type (feat, fix, docs, refactor, test, chore, etc.), optional scope, subject, optional body, and optional footer. | Must | AC-3 |
| REQ-4 | The app must display the draft for the developer to review, edit, and copy; it must not run `git commit` or persist the diff or message. | Must | AC-4 |
| REQ-5 | The app must validate that the configured model is installed locally in Ollama before generating; missing model, unreachable endpoint, redirects, and empty/invalid input must produce clear recovery guidance. | Must | AC-5 |
| REQ-6 | The app must handle diffs larger than the configured maximum with a clear warning and either truncation or rejection. | Must | AC-6 |
| REQ-7 | The lab must provide a synthetic walkthrough and make the prototype's limitations clear. | Must | AC-7 |

## 6. Non-functional requirements and constraints

| ID | Requirement/constraint | How to verify |
|---|---|---|
| NFR-1 | Keep the implementation small and consistent with repository conventions (.NET 11 console app, direct Ollama HTTP calls, no unneeded abstractions). | Review changed files and setup/run steps. |
| NFR-2 | Keep inference on the configured loopback Ollama endpoint, verify the model appears in `/api/tags`, disable proxies and HTTP redirects, and document `OLLAMA_NO_CLOUD=1` plus restarting Ollama; do not call any Git hosting service or run Git commands. | Inspect network endpoint, model check, redirect behavior, and setup guide. |
| NFR-3 | Do not write diff input or generated messages to files, logs, telemetry, or committed output. They exist only for the current console interaction. | Inspect implementation and run output. |
| NFR-4 | Diff input must be read only from the explicit sources (file, stdin, or demo); never from CLI argument values, to avoid leaking diff text into shell history. | Inspect argument handling and usage errors. |
| NFR-5 | Do not claim a real commit flow was validated unless it was tested manually by the user with their own repository. | Record commands and limitations. |

## 7. Acceptance criteria

### AC-1 — Accept diff input (REQ-1, NFR-4)
- **Given** the developer runs the app
- **When** they supply a diff through `--diff-file`, standard input, or `--demo`
- **Then** the diff is read from the explicit source, no diff text is accepted as a CLI argument value, and end-of-input exits as cancellation

### AC-2 — Generate grounded commit message (REQ-2)
- **Given** a non-empty diff is supplied
- **When** the local model generates the draft
- **Then** it is in Brazilian Portuguese, conventional-commit style, contains only facts present in the diff, and invents no issue numbers, file paths outside the diff, or change summaries not supported by the diff

### AC-3 — Conventional-commit structure (REQ-3)
- **Given** the generated draft
- **When** inspected
- **Then** it begins with a recognized type (`feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `build`, `ci`, `perf`, `style`, `revert`) followed by an optional scope and a subject

### AC-4 — Human stays in control (REQ-4, NFR-2, NFR-3)
- **Given** the draft has been generated
- **When** the app finishes
- **Then** it displays the text for the developer to copy, runs no Git command, and stores no diff or message

### AC-5 — Validate local Ollama model and handle errors (REQ-5)
- **Given** configuration is missing/invalid, the model is not installed, or Ollama is unreachable
- **When** the app starts or generates
- **Then** it reports the failing step and a concrete recovery action without exposing credentials or input values; cloud model names and models absent from the local `/api/tags` list are rejected, and redirects are not followed

### AC-6 — Handle oversized diffs (REQ-6)
- **Given** a diff larger than the configured maximum
- **When** the app processes it
- **Then** it warns the developer and either truncates with a notice or rejects with guidance to split the change

### AC-7 — Run synthetic walkthrough (REQ-7)
- **Given** the learner has installed the documented local model
- **When** they run `--demo`
- **Then** it creates a sample commit-message draft using fictional data and runs no Git command

## 8. Data, interfaces, and integrations

- **AI:** Local Ollama `/api/generate` endpoint; default URL `http://localhost:11434` and default model `llama3.2`, following repository conventions. The developer supplies the diff; the app does not browse repositories or run Git.
- **Git:** None. The app reads only the diff text supplied by the user and never executes `git`.
- **Inputs:** A unified diff (text). Sources: `--diff-file <path>`, standard input, or `--demo` synthetic diff. Maximum size: 64 KB by default, configurable via `MAX_DIFF_BYTES`.
- **Output:** A conventional-commit draft message printed to stdout for the developer to copy. No file or network output.
- **Retention:** Diff input and generated output exist only for the current console interaction. The app does not write them to disk or log them.

## 9. UX and content

Keep the flow to one short terminal session: accept a diff, show setup/runtime errors if any, show the generated draft, show a copy/commit reminder, exit. Provide explicit setup, loading, success, empty-input, missing-diff, oversized-diff, and Ollama-error messages. Avoid claims that this is production-ready automation; the developer always reviews and runs `git commit` manually.

## 10. Technical design

Approved solution: .NET 11 console app, direct loopback Ollama `/api/tags` and `/api/generate` calls with redirects disabled and proxies disabled, conventional-commit prompt instructing the model to use only diff facts, console-only draft output, and `--diff-file` / stdin / `--demo` input sources. Configure Ollama with `OLLAMA_NO_CLOUD=1` and restart the service. See [ADR-001](ADR-001.md).

## 11. Implementation plan

| Task | Requirements | Owner | Dependencies | Status |
|---|---|---|---|---|
| Define scope and acceptance criteria; pass Gate 1 | REQ-1–REQ-7, NFR-1–NFR-5 | User / Coordinator | User decision received | Complete |
| Record design and privacy boundaries; pass Gate 2 | REQ-1–REQ-7, NFR-1–NFR-5 | Coordinator / Architect | Gate 1 | Complete |
| Implement app, README, and demo diff | REQ-1–REQ-7 | Implementation agent / Coordinator | Gate 2 | Complete |
| Build and record synthetic-run limitations | All | Coordinator / QA | Implementation | Complete (build passed; Ollama-dependent runs pending) |

## 12. Validation plan and evidence

| Scenario/REQ | Layer | Command or procedure | Result/evidence |
|---|---|---|---|
| AC-1 / REQ-1 | Manual | Run with `--diff-file`, stdin, and `--demo`; verify no diff text accepted as CLI argument | Passed for --help/unknown-arg; empty-diff rejection verified via stdin. `--demo` full flow needs Ollama. |
| AC-2 / REQ-2 | Manual/model | Use a synthetic diff and inspect that the draft is in Brazilian Portuguese and adds no unsupported facts | Pending — requires Ollama with a local model. |
| AC-3 / REQ-3 | Manual/code | Inspect that the draft starts with a recognized conventional-commit type | Pending — requires Ollama. |
| AC-4 / REQ-4 | Code/manual | Inspect that no Git command runs and nothing is persisted | Passed — code inspection confirms no `git` invocation and no persistence. |
| AC-5 / REQ-5 | Manual | Exercise missing model, stopped Ollama, invalid URL | Pending — requires Ollama. |
| AC-6 / REQ-6 | Manual | Supply a diff above the configured maximum | Pending — requires Ollama for full flow; truncation logic implemented and built. |
| AC-7 / REQ-7 | Manual | Run `--demo` and verify no Git command runs | Pending — requires Ollama. |

## 13. Risks, questions, and pending decisions

| Item | Impact | Owner | Resolution |
|---|---|---|---|
| The model may hallucinate issue numbers, PR references, or file paths not in the diff. | A generated message could reference nonexistent tickets. | Developer | Prompt instructs the model to use only diff facts; AC-2 requires review before commit. |
| Large diffs may exceed the model's context or produce poor summaries. | Lower message quality for big changes. | Developer | 64 KB default cap with warning; user can split changes into smaller commits. |
| Real commit flow is never automated by the app. | No end-to-end `git commit` validation possible without a user repository. | User / Coordinator | Document clearly; do not claim automated commits. |

## 14. Change history

| Date | Change | Reason/approver |
|---|---|---|
| 2026-12-06 | Initial draft for commit-message generator lab. | User request; coordinator created SPEC from template. |
