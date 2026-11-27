# ArmoniK releases

This directory contains the ArmoniK releases approved by the platform.

`ArmoniKRelease` separates the user-facing ArmoniK version from the Helm chart
version used by `ArmoniKDeployment`.

Only releases with `spec.enabled: true` should be offered for creation of new
deployments.

Lifecycle values:

- `preview`: available for early testing.
- `stable`: approved for normal use.
- `deprecated`: retained for existing deployments but should not be preferred.
- `blocked`: must not be proposed for new deployments.

The first validated mapping is:

- ArmoniK `0.40.1`
- chart `0.1.9`

Future work will use these objects to drive the Backstage release selector and
deployment upgrades.
