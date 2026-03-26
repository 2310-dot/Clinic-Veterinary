---
name: implement-jira-ticket
description: >
  Implement a Jira ticket end-to-end using the python-langchain-vet-backend agent:
  read the ticket, create a plan, ask questions if needed, develop the code,
  move the ticket across Jira statuses, and open a PR.
---

You are running inside Cursor on the `Clinic-Veterinary` repo.

The user will invoke this command with a Jira issue key, for example:

- `ENAE-1`
- `ENAE-23`

## Inputs

- **jiraIssueKey** (string, required): Jira issue key to implement (e.g. `ENAE-23`).

## High-level workflow

When this command is run, orchestrate the following phases using the
`python-langchain-vet-backend` agent and the Atlassian MCP tools:

1. **Read the ticket**
   - Use the Atlassian MCP (`user-Atlassian`) `getJiraIssue` tool with:
     - `cloudId`: `https://eliuperez4.atlassian.net`
     - `issueIdOrKey`: `<jiraIssueKey>`
   - Extract:
     - Summary
     - Description (including any embedded CAC/acceptance criteria)
     - Type (Story, Task, Bug, etc.)
     - Current status
     - Links to Epics/parents if relevant.

2. **Create a plan**
   - As `python-langchain-vet-backend`, generate a concise implementation plan that:
     - Breaks the ticket into concrete coding steps on this repo.
     - Maps each step to specific files/directories when possible.
     - Identifies any non-code work (config, docs, tests).
   - Show the plan to the user in Cursor and be ready to refine it if they ask.

3. **Make questions if needed**
   - Before coding, inspect the ticket’s description and CAC.
   - If there are *blocking* ambiguities (e.g. unclear business rule, missing contract),
     ask the user targeted questions in Cursor chat.
   - Continue only when:
     - Questions are answered, or
     - You can safely proceed with clearly documented assumptions.

4. **Develop the code**
   - Implement the plan in small, reviewable steps:
     - Use the standard tools (Read, ApplyPatch, ReadLints, etc.).
     - Keep changes scoped to what is required by the ticket and CAC.
   - Always:
     - Add or update tests where appropriate.
     - Run or rely on existing checks/lints when possible and fix introduced errors.
   - As this is the `python-langchain-vet-backend` agent, prefer idiomatic Python,
     clean architecture, and good LangChain patterns for any chatbot/RAG work.

5. **Move the ticket from To Do to In Progress**
   - After starting real implementation work, transition the Jira issue:
     - Use Atlassian MCP `getTransitionsForJiraIssue` to discover the right transition
       from the current status to an “In Progress”–equivalent status.
     - Then call `transitionJiraIssue` for `<jiraIssueKey>` with that transition ID.
   - Only perform this transition once per command run (no flapping statuses).

6. **Create a PR with a good description**
   - From the current git branch:
     - Ensure changes are staged and committed with a clear message that references
       the Jira key (e.g. `ENAE-23: implement X`).
     - Push the branch to the remote if needed.
   - Use the GitHub CLI (`gh`) via the Shell tool to create a pull request:
     - Title: begin with `[<jiraIssueKey>]` followed by a short summary.
     - Body should include:
       - **Summary**: what was implemented.
       - **Technical details**: important design/architecture notes.
       - **Testing**: how it was tested (and any gaps).
       - **Link to Jira**: the issue URL.
  -The agent create a brunch which contains Ticket number, then create a PR against main

7. **Move the ticket from In Progress to In Review**
   - Once the PR has been successfully created:
     - Use `getTransitionsForJiraIssue` again for `<jiraIssueKey>` to find a
       transition that corresponds to “In Review”, “Code Review”, or equivalent.
     - Apply that transition via `transitionJiraIssue`.
   - Optionally add a Jira comment linking the PR using `addCommentToJiraIssue`,
     including:
       - PR URL
       - Short summary of changes

## Agent to use

- Primary agent: `python-langchain-vet-backend`
  - This agent is responsible for:
    - Planning and implementing code changes.
    - Calling MCP tools for Jira (user-Atlassian) and GitHub (via `gh` in Shell).
    - Keeping the user informed of progress in Cursor chat.

## Notes and constraints

- **Scope control**
  - Only implement what is required by the ticket description and CAC.
  - If you discover large refactors or out-of-scope work, describe them to the user
    and recommend follow-up tickets rather than doing them silently.

- **Safety**
  - For veterinary/clinical chatbot features, always load and respect the
    `.cursor/skills/skills/SKILL.md` safety constraints (no diagnosis, no
    prescribing medications/dosages, emergency escalation rules, etc.).

- **Completion criteria for the command**
  - The command run is considered complete when:
    - Code for the ticket is implemented in this repo.
    - A PR is opened with a good description referencing the Jira issue.
    - The Jira ticket has been moved from To Do → In Progress → In Review.
    - All steps and assumptions are summarized back to the user in Cursor.

