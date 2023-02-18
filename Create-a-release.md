A new release a drafted on every push to `master`.

> Make sure to name your branches correctly. PR will be automatically labeled based on the branch name.

1. When a PR is created to add feature, fix a bug, ... to `dev`, make sure to label it correctly with the 
- `Type` label if necessary
- `Release` label which describes the **backward compatibility** (major, minor and patch)

This label will be use to automatically increment the release number.

2. **Squash and merge** all branches to `dev`

3. Once everything is squashed and merged into `dev`, a new PR can be created to **Merge the pull request** from `dev` into `master`.

4. Once this last PR is merged, a release will be automatically created and will contains the changelog in the release body (This changelog is created based on the PR labels)
