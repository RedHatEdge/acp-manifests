# Advanced Compute Platform Manifests
This repository contains manifests, configurations, examples, and reference materials for installing advanced compute platforms.

This repository is versioned via branches, aligned to the underlying core platform version.

## Definitions
This repository contains manifests for a few different methods to deploy an ACP:
1. Standalone - agent-based install without a hub
2. Hub - agent-based install driven by a hub cluster - TODO
3. Appliance - agent-based installation using the appliance installer - TODO

## Structure
The repository is broken up into a few directories:
| Directory | Purpose |
| --- | --- |
| standalone | Contains example snippets for an ACP's install config and agent config |
| standalone/openshift | Contains manifests that can be applied to the platform at installation time, aligned to the agent installer's ability to automatically include manifests during installation |
| standalone/openshift/config | Contains manifests related to disk partitioning and general setup |
| standalone/openshift/tuning | Contains manifests related to platform tuning |
| standalone/openshift/standard-services | Contains manifests related to deploying the standard services onto the platform |
| standalone/openshift/post-install | Contains jobs that apply manifests after the cluster is (mostly) installed |
| mirror | Contains manifests to be consumed by oc-mirror for offline installations |

## Using the Manifests for a Standalone Install
To ensure the manifests are consumed when creating installation media, copy the desired manifests from their sub-directories to the parent `standalone/openshift/` directory, customize if needed, then create the installation media:
```
# Refer to the openshift-install command according to your needs - below are two examples:
openshift-install agent create image --dir=standalone/
opensihft-install agent create pxe-files --dir=standalone/
```
