# Advanced Compute Platform Manifests
This repository contains manifests, configurations, examples, and reference materials for installing advanced compute platforms.

This repository is versioned via branches, aligned to the underlying core platform version.

For reference architecture information, review: [Advanced Compute Platform v4.22 - Reference Architecture](https://docs.google.com/presentation/d/13Tm_YZHVemfmr6BeSgpX52E64nFOeGKljJ4yhlu6w8g/edit?slide=id.gf3253ffb39_0_3419#slide=id.gf3253ffb39_0_3419) (will only work with RH login)

## Definitions
This repository contains manifests for a few different methods to deploy an ACP:
1. Standalone - agent-based install without a hub
2. Hub - agent-based install driven by a hub cluster
3. Appliance - agent-based installation using the appliance installer

## Structure
The repository is broken up into a few directories:
| Directory | Purpose |
| --- | --- |
| standalone/install | Contains example snippets for an ACP's install config and agent config |
| standalone/manifests | Contains examples manifests and how they can be applied to configure clusters during install time |
| mirror | Contains manifests to be consumed by oc-mirror for offline installations |
