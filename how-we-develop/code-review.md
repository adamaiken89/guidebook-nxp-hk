# Code review <!-- omit in toc -->

## Why we do code reviews

1. Identify and fix potential bugs or issues early
2. Promote better code quality and maintainability
3. Share knowledge across the team
4. Ensure consistency in coding standards

## First principle

Both **author** and **reviewers** need to work together

## General principles

### Author

- Include the ticket number in the commit message
  - GitHub will link to the respective JIRA tickets
- Do a self review
- Comment on your pull request if necessary

- When working with complex database queries
  - Request raw queries
  - Request query execution plans

- When working with complex logic
  - Provide graphical illustrations
  - Avoid lengthy description

### Reviewer

- Approve working code only
- Facilitate more good code
  - Do you understand the change?
  - Do you think you can code a similar change?
  - Do you think you can add features on top of this change?

## Technical guides

This guide is specific to our team's practices and preferences.

For more information, see [Application Development](application-development.md) for coding standards and [Database Design](database-design.md) for database design guidelines

## PR checklist

Using a consistent template for pull requests improves review efficiency

On each repository, add your template to `.github/PULL_REQUEST_TEMPLATE.md`

For more information, see [PR Checklist](pr-checklist.md)

## Reference

- [SmartBear – Best practices for code review](https://smartbear.com/learn/code-review/best-practices-for-peer-code-review)
- [Google – Code review developer guide](https://google.github.io/eng-practices/review)
- [GitLab – Code review guidelines](https://docs.gitlab.com/ee/development/code_review.html)

## Books recommended

- ["Looks Good To Me"](https://www.manning.com/books/looks-good-to-me) by Michael Lynch
- [99 Bottles of OOP](https://sandimetz.com/99bottles) by Sandi Metz and Katrina Owen
