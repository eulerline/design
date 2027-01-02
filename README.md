# Design

The picture of how the Eulerline tools fit together.

This repository holds only what spans more than one component. Each component's own contract, design notes and issues live in that component's repository, and this one links to them. Nothing is written twice.

## Contents

| File | What it holds |
|---|---|
| [component-map.md](component-map.md) | Every component, what it owns, what it does not own, and what passes between them |
| [decisions.md](decisions.md) | Decisions that affect more than one component, with dates and reasons |
| [conventions.md](conventions.md) | What every tool does the same way: exit codes, output, command line, configuration. Proposed |
| [evidence-record.md](evidence-record.md) | The shared record of what was tested and what landed. Not defined yet |

## Components

| Component | Repository | Status |
|---|---|---|
| Eulerline, the merge queue | [eulerline/eulerline](https://github.com/eulerline/eulerline) | Design stage: the [client contract](https://github.com/eulerline/eulerline/blob/main/docs/client-contract.md) is written, with open points. No code yet |
| Eulerchecker, the test checker | [eulerline/eulerchecker](https://github.com/eulerline/eulerchecker) | Early: works from a terminal and as a GitHub action. The action runs on the change requests of its own repository, and has not been tried on another one yet |

## Rules for this repository

1. **Span only.** If something concerns one component, it belongs in that component's repository.
2. **The map changes first.** Moving a responsibility from one component to another is a pull request here before any component changes.
3. **Keep it small.** If this repository grows past a handful of files, it has started to duplicate the components.
4. **Every component points here.** A proposed piece of work that does not fit inside one row of the component map is rejected or sent to the component it does fit.

## License

Apache License 2.0. See [LICENSE](LICENSE).
