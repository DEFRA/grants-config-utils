# @defra/grants-config-utils

## 1.8.0

### Minor Changes

- 92f61f1: Allow custom required checks to be used in merge-release-pr

## 1.7.0

### Minor Changes

- 252b627: `mergeReleasePR` now accepts an optional `dispatch` argument
  (`{ workflow_id, ref, inputs }`) to control the workflow triggered after the
  merge. It defaults to the main publish flow (`publish.yml` on `main`), so
  existing callers are unaffected; the hotfix flow passes `publish-hotfix.yml` on
  the hotfix branch with a `description` input.

## 1.6.0

### Minor Changes

- f29879e: Add `release/merge-release-pr` helper for config publish workflows.

## 1.5.1

### Patch Changes

- 04e9653: Updated latest secure version of node

## 1.5.0

### Minor Changes

- bc3fde6: Allow external allowlist

## 1.4.1

### Patch Changes

- 1100a38: Fix npm audit issues

## 1.4.0

### Minor Changes

- 6229239: Allow listing bucket files to accept a prefix. Fix bug when no files found, to not throw exception

## 1.3.2

### Patch Changes

- ce33d8b: Dependency updates only

## 1.3.1

### Patch Changes

- 6ad0254: Dependency updates and changesets major version upgrade

## 1.3.0

### Minor Changes

- 38fc923: Export s3 client. Add paginated list all files

## 1.2.1

### Patch Changes

- 0842ad8: Include messageId in attributes for onMessage

## 1.2.0

### Minor Changes

- a4e8348: Allow external configuration of S3 client

## 1.1.2

### Patch Changes

- 6c8175e: Dependency updates only

## 1.1.1

### Patch Changes

- 435e2a9: Export trace parent

## 1.1.0

### Minor Changes

- 385953a: Add SQS subscriber. Provide deployer name for config publishes

## 1.0.0

### Major Changes

- 822c57c: BREAKING CHANGE:
  Remove support for API key headers in config broker helpers.

  Add support for using service auth with STS

## 0.6.0

### Minor Changes

- 988379b: Update `convertMessageAttributes` in `src/sns/sns-client.js` to support array of strings in message attributes.

## 0.5.0

### Minor Changes

- cbf6e0e: GRAN-65: Add facility to send FIFO SNS Messages

## 0.4.0

### Minor Changes

- 63ff163: GRAN-60 - Add user to release config call (hardcoded for now)

## 0.3.0

### Minor Changes

- 3f948bf: feat(GRAN-8): Allow async contact with config-broker

  Update actions versions
  Add to pre-commit hook to ensure changeset added

## 0.2.1

### Patch Changes

- 512774f: Status defaults to active and is now configurable

## 0.2.0

### Minor Changes

- dabf7f1: feat: Add SNS client

## 0.1.2

### Patch Changes

- c6fc2ef: fix: Skips auto merge stage on second run through

## 0.1.1

### Patch Changes

- 14d57a2: Allow auto merge of release PR

## 0.1.0

### Minor Changes

- bce7478: Create limited config set for module use

## pre-0.0.17

### Changes

Changes squashed prior to new formatting of changelog.
