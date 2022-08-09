---
project: infraspective
tags:
  - dev
---

# Release Management


## Github flow

The production branch is `main`

all work happens on branches other than `main`

1. Create a branch
   - branch names follow the Conventional Commits format, `<type>/<desription>`
1. Commit and push changes often
   - Rebase / re-organize changes as necessary
   - triggers the 'on: push' github action
1. Create a PR
   - Creating a PR means that the branch is "ready for review"
   - triggers the 'on: pull_request' github action
1. Address reviewer comments
1. Merge your pull request into `main`
1. Bump version
   - Update version in source manifest
   - Update version in README
   - Update version in docs
   - commit "Update version to x.x.x" on `main`
   - tag commit as 'vx.x.x'

**NOTE:** the bump version commit after the merge commit ensures that the pr is
used in generating the release document for the version.  Github generates a
release page based on PR titles and labels.
## Conventional Commits

all commit messages conform to the following structure:

```output
<type>[(scope)][!]: <description>

[body]

[footer(s)]
```

fields in '<' '>' brackets are required, fields in '[' ']' are optional

- types are:

```powershell
@(
  'build',
  'chore',
  'ci',
  'docs',
  'feat',
  'fix',
  'perf',
  'refactor',
  'revert',
  'style',
  'test'
)
```

- scope is an optional component of the project

- footer conforms to the git trailer format of `'^\w+: \w+$'`


## Pull Request format

### Github Linking Keywords

- close
- closes
- closed
- fix
- fixes
- fixed
- resolve
- resolves
- resolved

There are two locations for the keywords; commit messages and pr comments.
According to
[this article](https://towardsdev.com/github-understand-issue-close-keywords-with-experiments-18e86b20a0d4)


#### PR Comment

1. The linked issue is closed
1. The pull request is listed as a linked pull request

#### Commit message

1. The linked issue is closed
