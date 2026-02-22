# DevOps <!-- omit in toc -->

Table of contents

- [Definition](#definition)
  - [Simple definition](#simple-definition)
  - [Old school definition](#old-school-definition)
  - [Methodology – the three ways](#methodology--the-three-ways)
- [Ideal vs reality](#ideal-vs-reality)
- [The three ways](#the-three-ways)
  - [Flow](#flow)
  - [Feedback](#feedback)
    - [System generated](#system-generated)
    - [Human generated](#human-generated)
  - [Experimentation and learning](#experimentation-and-learning)
    - [Culture of continual experimentation](#culture-of-continual-experimentation)
    - [Learning](#learning)
- [Four domains (roles) in DevOps](#four-domains-roles-in-devops)
- [Side note](#side-note)
- [Metrics](#metrics)
- [Reference](#reference)

## Definition

### Simple definition

Dev + Ops = DevOps

### Old school definition

DevOps is the practice of operations and development engineers participating together in the entire service lifecycle, from design through the development process to production support. — [The Agile Admin](https://theagileadmin.com/what-is-devops)

### Methodology – the three ways

- Flow
- Feedback
- Experimentation and Learning

## Ideal vs reality

DevOps = automation through (Infrastructure as Code + ChatOps + APM)

- Ideally, some IT operators need to code and set up tools before product release
- Ideally, some developers are involved in operations

- In practice, some developers shift from application development to operational excellence and automation

## The three ways

### Flow

- System thinking
- Know the process and steps that deliver value to clients ([value stream](https://en.wikipedia.org/wiki/Value_stream))
- Name the steps and map them to stages ([value stream mapping](https://en.wikipedia.org/wiki/Value-stream_mapping))
- Reduce lead time to clients
- Embrace necessary waste and reduce unnecessary overhead
  - Break each task into small units to allow fast flow
  - Visualize flow so everyone sees the pace

### Feedback

- Amplify feedback loops

#### System generated

- Automated testing (unit, integration, end-to-end)
- CI build across environments
- Data migration tests
- Error alerts (APM)

**Ways to improve:** automate, standardize, specify, and speed up

#### Human generated

- Code review
- Usability testing

**Ways to improve:** promote standards, practice, notify, and communicate

### Experimentation and learning

- Culture of continual experimentation and learning

#### Culture of continual experimentation

- Identify and understand risk before experimenting
- Trust and experiment
- Reduce risk to experiment

#### Learning

- Seek good resources and share
- Trust and share
- Embrace failure and share

## Four domains (roles) in DevOps

- **Site reliability**
  - (Passive) Set up metrics and alerts for system monitoring
  - (Active) Simulate extreme conditions to find issues early and evolve the system
  - Prometheus / Grafana / Loki, Chaos Engineering
- **Platform engineering**
  - Integrate and develop tools to enable feedback
  - CI/CD, ChatOps, Helm Chart / Kustomize (application orchestration)
- **Cloud engineering**
  - Cloud-native (Azure, AWS, GCP), containerisation (Docker)
  - Pulumi / CDK / Terraform (infrastructure provisioning), Infrastructure as Code, Zero Trust Architecture
- **Process governance**
  - Define workflows, processes, and standards for development and operations

## Side note

The CALMS (Culture, Automation, Lean, Measurement, Sharing) framework is another way to build a DevOps culture.

## Metrics

- [DORA – DevOps Research and Assessment](https://dora.dev) – A common way to measure software delivery
- [GitHub ESSP – Engineering System Success Playbook](https://resources.github.com/engineering-system-success-playbook) – A practical framework to maintain a good software delivery process

## Reference

- [The DevOps Handbook, 2nd Edition](https://itrevolution.com/product/the-devops-handbook-second-edition)
- [The Phoenix Project](https://itrevolution.com/product/the-phoenix-project)
- [The Unicorn Project](https://itrevolution.com/product/the-unicorn-project)
- [What is DevOps?](https://resources.github.com/devops)
- [Site Reliability Engineering](https://www.oreilly.com/library/view/site-reliability-engineering)
- [The Lean Startup](https://theleanstartup.com)
- [GitLab and the three ways](https://about.gitlab.com/blog/2022/06/15/gitlab-and-the-three-ways-of-devops)
