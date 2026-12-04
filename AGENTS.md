# Repository Agent Instructions

## Git Workflow

- Use GitButler (`but`) to inspect and manage repository changes.
- Base each task on `origin/main` and use a dedicated `<type>/<task>` branch.
- Verify the change and commit the files that belong to the task.
- Publish through a pull request with `but pr new` when the user asks. After
  the pull request is merged, run `but pull` to update the local workspace.
