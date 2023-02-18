If you want to contribute to this project, you should know that there are a few things you need to do to keep the project consistent.

## Branches

### Feature

> When you want to add a new feature

`feat/issue-name` or `feature/issue-name`

### Bug fix

> When you want to fix a bug

`fix/issue-name` or `bugfix/issue-name`

### Chore

> When you want to update the chore files that doesn't imply a new feature, a bug fix, ...

`chore/issue-name`

### Refactoring

> When you want to update the existing code

`refacto/issue-name` or `refactoring/issue-name`

### Dependencies

> When you want to update the php or node dependencies

`deps/issue-name`, `dep/issue-name`, `dependencies/issue-name` or `dependency/issue-name`

## Process

1. Create a branch from `dev`
2. Call it according to what you want to do (see [Branches](#branches))
3. Once done, create a pull request to **Squash and Merge** your code into `dev`
4. Once a new release is drafted, the branch `dev` will be **Merges** into `master`