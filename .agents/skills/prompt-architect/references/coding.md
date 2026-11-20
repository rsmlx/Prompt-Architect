# Coding prompts

Anchor the prompt to the state of the project, expected behavior, and observable acceptance criteria. For an existing project, ask about project context only if it cannot be obtained from the workspace and would change the proposed task.

- Name the requested change and the path through which users or callers experience it. Include environment, inputs and outputs, scope, compatibility to preserve, and any concrete reproduction or example supplied by the user.
- For implementation, have the code agent inspect relevant code, make the authorized change in the repository's conventions, and run applicable checks. For review, keep the task read-only and ask for findings ordered by impact with file locations, evidence, and verification steps. Use supplied commands exactly. When the commands are unknown, have the code agent discover the applicable checks.
- For an unspecified external interface, leave the contract as an input or describe the boundary between code and the pending interface.
- Require a report of actual verification, including any check that could not run. For implementation, report changed behavior as well. When the prompt is for recurring engineering work, combine these checks with the agent workflow.
