# Data migration <!-- omit in toc -->

Table of contents

- [Requirements](#requirements)
  - [Types of data](#types-of-data)
  - [Source and destination](#source-and-destination)
  - [Scope](#scope)
- [Preparation](#preparation)
  - [Scripting](#scripting)
  - [Actual amount of work](#actual-amount-of-work)
  - [Time](#time)
  - [Engineers input](#engineers-input)
  - [Data quality](#data-quality)
  - [Drill](#drill)
  - [Manual data and configuration](#manual-data-and-configuration)
  - [Execution agenda](#execution-agenda)
- [Execution](#execution)
- [Follow-ups](#follow-ups)

## Requirements

### Types of data

- Records in database
- Files
  - Any convenient tools to transfer directly?
- Hardcoded data in the old system

### Source and destination

- Same kind of database?
- Same table structure?
- Same field and table naming?

- Same kind of storage?
- Same folder structure?
- Same filenames?

### Scope

- All records vs selected set of data
- Confirmed scope
- Manual effort
- User migration (login required)

## Preparation

### Scripting

- For data migration
- For file migration
- For user migration
- For testing
- Code review on scripts
- Single document per script

### Actual amount of work

### Time

- Estimate the execution time

### Engineers input

- Enough engineers

### Data quality

- Whether data cleanup is needed
  - Normalize emails
  - Duplicate data
  - Corrupted data

### Drill

- Who to test
- What to test
- Use real project(s)
- Measure the time needed for each step

### Manual data and configuration

- Who will do it
- When it can be completed
- Does it block normal use?

### Execution agenda

- Start date & time
- (Expected) Finish date & time
- Task Checklist
  - Define execution order on EACH task
  - Identify if task can execute at the same time

## Execution

- Good and stable NETWORK
- Start ahead

  - ANY static / old data can be DONE beforehand
    - files half year from NOW

- Let the stakeholders know when
  - Start Migration
  - Finish Migration
  - Testing Ready
  - Start Testing
  - Finish Testing
  - Issues
- Focus
  - Do not arrange any extra work
- Get help if necessary
- Errors
  - Fix those only if they are critical blockers
  - Avoid adding something not on the scope

## Follow-ups

1. Monitor and fix critical data issues for 1 week post-migration

2. Prioritize and schedule any additional tasks discovered
