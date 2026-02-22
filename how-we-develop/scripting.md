# Scripting <!-- omit in toc -->

Table of contents

- [The nature](#the-nature)
- [Bear in mind](#bear-in-mind)
- [Tips](#tips)
  - [Bash](#bash)
    - [Prefer `FLAG` rather than `OPTION`](#prefer-flag-rather-than-option-it-is-about-readability)
    - [Prefer `${}`](#prefer-)
    - [Prefer `VARIABLE` rather than `ENVIRONMENT VARIABLE`](#prefer-variable-rather-than-environment-variable-avoid-the-global-scope)
    - [SHEBANG at the first line](#a-separate-script-should-always-have-shebang-at-the-first-line)
    - [Always add `set -ex`](#always-add-set--ex)
    - [Double quotes vs single quotes](#double-quotes-vs-single-quotes)
  - [Python](#python)
- [Reference](#reference)

## The nature

A procedural way to automate tasks

- Usually with a bit of hackery; can be hard to understand

## Bear in mind

A script is actually a program

- It should be good enough so that you can maintain it, and read it later

## Tips

### Bash

#### Prefer `FLAG` rather than `OPTION`. It is about readability

```bash
git commit --amend -m "I go to school by bus"
git commit --amend --message="I go to school by bus" # better

# Where,
# `--amend` is a FLAG
# `-m` is an option, which uses only IF typing a command, NOT scripts
```

#### Prefer `${}`

```bash
FISH=abc
echo "${FISH}123"
```

#### Prefer `VARIABLE` rather than `ENVIRONMENT VARIABLE`. Avoid the global scope

```bash
FOO=foo # variable
EXPORT BAR=bar # environment variable
```

#### A separate script should always have [SHEBANG](https://en.wikipedia.org/wiki/Shebang_(Unix)) at the first line

```bash
#!/bin/bash
```

#### Always add [`set -ex`](https://www.peterbe.com/plog/set-ex)

#### Double quotes vs single quotes

- Double quotes – expand variables
- Single quotes – do not expand variables

### Python

- Avoid using Python in HelmCharts as inline script
  - both use indentations
  - can be error prone
  - no syntax highlight and static analyzing on editors

## Reference

- [When procedural is better than declarative programming](https://medium.com/hackernoon/when-procedural-is-better-than-declarative-51b24aaaf227)
