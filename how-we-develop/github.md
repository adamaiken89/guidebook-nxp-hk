# GitHub <!-- omit in toc -->

Table of contents

- [General recommendation](#general-recommendation)
- [Pull request and branching](#pull-request-and-branching)
- [Category](#category)
- [Continuous integration](#continuous-integration)
- [Access rights](#access-rights)
- [Reference](#reference)

## General recommendation

1. Use your own avatar. The original one is too hard to know who you are.
2. Make sure your username / name can show who you are.

## Pull request and branching

1. `rebase` rather than `merge`

    ```bash
    git rebase <target-branch>
    ```

2. Less than 5 commits per Pull Request.
    Having _Atomic Commit_ per Pull Request is great but not a must.

    a. Keep amending your first commit

      ```bash
      git commit --amend && git push origin --force <your-branch>
      ```

    b. (GitHub Pull Request) Squash your Pull Request when merged

    c. (local) Squash against your target branch

      ```bash
      git reset $(git merge-base <target-branch> $(git rev-parse --abbrev-ref HEAD)) # way 1
      git commit -m 'chore: I go to school by bus' # way 2
      ```

3. Consider Auto-Merge
4. Branch out from default branch, merge back to default branch
5. Follow [Conventional Commits](https://www.conventionalcommits.org)
    - FORMAT: `type: [TICKET-NUMBER] commit messages`
    - REGEX: `^(promote|back|build|chore|ci|docs|feat|fix|perf|refactor|revert|style|test){1}(\([\w\-\.]+\))?(!)?: \[CPCS\-[0-9]+\] ([\w ])+([\s\S]*)`
    - e.g. `feat: [CPCS-1234] add user endpoint`
6. Set up [auto-link](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings/configuring-autolinks-to-reference-external-resources) for tracking JIRA tasks

## Category

Each repository should have a couple of topics (= #hashtag). It helps filtering and querying repository data by `gh`

  | **topic**                 | **meaning**       |
  | ------------------------- | ----------------- |
  | #api                      | backend           |
  | #devops                   | cloud / pipelines |
  | #keycloak                 | keycloak (login)  |
  | #mobile                   | mobile            |
  | #qa                       | quality assurance |
  | #web                      | web               |
  | _topics other than above_ | which product     |

## Continuous integration

- Pull Request
  - Code Check
    - Build Check
    - (API) Database Schema & Integration Tests
    - Unit Tests
  - Style Check
    - Code Style
    - Commit Message Format
  - Auto Pull Request to upstream Environments
  - Auto Merge to downstream Environments
- Daily
  - Build Check
  - (API) ERD Update Check
  - Vulnerability Test
- Environment Update
  - (Web) Smoke Tests

## Access rights

Access is managed with teams

- Avoid granting access to individual users
- Have at least two teams: `-devops` (owners) and `-developers`

## Reference

- [Atomic Git commit](https://www.aleksandrhovhannisyan.com/blog/atomic-git-commits)
- [Git – Book](https://git-scm.com/book)
- [Git: How to squash all commits on branch](https://stackoverflow.com/questions/25356810/git-how-to-squash-all-commits-on-branch)
- [Git Internals](https://github.com/pluralsight/git-internals-pdf)
- [How Git works](https://wizardzines.com/zines/git)
- [Oh Shit, Git!](https://wizardzines.com/zines/oh-shit-git)
