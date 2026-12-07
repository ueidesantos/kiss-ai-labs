# Lab 11 — Commit Message Generator

![Lab 11: diff → Ollama → rascunho de commit convencional → `git commit -m` manual.](assets/lab-11-commit-generator.svg)

A small .NET 11 console app that turns a Git diff into a draft conventional-commit message using a local Ollama model. The developer reviews, copies, and runs `git commit -m` manually — the app never commits for you.

## What you build

A console application that:

1. Reads a Git diff from `--diff-file <path>`, standard input, or a synthetic `--demo` mode.
2. Calls a local Ollama model (`/api/tags` + `/api/generate`) to draft a conventional-commit message in Brazilian Portuguese.
3. Prints the draft to the terminal for you to copy and use with `git commit -m`.

The app does **not** run `git commit`, `git add`, `git push`, or any Git command. It never writes your diff or the generated message to disk, logs, or telemetry.

## Prerequisites

- .NET SDK with `net11.0` support
- [Ollama](https://ollama.com/) installed and running (`http://localhost:11434`)
- A generation model installed, e.g. `ollama pull llama3.2`
- Keep inference local: set `OLLAMA_NO_CLOUD=1` and restart Ollama before running

## Run the lab

From the repository root:

```bash
# 1. Ensure Ollama is running and the model is installed
ollama list
ollama pull llama3.2

# 2. Demo mode (synthetic diff, no Git needed)
dotnet run --project 11-commit-generator/src -- --demo

# 3. With a real diff from your repository
git diff -- src | dotnet run --project 11-commit-generator/src

# 4. From a diff file
git diff > miudificuldade.patch
dotnet run --project 11-commit-generator/src -- --diff-file miudificuldade.patch
```

Then copy the printed draft and run:

```bash
git commit -m "feat(carrinho): adiciona cálculo de frete por CEP"
```

## Environment variables

| Variable | Default | Description |
|---|---|---|
| `OLLAMA_BASE_URL` | `http://localhost:11434` | Ollama endpoint (loopback HTTP only) |
| `OLLAMA_MODEL` | `llama3.2` | Local model name |
| `MAX_DIFF_BYTES` | `65536` | Maximum diff size in bytes |

## Concepts

- **Grounded generation:** the prompt tells the model to use only facts present in the diff and not to invent issue numbers or file paths.
- **Human in control:** the app drafts; you review and commit.
- **Local-only:** everything runs on your loopback Ollama endpoint; nothing is sent to external services.
- **Input safety:** the diff is never accepted as a raw command-line argument value, to avoid leaking it into shell history.

## Limitations

- The model may hallucinate issue numbers, PR references, or file paths not in the diff. Always review the draft before committing.
- Large diffs are truncated at `MAX_DIFF_BYTES` (64 KB by default). Split big changes into smaller commits for better messages.
- No end-to-end `git commit` validation is performed by the app; that is your step in your own repository.

## Related

- [SPEC — Lab 11](../specs/lab-11-commit-generator/SPEC.md)
- [ADR-001 — Local Ollama draft generator, human runs `git commit`](../specs/lab-11-commit-generator/ADR-001.md)
- Lab 10 (invitation draft with human review) follows the same "draft → review → copy" pattern.

## License

Use it for learning.
