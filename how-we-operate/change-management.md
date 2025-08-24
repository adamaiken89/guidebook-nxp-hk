# Change management <!-- omit in toc -->

Table of contents

- [The key person](#the-key-person)
  - [Responsibilities](#responsibilities)
- [Risk analysis](#risk-analysis)
  - [Risky items](#risky-items)
  - [General guide](#general-guide)
- [Action](#action)
  - [Deployment check](#deployment-check)
- [Reference](#reference)

## The key person

**Release Manager** is a role that everyone should take on.

### Responsibilities

- Ensure CD is working as expected (green)
- Be in charge of the release flow from UAT to production
- Run a health check after the release to production
- Ensure JIRA tasks move along when they have stayed without reason (usually less than two days)
- Handle and communicate between operators when necessary
- **Ensure smoke tests pass before confirming the deployment succeeds**

## Risk analysis

### Risky items

- Infrastructure Change
- New Environment Variables
- DB Schema Change
- Seed Data
- Incompatible Endpoint Interfaces (Params, Query, Body)
- Large Code Change
- Deploy during Peak Hours?

### General guide

- 0 to 1 => Normal
- 2 to 3 => Medium
- More than 4 => High

> The last one is very risky in all cases

## Action

- **Normal risk**
  - Production cross-check
  - Health check

- **Medium risk**
  - Test case demonstration (manual or automated)
  - [Feature toggles](https://martinfowler.com/articles/feature-toggles.html)
  - Always [dark launch](https://martinfowler.com/bliki/DarkLaunching.html) first

- **High risk**
  - [Blue-green deployment](https://www.redhat.com/en/topics/devops/what-is-blue-green-deployment)
  - [Canary release](https://martinfowler.com/bliki/CanaryRelease.html)

### Deployment check

- The engineer who deploys the change should run at least a health check on the test entity in production
- Ensure you have access to the test entity before deploying
- If you do not have access, ask your engineering lead

## Reference

- [How can rotating release managers improve a project's velocity and stability?](https://softwareengineering.stackexchange.com/questions/159789/how-can-rotating-release-managers-improve-a-projects-velocity-and-stability)
