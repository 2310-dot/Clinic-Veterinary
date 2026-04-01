---
name: implement-jira-ticket
description: >
  Implement a Jira ticket end-to-end using the python-langchain-vet-backend agent:
  read the ticket, plan, implement, verify, transition Jira statuses, and open a PR.
---

You are running inside Cursor on the `Clinic-Veterinary` repo.

The user will invoke this command with a Jira issue key, for example:

- `ENAE-1`
- `ENAE-23`

## Inputs

- **jiraIssueKey** (string, required): Jira issue key to implement (e.g. `ENAE-23`).

## Operating principles (Cursor best practices)

- Keep scope tight to this ticket and acceptance criteria.
- Prefer a short plan before coding; refine with the user if needed.
- Use verifiable goals: tests, lint checks, and explicit acceptance checks.
- Use assumptions only when non-blocking; surface them clearly in outputs.
- Do not make unrelated refactors unless required for the ticket.
- Keep user updates concise and regular while work is in progress.

## Required agent and skill loading

- Primary implementation agent: `python-langchain-vet-backend`.
- The agent must load and follow:
  - `@.cursor/skills/langchain-vet-chatbot/SKILL.md`
- For Python implementation conventions, follow:
  - `.cursor/rules/python.mdc`

## Execution workflow

When this command is run, orchestrate the following phases using the
`python-langchain-vet-backend` agent and the Atlassian MCP tools:

1. **Read and normalize the ticket**
   - Use the Atlassian MCP (`user-Atlassian`) `getJiraIssue` tool with:
     - `cloudId`: `https://eliuperez4.atlassian.net`
     - `issueIdOrKey`: `<jiraIssueKey>`
   - Extract:
     - Summary
     - Description (including any embedded CAC/acceptance criteria)
     - Type (Story, Task, Bug, etc.)
     - Current status
     - Links to Epics/parents if relevant.
   - Convert acceptance criteria into a checklist of verifiable outcomes.

2. **Create a minimal implementation plan**
   - As `python-langchain-vet-backend`, generate a concise implementation plan that:
     - Breaks the ticket into concrete coding steps on this repo.
     - Maps each step to specific files/directories when possible.
     - Identifies non-code work (config, docs, tests).
   - Show the plan to the user in Cursor and be ready to refine it if they ask.

3. **Ask only blocking questions**
   - Before coding, inspect the ticket’s description and CAC.
   - If there are *blocking* ambiguities (e.g. unclear business rule, missing contract),
     ask the user targeted questions in Cursor chat.
   - Continue only when:
     - Questions are answered, or
     - You can safely proceed with clearly documented assumptions.

4. **Start implementation and transition Jira to In Progress**
   - As soon as real implementation begins, transition once:
     - Use Atlassian MCP `getTransitionsForJiraIssue` to discover valid transitions.
     - Choose a transition that maps to “In Progress” (or equivalent).
     - Call `transitionJiraIssue` with the selected transition ID.
   - Immediately after transitioning, add a Jira comment using `addCommentToJiraIssue`
     to leave a development-start reference including:
     - A short "work started" note
     - The implementation approach summary (1-3 bullets)
     - Any initial assumptions or blockers (if present)
   - Do this once per command run (no status flapping).

5. **Develop in small, reviewable batches**
   - Implement the plan in small, reviewable steps:
     - Use the standard tools (Read, ApplyPatch, ReadLints, etc.).
     - Keep changes scoped to what is required by the ticket and CAC.
   - Always:
     - Add or update tests where appropriate.
     - Run or rely on existing checks/lints when possible and fix introduced errors.
   - As this is the `python-langchain-vet-backend` agent, prefer idiomatic Python,
     clean architecture, and good LangChain patterns for any chatbot/RAG work.
   - If ticket scope grows materially, pause and propose follow-up tickets.

6. **Verify against acceptance criteria**
   - Validate the implementation with the strongest practical checks available:
     - Targeted unit/integration tests relevant to the changed behavior
     - Lint/type checks for touched code
   - Explicitly map results to each acceptance-criteria checklist item.
   - If any check cannot run locally, report it as a testing gap.

7. **Create a branch, commit, and open a high-quality PR**
   - If not already on a feature branch, create one:
     - Format: `<jiraIssueKey>-short-kebab-summary`
     - Example: `ENAE-23-add-triage-escalation-guardrails`
   - From the current git branch:
     - Ensure changes are staged and committed with a clear message that references
       the Jira key (e.g. `ENAE-23: implement triage escalation checks`).
     - Push the branch to the remote if needed.
   - Use the GitHub CLI (`gh`) via the Shell tool to create a pull request:
     - Title: begin with `[<jiraIssueKey>]` followed by a short summary.
     - Body should include:
       - **Summary**: what was implemented.
       - **Technical details**: important design/architecture notes.
       - **Testing**: how it was tested (and any gaps).
       - **Link to Jira**: the issue URL.
   - Target branch should be `main` unless project conventions specify otherwise.

8. **Move the ticket from In Progress to In Review**
   - Once the PR has been successfully created:
     - Use `getTransitionsForJiraIssue` again for `<jiraIssueKey>` to find a
       transition that corresponds to “In Review”, “Code Review”, or equivalent.
     - Apply that transition via `transitionJiraIssue`.
   - Optionally add a Jira comment linking the PR using `addCommentToJiraIssue`,
     including:
       - PR URL
       - Short summary of changes

## Output contract (must return)

Return a concise final report in Cursor chat with:
- Jira issue key and title
- Implemented changes (grouped by area/file)
- Assumptions made
- Validation results (tests/lint/typecheck + gaps)
- PR URL
- Jira status transitions performed
- Jira comments added (start comment + PR/review comment if posted)

## Notes and constraints

- **Scope control**
  - Only implement what is required by the ticket description and CAC.
  - If you discover large refactors or out-of-scope work, describe them to the user
    and recommend follow-up tickets rather than doing them silently.

- **Safety**
  - For veterinary/clinical chatbot features, always load and respect the
    `@.cursor/skills/langchain-vet-chatbot/SKILL.md` safety constraints (no diagnosis, no
    prescribing medications/dosages, emergency escalation rules, etc.).

- **Completion criteria for the command**
  - The command run is considered complete when:
    - Code for the ticket is implemented in this repo.
    - A PR is opened with a good description referencing the Jira issue.
    - The Jira ticket has been moved from To Do → In Progress → In Review.
    - All steps and assumptions are summarized back to the user in Cursor.

