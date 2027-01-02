# Component map

Each component has one job. The purpose of this page is to keep it that way.

**How to use it:** before proposing work, find the one row it belongs to. If it fits none, or needs two, it is the wrong piece of work or this map needs changing first.

## The components

| Component | Owns | Does not own | Takes in → gives out |
|---|---|---|---|
| **Eulerline** (merge queue) | The order in which changes land, and that the tested commit is the landed commit | Running tests, reviewing, deciding what is worth landing | A queued change → landed or ejected, with a reason |
| **Eulerchecker** (test checker) | Whether a test depends on the change it claims to prove | Writing tests, running the full suite, measuring coverage | A base and a head, with test commands given by the caller or defined on the base → a verdict per test command |
| **Evidence record** | One schema for "what was tested, what landed, and for which requirement" | Collecting, signing, storing or displaying it | Verdicts and outcomes from the tools → one record |
| **Platform adapters** | Talking to GitHub, Azure DevOps and GitLab | Any decision | Built once, inside Eulerline, and reused by the other tools. A tool's CI wrapper may read the platform it runs on, and applies the exemption rule ([D10, D13](decisions.md)) |

## What sits outside

These are not part of the family. They are listed because the boundaries with them matter.

| Outside part | Its job | Boundary |
|---|---|---|
| **A client**, such as an agent harness, a script or a person | Picks work, produces a change, decides its own review policy, publishes the change request | Calls the tools through their contracts. No tool contains concepts that belong to one client |
| **A reviewer**, human or automated | Produces findings on a change | Bought or supplied, not built here. Which findings block is the client's policy |
| **The platform's CI** | Runs the tests | The guardian of the main branch. The tools ask it for results and never replace it |
| **The platform's branch protection** | Enforces who may write to main | The tools rely on it and refuse to run without it |

## Principles that every component follows

1. **CI is strict; testing before CI is best effort.** Nothing a developer's machine reports is treated as proof.
2. **The platform enforces; the tools sequence and judge.** No tool holds a bypass.
3. **A tool holds no trust it does not need.** It asks the platform for facts each time and does not store verdicts it could read again.
4. **An answer that cannot be read is never a pass.**
5. **One program, no server,** unless a component's own design notes record a reason otherwise.
6. **Contracts before code.** Each component publishes its inputs, outputs and exit codes before it is built.

## How they connect

```mermaid
flowchart LR
    client["Client<br/>(harness, script, person)"] -->|publishes change request| platform["Platform<br/>(CI + branch protection)"]
    client -->|enqueue| eulerline["Eulerline"]
    platform -->|runs as a CI check| checker["Eulerchecker"]
    checker -->|verdict| platform
    eulerline -->|asks for CI result| platform
    eulerline -->|fast-forwards main to the tested commit| platform
    eulerline -->|outcome| record["Evidence record"]
    checker -->|verdict| record
    eulerline -->|outcome| client
```

## Changing this map

Open a pull request here first. State which responsibility moves, from where to where, and why. Component changes follow after it is merged.
