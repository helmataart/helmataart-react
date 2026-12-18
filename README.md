# Helma Taart

## Deployment

Push a Git tag such as `v1.2.3` or `v1.2.3-rc.1` to build and deploy that version.
Alternatively, run **Deploy Git tag to Kubernetes** from GitHub Actions and enter an
existing tag. Tags must be v-prefixed semantic versions without build metadata
and no longer than 128 characters so they can also be used as Docker image tags.

Pushes to `main` and `master` also trigger the existing deployment workflow.
