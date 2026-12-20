# ComfyUI Workstation coding contract

Read README.md, ARCHITECTURE.md, CHARACTERS.md and PORTABILITY.md; inspect live relevant branch and any active refactor before changes. ComfyUI owns actual execution, Workstation owns preparation and presentation; preserve one Blueprint system, one component/model authority and one Character library. Do not create a shadow graph runtime.

Use existing automated tests, compile/shell/JSON/package checks and isolated local diagnostics from the repository's release procedure. Distinguish app startup, generated graph handoff, hardware-specific real generation and packaging qualification. Do not download large models, modify host installation or publish releases without applicable approval.

## Shared agent-assisted development

Follow the [Superior MI agent-assisted engineering standard](https://github.com/Superior-MI-Labs/.github/blob/main/docs/architecture/AGENT-CODING.md) for coding tasks, within this repository's existing owner, scope and release gates.

- Start from live branch/revision, applicable instructions and relevant source/tests; check ongoing PRs. Clarify the outcome and acceptance evidence; isolate independent changes and keep one owner per responsibility.
- Reproduce or characterize behavior first when feasible; make a focused patch, then run the existing applicable checks. For UI changes, inspect actual local/fixture behavior. Never weaken tests or invent verification.
- Review the exact diff; report revision, checks and actual outcomes, limitations and remaining gates. No new privileges, paid usage, external effects or release authority are granted by these instructions.
