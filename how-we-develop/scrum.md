# Scrum <!-- omit in toc -->

Table of contents

- [4 key elements](#4-key-elements)
  - [Values](#values)
  - [Roles](#roles)
  - [Artifacts](#artifacts)
  - [5 (+1) events](#5-1-events)
- [Differences between Scrum and hybrid waterfall](#differences-between-scrum-and-hybrid-waterfall)
  - [Scrum vs hybrid waterfall](#scrum-vs-hybrid-waterfall)
- [Definition of Done (DoD)](#definition-of-done-dod)
- [Kanban in JIRA](#kanban-in-jira)
  - [Development workflow](#development-workflow)
  - [Special stages](#special-stages)
  - [Board 1 – Development board](#board-1--development-board)
  - [Board 2 – Product board](#board-2--product-board)

## 4 key elements

### Values

- Commitment
- Courage
- Openness
- Focus
- Respect

### Roles

- Product Owner
- Development Team
- Scrum Master

### Artifacts

- Product Backlog
- Sprint Backlog
- Increment

### 5 (+1) events

- Sprint - Programming
- Sprint Planning - Meeting
- Daily Scrum - Standup
- Sprint Review - Meeting
- Sprint Retrospectives - Meeting
- (Refinement)

## Differences between Scrum and hybrid waterfall

### Scrum vs hybrid waterfall

- Fixed time-boxing vs fixed scope
- Controllable scope or resources vs controllable resources or time
- Give up non-core features vs delay deliveries
- For more information, see [What is time-boxing](https://www.scruminc.com/what-is-timeboxing)

## Definition of Done (DoD)

For more information, see [Definition of Done](https://www.productplan.com/learn/agile-definition-of-done/)

- Code is peer-reviewed
- Code is checked in
- Code is deployed to test environment
- Code or feature passes regression testing
- Code or feature passes smoke testing
- Code is documented
- Help documentation is updated
- Feature is approved by stakeholders

At NEXPLORE, DoD is not universal. Each project defines its own DoD before starting

## Kanban in JIRA

### Development workflow

- To Do
- In Progress
  - Development
- Ready for Review
  - Ready for Code Review
- Deployed to Dev
  - Deployed to Dev
- QA Testing
  - QA Testing and Developer Bug Fixing
- Release Ready
  - Scheduled to deploy to UAT
- Deployed to UAT
  - Deployed to UAT
  - Acceptance Testing and sign off by clients / delivery team
- Done
  - DoD has fulfilled

### Special stages

- Draft
  - Placeholders for incomplete ticket details
- Cancelled
  - No longer valid
- Blocked
  - Blocked from progressing

### Board 1 – Development board

- It is a Scrum board
- Designed for development
- Visualize every movement of tasks across system

![Sprint Board](<scrum - sprint board.png>)

### Board 2 – Product board

- It is a KanBan board
- Designed for product end-to-end journey from ideas to completion

![Kanban Board](<scrum - kanban board.png>)
