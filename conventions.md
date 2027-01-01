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

### When one run judges several things

A run that judges more than one thing, such as several test commands, lists each verdict in `data` and gives one kind for the whole run: the worst of them. Indeterminate is worse than negative, and negative is worse than positive. The exit code follows that kind.

### When the question does not apply

A tool may define a result for a change that its question does not apply to, such as a change declared to have no change in behaviour. That result:

- is a result of its own, of kind positive, with a name that cannot be mistaken for the tool's ordinary positive result;
- is declared only from the protected base branch, or by a mark on the change request that someone other than its author has set, according to the platform's own record;
- lapses, when it was declared by a mark, as soon as new commits are pushed to the change. The mark has to be set again;
- is never declared by a file in the change. That follows from the configuration rule below.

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

**Temporary is not a result.** A command that exits 75 has judged nothing and records no outcome. A change that a queue puts back to wait its turn has no outcome yet; its outcomes are still only the tool's positive and negative results.

## Output

- **A run that reaches an answer prints one JSON document on standard output and nothing else.** Text for people goes to standard error.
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

### When a run reaches no answer

The document is promised for exit codes 0, 3 and 65 from a command that judges, and for nothing else.

| Run | Standard output | Exit code |
|---|---|---|
| Usage error | Empty | 64 |
| Temporary | Empty | 75 |
| Internal error | Undefined: it may be empty or cut short | Any other |
| `--help` | The help text, for people | 0 |
| `--version` | The version, on one line | 0 |

- What went wrong goes to standard error, as text for people.
- **A caller reads standard output only after exit code 0, 3 or 65.** After any other code it ignores whatever is there.
- `--help` and `--version` judge nothing. A caller that wants an answer never passes them, so their exit code 0 cannot be taken for a positive answer.
- **A tool that could not write the whole document does not exit 0 or 3.** A caller that finds no readable document after 0, 3 or 65 treats the run as indeterminate.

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
- A tool undoes every change it made to the working tree, on every exit path.
- Untracked and ignored files written by the commands a tool runs for the caller, such as the caches and reports of a test command, belong to the caller. The tool leaves them where they are and never removes a file it did not create.
- A tool that requires a clean checkout to start may put every tracked file back to that state when it ends, including one that a command it ran has changed.

## Changing this page

Open a pull request here and name the contracts it affects. The contracts follow after it is merged.
