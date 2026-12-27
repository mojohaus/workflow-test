# Shared workflow sandbox

Run [Test shared workflow](.github/workflows/test-shared-workflow.yml) manually and set
`ref` to a branch or commit in [mojohaus/.github](https://github.com/mojohaus/.github).
The validation job checks the workflow files at that revision. A manual run skips the
baseline build.

A push to `sandbox-shared-workflow` builds this project with the merged wrapper and
validates the workflows on `master`. A successful baseline build does not exercise
a proposed wrapper revision.
