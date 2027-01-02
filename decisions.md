# Decision log

Decisions that affect more than one component. Newest last. A decision is changed by adding a new entry that replaces it, not by editing the old one.

Decisions about a single component are recorded in that component's repository.

## D1. CI is the guardian of main (2027-01-01)

Testing before CI is best effort. CI is strict, and the platform's branch protection is what enforces it.

**Why:** a gate run by the same actor that wrote the change, on that actor's machine, adds time and no independence.

## D2. No server (2027-01-01)

Each tool is one program that runs as a CI job or from a terminal, and keeps any state in the repository it serves.

**Why:** nothing to host or pay for, and it works wherever the platform's own CI works. Each tool's core is written so that a hosted runtime could wrap it later.

## D3. One repository per component (2027-01-01)

Each tool has its own repository, its own contract and its own issues. What spans components lives in the design repository.

**Why:** a tool developed inside a larger project inherits that project's scope and grows with it.

## D4. Contracts before code (2027-01-01)

A component publishes its inputs, outputs and exit codes before it is built, and other components build against that.

**Why:** the boundaries are what keep each tool small.

## D5. A cap on open issues (2027-01-01)

Each component keeps at most ten open issues. A new one means closing or rejecting an old one. Reviews do not file follow-up issues automatically.

**Why:** earlier projects filed work about four times faster than they finished it. A boundary without a limit did not hold.

## D6. The reviewer is not built here (2027-01-01)

Code review, human or automated, is supplied from outside. Which findings block a change is the client's policy.

**Why:** automated review is a crowded, fast-moving field, and the value added here is the policy around it, which belongs to the client.

## D7. Platform adapters are built once (2027-01-01)

The adapters for GitHub, Azure DevOps and GitLab are built inside Eulerline and reused by the other tools.

**Why:** a second set of adapters is a second set of platform bugs.

## D8. Evidence is a schema first (2027-01-01)

The evidence record is defined as a shared format that the tools emit. No collector, store or viewer is built until the format is in use.

**Why:** it is the least defined part, and existing standards for build evidence must be compared first.

## D9. Go (2027-01-01)

The tools are written in Go.

**Why:** one static binary with no runtime, the same in every CI system and on a laptop, with tests that run in seconds.

## D10. A tool's CI wrapper may read the platform (2027-01-01)

Refines D7. The thin wrapper that runs a tool as a CI check may read what it needs from the platform it runs on, such as the base and head of a change request and who set a label. The tool's own program never does: it gets those facts as flags. The wrapper decides nothing beyond turning platform facts into flags and the exit code into a check result.

**Why:** the shared adapters do not exist yet, and a check that runs on one platform should not wait for them. Keeping platform access out of the program means the wrapper can move to the shared adapters later without changing the tool.

## D11. Test commands may be defined on the base (2027-01-01)

Eulerchecker may work out the test commands for a change from definitions on the protected base branch, as well as being given them by the caller. They are never read from the change.

**Why:** a CI check knows which files a change touches, not how to run them, and a change that chose its own test command could choose one that always gives the answer it wants.

## D12. An exemption needs a second identity, and lapses (2027-01-01)

A mark that exempts a change counts only when someone other than the author of the change request set it, and only until new commits are pushed. Agents open change requests under an identity of their own, not under that of the person who maintains the repository.

**Why:** if an agent shares the maintainer's account, the platform cannot tell the two apart, and no mark by the maintainer can count. A mark that outlived new commits would exempt work that nobody had looked at.

## D13. The CI wrapper applies the exemption rule (2027-01-02)

Refines D10. Beside turning platform facts into flags, the wrapper decides whether a mark on a change request counts as an exemption, by the rule in D12. It decides nothing else. The rule is not extended until the checker has been tried on a real repository.

**Why:** whether a mark counts depends on who set it and what happened since, and only the platform knows that. The program never reads the platform, so it cannot decide this itself. The rule already needs more platform reads than anything else in the wrapper, and none of them has been tried on a real change request.
