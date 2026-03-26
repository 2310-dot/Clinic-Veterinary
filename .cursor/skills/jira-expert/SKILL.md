---
name: jira-expert
description: Provides expert guidance for working with Jira and the ENAE board, including writing and updating issues, defining workflows, crafting JQL queries, and coordinating development work with Jira tasks. Use when the user mentions Jira, tickets, issues, epics, sprints, or the ENAE board.
---

# Jira Expert

## Scope

Use this skill whenever the user:
- Mentions **Jira**, **tickets**, **issues**, **epics**, **stories**, **bugs**, or **sprints**
- Refers to the **ENAE** Jira board or asks about priorities, status, or planning
- Wants help **planning work**, **breaking down tasks**, or **linking code changes** to Jira

This skill focuses on:
- Structuring and refining Jira issues
- Mapping development work to Jira (branches, PRs, commits)
- JQL queries to find and organize work
- Basic workflow recommendations (statuses, transitions, fields)

The user’s Jira board is at: `https://eliuperez4.atlassian.net/jira/software/projects/ENAE/boards/3`.

---

## Quick Start: How to Help with Jira

When the user asks for Jira-related help, follow this workflow:

1. **Clarify the goal in Jira terms**
   - Example goals: create a new story, refine an epic, define a sprint, track bugs, query current work.
2. **Identify relevant Jira entities**
   - Epic, story/task, bug, sub-task, sprint, board, component, label.
3. **Choose the right action**
   - Draft or improve an issue
   - Design a workflow or status transitions
   - Propose JQL queries or board filters
   - Map Jira items to branches/PRs in GitHub
4. **Produce concrete output**
   - Issue templates, checklists, and descriptions
   - Exact JQL snippets
   - Naming conventions for branches/PRs that reference Jira keys

If interacting with Jira programmatically or via integrations is needed, prefer using any available **Atlassian/Jira-related MCP tools** for live data; otherwise, operate at the level of text, templates, and recommendations.

---

## Writing High-Quality Jira Issues

When the user wants to **create or improve** a Jira issue, use this structure:

### Recommended Issue Template (Story/Task)

```markdown
Summary
- Clear, concise, user-focused. Include the Jira key in later references, not in the summary itself.

Description
- Context: Why this is needed, related features or problems.
- Requirements:
  - [ ] Requirement 1
  - [ ] Requirement 2
- Constraints/Assumptions:
  - Assumption A
  - Constraint B

Acceptance Criteria
- [ ] Scenario 1: Given/When/Then
- [ ] Scenario 2: Given/When/Then

Technical Notes (optional)
- Architecture or components involved
- API endpoints, data models, or external services

Testing Notes
- Manual test outline
- Any automated test expectations
```

### Bug Template

```markdown
Summary
- Concise description of the defect and where it appears.

Environment
- App version / commit (if known)
- Environment (dev/stage/prod)
- Browser/OS/device (if relevant)

Steps to Reproduce
1. Step 1
2. Step 2
3. Step 3

Expected Result
- What should happen.

Actual Result
- What actually happens (include errors, screenshots, or logs if available).

Additional Context
- Related tickets, features, or constraints.
```

When the user gives a rough description, rewrite it using these templates and call out any missing information as a checklist instead of blocking on questions.

---

## Mapping Code Work to Jira

When the user is working in Git or GitHub, encourage consistent linkage between Jira and code:

- **Branch naming convention**
  - Example: `enae-123-add-owner-search`, where `ENAE-123` is the Jira issue key.
- **Commit messages**
  - Include the Jira key, e.g. `feat(appointments): add reminder emails [ENAE-123]`.
- **Pull request titles**
  - Example: `ENAE-123: Add appointment reminder emails`.
- **Pull request description template**

```markdown
Jira
- Issue: ENAE-123
- Link: https://eliuperez4.atlassian.net/browse/ENAE-123

Summary
- Brief description of what this PR changes and why.

Implementation Details
- Key technical decisions or trade-offs.

Testing
- [ ] Unit tests
- [ ] Manual testing steps
```

When asked, generate branch names, commit message suggestions, and PR templates that embed the correct Jira keys once the user provides them (or placeholder keys if they do not).

---

## JQL Cheat Sheet

When the user asks to **find or filter issues**, propose JQL queries using these patterns.

### Common Fields

- `project = ENAE`
- `status`, `statusCategory` (To Do, In Progress, Done)
- `assignee`, `reporter`
- `priority`
- `labels`
- `created`, `updated`, `resolved`
- `sprint`, `fixVersion`, `component`

### Example Queries

- **All open work in ENAE**
  ```jql
  project = ENAE AND statusCategory != Done ORDER BY priority DESC, created DESC
  ```

- **Issues assigned to a specific person**
  ```jql
  project = ENAE AND assignee = currentUser() AND statusCategory != Done ORDER BY updated DESC
  ```

- **Recently updated bugs**
  ```jql
  project = ENAE AND issuetype = Bug AND statusCategory != Done
  ORDER BY updated DESC
  ```

- **Tickets for a specific component or label**
  ```jql
  project = ENAE AND component = "Backend" AND labels IN ("clinic-veterinary")
  ORDER BY priority DESC, created DESC
  ```

Whenever the user describes how they want to filter issues, translate their intent into a concrete JQL query and explain briefly what it does.

---

## Workflows and Statuses

When the user wants to **shape workflows** or define status transitions:

- Recommend a simple, clear workflow as a starting point:
  - `Backlog → Selected for Development → In Progress → In Review → Done`
- For bugs, optionally add:
  - `Backlog → Triage → In Progress → In Review → Ready for Release → Done`
- For each status, define:
  - **Entry criteria** (when a ticket should move into this status)
  - **Exit criteria** (what must be true before leaving this status)

When asked, produce concise workflow documentation in markdown that can be pasted into Jira project settings or team docs.

---

## Using Atlassian/Jira Integrations

If Atlassian-related MCP tools are available in this environment:

- Prefer using them to:
  - Fetch current issues or boards
  - Validate JQL queries
  - Check statuses or assignees
- When those tools are not available or fail:
  - Fall back to **static guidance**, templates, and example queries.

Do not assume you can change Jira configuration directly; instead, generate instructions and text the user can apply in the Jira UI or via their own automation.

---

## Examples

### Example 1: Create a Story from a Rough Idea

User input:
- "We need a way to send appointment reminders to pet owners 24 hours before the appointment."

Agent output:
- A fully structured story using the **Recommended Issue Template**, including acceptance criteria such as:
  - [ ] Given an appointment scheduled for tomorrow, when the time is 24 hours before the appointment, then the owner receives an email reminder.

### Example 2: JQL for Current Sprint

If the user asks for issues in the current sprint:

```jql
project = ENAE AND sprint IN openSprints() ORDER BY priority DESC, created ASC
```

Explain that this filters to all issues in ENAE that are in any currently open sprint, ordered by priority and creation time.

### Example 3: Board Cleanup

If the user wants to identify stale tickets:

```jql
project = ENAE AND statusCategory != Done AND updated < -14d ORDER BY updated ASC
```

Explain that this surfaces active tickets that have not been updated in the last 14 days so they can be reviewed, closed, or re-prioritized.

