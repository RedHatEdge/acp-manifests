# Installation Examples
This directory contains example install-configs and agent-configs for various ACP architectures.

Some hardware-specific examples are provided. If you do not know the destination hardware, use the examples in generic/ as a starting point.

## Available Examples
The generic directory will contain all valid reference architectures: SNO --> MNO, however, not all hardware examples will, due to known compatability.

The following can be found in the generic example, and depending on compatability, in the various hardware examples.

Some contain manifests that should be included in all installations on that specific hardware platform - combine these manifests with the desired assets from the [mainfests](../manifests/) directory.
| Name | Files | Description |
| -- | -- | -- |
| Single-node | <ul><li>[install-config.yaml](generic/sno-install-config.yaml)</li><li>[agent-config.yaml](generic/sno-agent-config.yaml)</li></ul> | Used for single-node installs |
| Three-node/compact cluster | <ul><li>[install-config.yaml](generic/sno-install-config.yaml)</li><li>[agent-config.yaml](generic/sno-agent-config.yaml)</li></ul> | Used for three node installs where all nodes are control plane and workers |
| Four-node/compact cluster | <ul><li>[install-config.yaml](generic/sno-install-config.yaml)</li><li>[agent-config.yaml](generic/sno-agent-config.yaml)</li></ul> | Used for four node installs where all nodes are control plane and workers |
| Five-node/compact cluster | <ul><li>[install-config.yaml](generic/sno-install-config.yaml)</li><li>[agent-config.yaml](generic/sno-agent-config.yaml)</li></ul> | Used for five node installs where all nodes are control plane and workers, providing n-2 redundancy |
| Mulit-node cluster | <ul><li>[install-config.yaml](generic/sno-install-config.yaml)</li><li>[agent-config.yaml](generic/sno-agent-config.yaml)</li></ul> | Used for clusters with dedicated control plane and worker nodes |

## Hardware/Platform Specific Examples
| Name | Directory | Description | Notes | 
| -- | -- | -- | -- |
| Generic | [generic](generic/) | Non-hardware specific installation | N/A |
| Cisco Unified Edge | [unified-edge](unified-edge/) | For use with [Cisco's Unified Edge](https://www.cisco.com/site/us/en/products/computing/unified-edge/index.html) platform | Refer to agent-config for networking setup for chassis backplane |
| SNUC Extreme Edge | [snuc](snuc/) | For use with [SNUC's Extreme Edge](https://snuc.com/extreme-edge-series/) systems | Refer to openshift/ directory for kernel argments for serial-over-lan |
