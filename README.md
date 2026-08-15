# agile-final-project

Final project for the **IBM Product Manager Professional Certificate** — Agile project management with a Kanban board.

This repository hosts the backlog of **ShopEase**, an e-commerce platform, managed with GitHub Projects.

## Contents

- `.github/ISSUE_TEMPLATE/user-story.md` — the user story template used for every item in the backlog.

## User story format

Every story follows:

> **As a** [role] **I need** [function] **So that** [benefit]

## Acceptance criteria format

Every story is validated with Gherkin syntax:

```gherkin
Given [some context]
When [certain action is taken]
Then [the outcome of action is observed]
```

## Kanban board

The board is organised in five columns:

| Column | Purpose |
| --- | --- |
| Product Backlog | All identified stories, not yet scheduled |
| Sprint Backlog | Stories committed for the current sprint |
| In Progress | Stories actively being worked on |
| Review/QA | Stories awaiting review or testing |
| Done | Stories that meet the definition of done |

## Labels

- `enhancement` — new product capability
- `technical debt` — refactoring, migration or test coverage work
