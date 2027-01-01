# Evidence record

> **Status: not defined.** This page states what the record is for and what must be settled before it gets a schema.

## Purpose

One record that lets someone who was not there answer, for any commit on main:

- What was tested, and what was the result?
- Was the tested commit the commit that landed?
- Did the tests depend on the change they claim to prove?
- Which requirement or piece of work was the change for?

## Who writes it

| Tool | Contributes |
|---|---|
| Eulerline | The outcome of each landing: the candidate commit, the CI result it relied on, and the commit main moved to |
| Eulerchecker | The verdict for each test it checked |
| A client | The reference to the requirement or work item, passed through the tools as opaque metadata |

No tool collects, signs, stores or displays the record yet (decision D8).

## To settle before writing a schema

1. **Existing standards.** Compare SLSA provenance, in-toto attestations and the platforms' own attestation features against the four questions above. Adopt one if it fits; do not invent a format that an auditor has never seen.
2. **Where it lives.** Beside the tool's state in the repository, attached to the platform's change request, or both.
3. **What makes it trustworthy.** Who can write it, and how a reader can tell it was not edited afterwards.
4. **What must not be in it.** Names, email addresses and anything else that should not be kept forever in a repository.
