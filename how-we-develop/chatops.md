# ChatOps <!-- omit in toc -->

Table of contents

- [Objectives](#objectives)
- [Implementation](#implementation)
- [Tools](#tools)
  - [GitHub](#github)
  - [RSS](#rss)
  - [Jira cloud](#jira-cloud)
  - [DataDog](#datadog)
  - [Figma](#figma)
- [Reference](#reference)

## Objectives

- Remove unnecessary disturbance to check emails regularly
- Centralize all the notifications and system activities in the same platform
- Provide a more real-time and interactive way to receive the messages

## Implementation

Stream most notifications to [Microsoft Teams](https://www.microsoft.com/en-us/microsoft-teams/group-chat-software)

## Tools

### GitHub

#### Channels <!-- omit in toc -->

- `[Backend] Deployment Notifications`
- `[Backend] Repo Notifications`
- `[Frontend] Deployment Notifications`
- `[Frontend] Repo Notifications`
- `[Mobile] Deployment Notifications`
- `[Mobile] Repo Notifications`
- `[Infrastructure] Repo Notifications`

> Please ask your engineering lead for the access to those channels

#### Setup <!-- omit in toc -->

- Go to the channels above
- Connect your GitHub Account through GitHub Bot

#### Benefits <!-- omit in toc -->

- `Tagged` Notifications triggered when someone tags you in GitHub
- Notifications of any kinds of changes / deployment has made to those repositories

> To set up a new channel from scratch, see [ChatOps for Microsoft Teams](https://github.com/integrations/microsoft-teams)

---

### RSS

#### RSS - Channels <!-- omit in toc -->

- `[Backend] Platform Status Alert`

- Please ask your engineering lead for the access to those channels

#### RSS - Setup <!-- omit in toc -->

- N/A

#### RSS - Benefits <!-- omit in toc -->

- Service Availability updates of different platforms

> See [Server Status](serverrss.md)

---

### Jira cloud

#### Apps <!-- omit in toc -->

- Jira Cloud

#### Jira – Setup <!-- omit in toc -->

- Search `Jira Cloud`
- Sign in your Atlassian account
- Pin Jira Cloud in MS Teams

#### Jira – Benefits <!-- omit in toc -->

- Notifications from all the tickets in Jira you have tagged and involved

---

### DataDog

#### DataDog – Channels <!-- omit in toc -->

- Channels in the team: `DataDog Monitor`
  > Ask your engineering lead for access to those channels or teams

- For the integration guide, see [Integration with Microsoft Teams](https://docs.datadoghq.com/integrations/microsoft_teams)

#### DataDog – Setup <!-- omit in toc -->

- N/A

#### DataDog – Benefits <!-- omit in toc -->

- Notifications from the running backend APIs in case there are any errors

---

### Figma

- Find and select the Figma app
- From the app's chat box, type Connect and send the message
- Follow the prompts to connect your Figma account
- Once connected, type `On` into the chat box and send the message to enable notifications

#### Figma – Setup <!-- omit in toc -->

See [ChatOps for Figma](https://help.figma.com/hc/en-us/articles/7405452518423-Figma-and-Microsoft-Teams)

#### Figma – Benefits <!-- omit in toc -->

- Notifications from all the comments in Figma you have tagged and involved

- Illustrations

![figma set up](<chatops - setup.png>)

![figma ChatOps](<chatops - demo.png>)

## Reference

- [What are the benefits of ChatOps](https://www.ibm.com/cloud/blog/benefits-of-chatops)
