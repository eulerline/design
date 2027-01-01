# Conventions

What every tool does the same way, so that a caller who has learned one has learned them all.

> **Status: proposed.** These become fixed when the first two contracts (Eulerline's client contract and Eulerchecker's contract) adopt them. Until then, a contract that needs something different should change this page first, in a pull request here.

## The three kinds of answer

Every command that judges something gives one of three kinds of answer. Each tool names its own results and says which kind each one is.

| Kind | Meaning | Examples |
|---|---|---|
| **Positive** | The tool worked, and the answer is yes | landed, falsified |
| **Negative** | The tool worked, and the answer is no | ejected, not falsified |
| **Indeterminate** | The tool could not tell | cannot falsify, stopped because an answer could not be read |

**An indeterminate answer is never a pass.** A caller that treats it as one is wrong, and a tool must never report it in a way that can be mistaken for positive.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Positive, or the command did what it was asked |
| 3 | Negative |
| 64 | Usage error: the command line or the configuration is wrong |
| 65 | Indeterminate: cannot answer. Fail closed |
| 75 | Temporary: nothing was wrong, try again later (for example, another run holds the turn) |
| Any other | An internal error. Callers treat it as indeterminate |

A tool uses no other codes for its results.

## Output

- **Standard output is one JSON document and nothing else.** Text for people goes to standard error.
- Every document has the same envelope:

```json
{
  "schema": "eulerline/<tool>/<kind>/v1",
  "tool": "<tool>",
  "version": "<tool version>",
  "kind": "positive | negative | indeterminate",
  "result": "<the tool's own name for the result>",
  "reason": "<one sentence a person can read>",
  "data": {},
  "metadata": {}
}
```

- `data` holds what is specific to the tool and is described by that tool's schema.
- `metadata` is whatever the caller passed in, returned unchanged. Tools never look inside it.
- A change that breaks a reader means a new schema version. Adding a field does not.
- Times are UTC in ISO 8601. Commits are full hashes.
- No names or email addresses. People and accounts appear as the platform's ids only.

## Command line

- Long flags in kebab case, such as `--base` and `--test-command`. No positional arguments whose order matters.
- The same flag means the same thing in every tool. `--base` and `--head` always name commits.
- `--help` and `--version` everywhere.
- A command never asks a question on the terminal.

## Configuration

- One directory at the root of the repository being served: `.eulerline/`, with one JSON file per tool.
- **Configuration is read from the protected base branch, never from the change being judged.** A change must not be able to reconfigure the tool that judges it.
- Every setting has a safe default. A setting a tool does not recognise is a usage error, not something to ignore.

## How a tool is fetched and run

- A tool is fetched by exact version and checked against a published checksum before it runs.
- A tool needs no network access beyond the platform it serves.
- A tool leaves the working tree as it found it, on every exit path.

## Changing this page

Open a pull request here and name the contracts it affects. The contracts follow after it is merged.
