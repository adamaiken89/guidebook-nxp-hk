# Continuous delivery and release rota <!-- omit in toc -->

Table of contents

- [1. Continuous Delivery](#1-continuous-delivery)
- [2. Old school jargon](#2-old-school-jargon)
  - [2.1. Practical considerations](#21-practical-considerations)
    - [2.1.1 The practices are Delivery Pipelines (Machines)](#211-the-practices-are-delivery-pipelines-machines)
    - [2.1.2 Nature of pipelines](#212-nature-of-pipelines)
  - [2.2. What kinds of pipelines we should have](#22-what-kinds-of-pipelines-we-should-have)
- [3. Release Rota](#3-release-rota)
- [4. Reference](#4-reference)

## 1. Continuous Delivery

> Continuous Delivery is achieved by working so that our software is always in a releasable state
>
> - Quote from Continuous Delivery Pipelines

## 2. Old school jargon

- Continuous Exploration
- Continuous Integration
- Continuous Deployment

For the full explanation, see [SAFe – Continuous delivery pipeline](https://scaledagileframework.com/continuous-delivery-pipeline)

### 2.1. Practical considerations

We can simply define the whole process in two parts

- Continuous Delivery Pipelines
  - Machine handling all the repeated tasks
- Release ROTA
  - The person takes care of non-repeated tasks and irregular blockers

The important elements of Continuous Delivery are

- Lean Mentality
- Agile Practices
  - DevOps Culture

#### 2.1.1 The practices are Delivery Pipelines (Machines)

- A standardized workflow to deliver qualified software to users

#### 2.1.2 Nature of pipelines

- Some parts can be automated

  - Often provides fast, repeatable, standardized and unified response
  - We use Microsoft Teams (ChatOps) as our single platform for notifications

- Some parts need human involvement
  - Often more flexible, more complex, and closer to reality

### 2.2. What kinds of pipelines we should have

Two important pipelines

- Explore the needs & Extract data for further development (Continuous Exploration)
- Lint / Test + Build + Publish (Continuous Integration) + Deploy (Continuous Deployment)

To reduce the lead time and get the feedback as fast as possible, published changes should be visible in actual environments (either development, test or production)

## 3. Release Rota

The only meaningful definition of done to us is to deliver the features to ACTUAL users

There are many cases that cause the delivery to be blocked

- Bugs
- Vulnerability Update
- Database Migration failed

- Although we have a variety of components to detect those
  - Daily Regular Build
  - Automated Test Cases
  - Automated Data Migration Tests
  - Realtime Monitoring on Production Environments
  - Code Review from Peers
- We might probably need further investigation, confirmation
- That is why we have a release manager to focus on those things

- The Release Manager is dedicated to reviewing issues from APM and pipelines in ChatOps
- If issues appear and block the delivery flow, `Release Manager` should be aware of those and fix those ASAP
- `Release Manager` is a shared responsibility, i.e. every engineer should take part in it

## 4. Reference

- [Continuous Delivery Pipelines](https://leanpub.com/cd-pipelines)
